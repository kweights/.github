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
the S3 connections and PVCs of OpenShift AI projects. It picks the right files, checks that the
model is complete, and tells you what to choose in **Deploy model**.

<p align="center">
  <img src="https://raw.githubusercontent.com/kweights/.github/main/profile/kweights-demo.gif" alt="kweights web app: look up a model, import it, verified, deploy settings" width="760">
</p>

- **Right files only:** one weight format, one GGUF quantization, the helper files.
- **Verified:** safetensors headers, shards, GGUF headers and the tokenizer are checked.
- **Multi-user:** access follows each project's Kubernetes RBAC.
- **Resumable:** imports run in the background and skip files already copied.
- **Kubernetes-native:** each import can be a `KWeight` resource (`oc get kweights`), run as a Job
  by the operator. Apply it with `oc`, `kubectl` or GitOps.

**Status:** the web app, the operator, S3 and PVC targets are tested on OpenShift AI 3.5.
The first release (v0.2.0) is coming soon.

<sub>OpenShift and Red Hat are trademarks of Red Hat, Inc. Kubernetes is a registered trademark of
the Linux Foundation. kweights is not affiliated with or endorsed by Red Hat, the Linux Foundation
or Hugging Face.</sub>
