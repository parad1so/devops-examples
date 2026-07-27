# DevOps config examples

Обезличенные фрагменты инфраструктуры SaaS-проекта, которую поднимал с нуля.
Рабочие репозитории под NDA, поэтому домены, секреты, внутренние адреса и имена
registry заменены на плейсхолдеры (example.com, myapp). Подход — как в проде.

## Файлы

- `Dockerfile.backend` — multi-stage сборка Python-сервиса на Wolfi: тонкий runtime
  без pip/build-base, non-root (uid 65532), tini как PID 1.
- `Dockerfile.frontend` — multi-stage Vite -> nginx, cache-friendly слои.
- `.gitlab-ci.yml` — pipeline test -> build -> scan -> release. Тесты на реальных
  Postgres/Redis, сборка через BuildKit rootless (без privileged), скан Trivy,
  multi-arch (amd64+arm64), semver-релиз.
- `k8s/base/` — Deployment (probes, initContainer, секреты через secretKeyRef),
  Service, Ingress (nginx).
- `k8s/overlays/` — Kustomize overlays dev/prod: один base, разные namespace,
  replicas, теги образов.

## Стек

Kubernetes, Argo CD (GitOps), Kustomize, GitLab CI, BuildKit, Trivy, MinIO,
PostgreSQL, Redis, Prometheus/Grafana, ingress-nginx, SOPS.
