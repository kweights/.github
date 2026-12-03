<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://kweights.github.io/logo-dark.svg">
    <img src="https://kweights.github.io/logo.svg" alt="kweights" width="360">
  </picture>
</p>

<p align="center"><strong>Load Hugging Face models into Kubernetes and OpenShift AI, verified and ready to serve.</strong></p>

<p align="center">
  <a href="https://kweights.github.io">Website</a> ·
  <a href="https://kweights.github.io/docs/">Documentation</a>
</p>

kweights copies model weights from Hugging Face into the storage your model servers read from:
the S3 connections of OpenShift AI projects today, PVCs next. It picks the right files, checks
that the model is complete, and tells you which connection and path to deploy from.

- **Right files only:** one weight format, one GGUF quantization, the helper files.
- **Verified:** safetensors headers, shards, GGUF headers and the tokenizer are checked.
- **Multi-user:** access follows each project's Kubernetes RBAC.
- **Resumable:** imports run in the background and skip files already copied.

**Status:** early development. The web app and Helm chart work; the `KWeight` resource and
operator (`oc get kweights`) are being built. There is no release yet.

<sub>OpenShift and Red Hat are trademarks of Red Hat, Inc. Kubernetes is a registered trademark of
the Linux Foundation. kweights is not affiliated with or endorsed by Red Hat, the Linux Foundation
or Hugging Face.</sub>
