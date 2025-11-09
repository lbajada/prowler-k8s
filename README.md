# Prowler K8s

This project serves as a starting point to deploying Prowler on a Kubernetes cluster. It assumes the following:

- These tools are installed:
  - Kustomize
  - Helm
  - Kubectl
  - ...you have a Kubernetes Cluster running :)
- An nginx Ingress Controller is being used (potentially make it generic in the future)
- CloudNativePG will be used to create / manage Postgres (see [install.sh](install.sh))
  - You can always modify the `.env` file to point to your own PG cluster as well.

Please generate your own [public](prowler-api/config.yaml) / [private](prowler-api/secrets.yaml) keys if you're not using this just to test. `Prowler-api` needs these to work.

After deployment finishes Prowler should be accessible on `prowler.work8s.local` on your machine so make sure that your hosts file has the Node's IP pointing to that URL. With the appropriate changes the Node IP could be used as well.

[install.sh](install.sh) should take care of setting up everything.

Contributions welcome!