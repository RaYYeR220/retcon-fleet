# retcon-fleet

The GitOps repository for a small Online Boutique deployment that [Retcon](https://github.com/RaYYeR220/retcon) watches overnight.

Argo CD syncs `apps/boutique` from `main` into the `boutique` namespace. Nobody pushes to `main` directly: every change lands through a pull request that passes two required checks.

| Check | What it enforces |
|---|---|
| `sonar` | SonarQube Cloud analyses the pull request and the job fails unless the quality gate passes on the Kubernetes manifests (privileged containers, host paths, missing limits, unpinned images, secrets in env, and the rest of the Kubernetes rule set) |
| `validate` | The kustomization renders, and every object passes `kubeconform` against Kubernetes 1.35 |

When live state drifts from this repository, Retcon decides which side is right. Changes it keeps arrive here as pull requests and merge only when both checks pass. Changes it rejects are put back to match `main`.

## Layout

- `apps/boutique/` — one file per service, plus the frontend autoscaler.
- `argocd/boutique.yaml` — the Argo CD `Application` (automated sync, self-heal off: drift is Retcon's call).

## License

Apache-2.0. The service manifests are derived from [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo) v0.10.7; see `NOTICE`.
