# Adoptium Docker Test Image Jenkinsfiles

This directory contains the Jenkins pipelines responsible for building and publishing the Adoptium Docker test containers used for testing JDKs, and pushing them to [GHCR](https://github.com/orgs/adoptium/packages).

## Pipelines

* **[`Jenkinsfile.parent`](Jenkinsfile.parent)**: High-level orchestrator pipeline that triggers the downstream child build jobs in parallel across the various platforms and distros, followed by the manifest and cosign jobs.
* **[`Jenkinsfile.child`](Jenkinsfile.child)**: Parameterized worker pipeline that builds and pushes individual Docker test images on the designated builder agent.
* **[`Jenkinsfile.manifest`](Jenkinsfile.manifest)**: Standalone pipeline that creates, annotates, and pushes the multi-architecture Docker manifest lists to GHCR.
* **[`Jenkinsfile.cosign`](Jenkinsfile.cosign)**: Standalone pipeline that signs and verifies the published images using cosign with Eclipse Foundation OIDC tokens.
