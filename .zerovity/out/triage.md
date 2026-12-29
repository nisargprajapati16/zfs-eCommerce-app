# Triage ZF-9: Add a health check endpoint that returns the build version

- Type: feature (no defect, no repro needed)
- Complexity: low (once the target service is known)
- Risk: low (read-only, unauthenticated endpoint; the only exposure is the version string)
- Skip-spec: no. The target service and the version source are undecided.

## Evidence
- This repo (`nisargprajapati16/zfs-eCommerce-app`) contains only `README.md`. There is no backend code, Dockerfile, CI or version file to extend.
- Factory context describes a FastAPI microservices backend behind an API gateway, with Docker Compose and AWS ECS/ALB. No existing health or version convention appears in it.

## Gaps
1. Which repo/service should expose the endpoint? The code is not in this repo.
2. Where does "build version" come from: git SHA, semver tag, CI build number, or an env var injected at build time?
3. Endpoint path and response shape (e.g. `/health`, `{status, version}`), and whether the gateway/ALB should route to it.
4. Public or authenticated? Should it also check dependencies (DB/Redis), or be liveness only?

## Next
Needs input; no spec until the gaps are answered.
