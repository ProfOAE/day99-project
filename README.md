# Day 99 - Hello from EKS via OIDC

A small web app that is built and pushed automatically when code changes, runs on EKS with Terraform infrastructure, and is reachable at https://app.prof-ohene-game.eu with a valid certificate. It is cheap, tagged, and torn down when finished.

Live proof (this run): https://app.prof-ohene-game.eu showed `Day 99 - Hello from EKS via OIDC - Pinned OIDC LIVE!` with padlock. Pipeline `day99-deploy #7` green, image `a46c30707cd8e2cd5fca7d96b59a50e1fd09cd02`.

## Architecture

```
Dev (git push main) -> GitHub Actions (OIDC, no stored keys) -> ECR hello-app:<commit-SHA> -> EKS day99
  -> Deployment hello-app (2 replicas) -> Service ClusterIP 80 -> Ingress ALB -> ACM HTTPS -> Route 53 Alias
  -> Browser: https://app.prof-ohene-game.eu
```

## OIDC - pinned trust, scoped ECR

In my repo, the token's `sub` looked like: `repo:ProfOAE@28925065/day99-project@1470335531:ref:refs/heads/main`. See GitHub docs for the `sub` claim: https://docs.github.com/en/actions/concepts/security-for-github-actions/about-security-for-github-actions#about-the-oidc-token - repos/orgs can customise it, so I state it as observed in my repo, not as a universal rule.

Trust (`ecr-oidc/main.tf`): one `StringEquals` on `aud` = `sts.amazonaws.com` + `sub` = exact value above. No `*` in IDs. If someone reuses my name/repo later, their IDs differ, so they cannot assume my role.

ECR policy (least privilege, agreed with explanation): `ecr:GetAuthorizationToken` on `*` only (ECR requires it). All other push actions only on `arn:aws:iam::829999272172:repository/hello-app`. Role cannot push elsewhere.

`Not authorized to perform sts:AssumeRoleWithWebIdentity` points to trust conditions, not thumbprint. Thumbprint gives a different certificate error. When error is generic, print real token claims before changing things - debug workflow did this. Do not trigger runs with HTML comments (they end up in served page) - use `git commit --allow-empty -m "retry"` or Re-run button.

## Code-to-live path

1. Edit `app/index.html` -> `Pinned OIDC LIVE!` 2. `git push` main triggers `day99-deploy.yml` 3. Workflow builds image, tags with full SHA `a46c30707cd8e2cd5fca7d96b59a50e1fd09cd02`, pushes to ECR 4. `kubectl apply -f k8s/` (Deployment uses new SHA) 5. Rollout one Pod at a time, probe `GET /` must return 200 6. Refresh https://app.prof-ohene-game.eu - new heading visible.

Deploy method: edited manifest + `kubectl apply`, not `kubectl set image`. Chose manifest because the manifest is the source of truth in git - `set image` would drift from git. Rollout: with `replicas: 2`, K8s creates 1 new Pod, waits for readiness, deletes 1 old Pod, repeats. If new Pod fails probe, rollout **stalls**, old Pod keeps serving, **does NOT auto-rollback**. Roll back with `kubectl rollout undo deployment/hello-app`.

## What protects what - and what it does NOT prove

- `kubectl`: Kubeconfig file is **not** the secret. EKS checks your AWS identity every time. Copied kubeconfig is useless without AWS credentials.
- Padlock: proves connection is encrypted + server holds trusted cert for that name. Does **NOT** prove code version. Prove version with `kubectl get deploy -o wide` showing image `a46c307...`. Good habit: bake SHA into `/version` at build time.
- Pods: private subnets, `ClusterIP` Service only, ALB is the only entry point. `resources.requests` set so scheduler knows minimum needed.

## Decisions - 3 trade-offs (Well-Architected review, in my own words)

1. **SHA tag vs `latest`**: SHA is longer, but proves exactly which code is running. Chose SHA.
2. **ALB vs NLB**: NLB **can** terminate TLS with ACM, but **cannot** route by host/path or redirect HTTP to HTTPS. ALB can do host routing + SSL redirect. Chose ALB for HTTPS host routing.
3. **NAT Gateway vs NAT Instance / no NAT**: NAT Gateway costs more but is managed + HA. No NAT means private pods cannot pull images. Chose NAT Gateway for Day 99, would revisit for cost (VPC endpoints, Spot).

## Terraform layering - deliberate design

4 separate roots (`vpc/`, `eks/`, `addons/`, `ecr-oidc/`) is **deliberate layering from Day 86, a strength** - each can be applied/destroyed independently, each has S3 backend + `use_lockfile = true` + `default_tags` (Project=devops-course, Env=lab). Real improvement is applying through the pipeline, not from laptop.

## Cost per hour (eu-central-1, while running - confirm on pricing page, prices differ by Region)

- EKS control plane ~$0.10/hr, nodes + NAT + ALB: see pricing page for eu-central-1. K8s version 1.32 (current, old versions cost much more per hour). Route 53 zone $0.50/month. ACM $0. ECR ~$0.10/GB/month.
- **Total while running: ~$0.25-$0.30/hr. Teardown brings it to $0.**

## Teardown (reverse order, proven)

1. `kubectl delete -f k8s/ingress.yaml` (deletes ALB) -> deployment + service 2. Route 53: delete Alias + validation CNAME, then hosted zone 3. ACM: delete cert 4. ECR: delete images first (incl. untagged) 5. Terraform destroy: addons (4) -> eks (35) -> vpc (19) -> ecr-oidc (4) 6. Sweep: `~/end-of-lab.sh` -> ALL CLEAR

## What I'd improve next

- Remote apply via pipeline, CD with ArgoCD/Flux auto-sync from ECR SHA, `/version` endpoint with SHA, Pod Security Standards + NetworkPolicy, ALB logs to S3 + Container Insights + alert on rollout stall, WAF, multi-AZ DB (none in this project), Spot nodes + VPC endpoints to cut NAT cost, CloudFront + ACM.

## Registrar + repo hygiene

- Namecheap for `prof-ohene-game.eu`: **MFA ON** (Authenticator app). Registrar Lock does **not** apply to `.eu` - EURid doesn't use that system. Transfer protection for `.eu` is via EURid authorisation code.
- `.gitignore` ignores `*.tfstate`, `*.tfvars`, `.terraform/`, `tfplan`, `tf-pinned-plan`, `tf-destroy-plan*`, local `*.json` - local state can contain sensitive details. Checked with `git status --short`.

## Screenshots

Screenshots are sent directly to tutor, not committed to Git.

- `day99-pipeline-pinned-green.png` - GitHub `day99-deploy #7` green, commit `a46c307`
- `day99-deploy-wide.png` - `kubectl get deploy -o wide` showing image `a46c307...`, `2/2` READY
- `day99-https-padlock.png` - Browser https://app.prof-ohene-game.eu with padlock, `Pinned OIDC LIVE!`
- `day99-sweep-all-clear.png` - `~/end-of-lab.sh` ALL CLEAR after teardown

