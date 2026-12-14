# Platform

A mini deployment platform in the style of Heroku, built with an SRE mindset.

A developer runs `git push`, and the platform builds a Docker image, scans it for vulnerabilities, deploys the app to Kubernetes, and exposes it on an HTTPS domain. A microservices demo app runs on top of the platform, with defined SLOs, alerting, and chaos experiments documented as post-mortems.

## The problem

Developers shouldn't need to know Kubernetes to ship an app, and teams need to see how reliably it runs and how it behaves under failure.

## Tech stack

Linux, Docker, Kubernetes (k3s), Terraform, GitHub Actions, ArgoCD, Trivy, Prometheus, Grafana, Loki, Alertmanager, Chaos Mesh, k6.

## Status

Work in progress. Current stage: local cluster and repository structure.