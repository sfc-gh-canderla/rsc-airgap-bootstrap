# k8s-config-repo-template
This is the Container Platform Kubernetes manifests configuration repository template. Its goal is to provide a 
quickstart for Tenants while onboarding to the Container Platform.

This repository uses [Kombine](https://github.com/snowflakedb/kubernetes-platform-api/blob/main/kombine/README.md) for 
Kustomize overlays generation.

## Included examples
This Kubernetes manifests configuration repository features the following examples, which can be dynamically included
/ excluded using the [./.vars.json](././.vars.json) described below in the **Kombination setup** section: 


- **Deployment _(included by default)_** - Kubernetes Deployment using the code-template repository image. It has configured best-practices
defaults such as antiAffinity settings (spreading pods across the nodes), security context setting, healthchecks
configuration and consuming env variables from the example ConfigMap.


- **CronJob _(excluded by default)_** - Kubernetes CronJob using the PlatformDebugClient image. It showcases how the Vault and Istio sidecars
should be handled in order for Job to have the status completed upon successful run, which is the very common case for
workloads running in the Container Platform clusters
configuration and consuming env variables from the example ConfigMap.


- **StatefulSet _(excluded by default)_** - Kubernetes StatefulSet using the code-template repository image. Similarly as in Deployment's case
It has configured best-practices defaults such as antiAffinity settings (spreading pods across the nodes), security
context setting, healthchecks configuration and consuming env variables from the example ConfigMap. Additionally, it is 
showcased how to dynamically provision the persistent storage volumes and mount them within the workload pods.


- **DaemonSet _(excluded by default)_** - Kubernetes DaemonSet using the code-template repository image. Similarly as in Deployment's case
It has configured best-practices defaults such as security context setting, healthchecks configuration and consuming 
env variables from the example ConfigMap. Additionally, it is showcased how to run the DaemonSet's pods on a dedicated 
node pool, by having configured the nodeAffinity rules and tolerations to taints that custom node pools usually contain.

> **If you've opted in for DaemonSet usage, it will be required to explicitly allowlist it in the k8sc-platform configuration. Otherwise, the application will not be able to sync.**
> [Read more](https://snowflakecomputing.atlassian.net/wiki/spaces/EN/pages/3583541260/Onboarding+a+New+Daemonset).

- **Service / HPA / PDB _(included)_** - Kubernetes Service, HorizontalPodAutoscaler, PodDisruptionBudget manifests, which allow the
workload to be accessible, scalable and resilient.


- **FUSE secrets injection** - If specified so, using the _IncludeSecretsInjection_ variable in [./vars.json](./.vars.json),
the ConfigMap with demo FUSE secret will be created. It will be decrypted within the initContainer called _fuse-secrets-init-container_
and mounted using the in-memory volume at /secrets/decrypted path within container. The encrypted secret values are cluster-specific
and hardcoded in the [./kombination.yaml.tmpl](./kombination.yaml.tmpl). They were created for the template repo purposes using
the following command:
```sh 
cat example.txt | fuse-secret \
  --secret_type="OTHER" \
  --location="<CLUSTER_NAME>" \
  --universe="prod" \
  --service="k8s-config-repo-template" \
  --object_name="example_demo_secret" \
  --owner="k8s-ux-dl@snowflake.com" \
  --storage_location="github.com/snowflakedb/k8s-config-repo-template" \
  --capabilities="Example secret for FUSE encryption demo purpose."
```
To install the **fuse-secret**, you will need to have **sfid** installed and authenticate against the Vault to obtain the certificate.
On more information about secrets injection please refer to [FUSE documentation](https://snowflakecomputing.atlassian.net/wiki/spaces/SF/pages/2930704532/Secrets+User+Guide).
If you are not aiming to use the FUSE secrets, feel free to remove the related configuration parts from the templates.

## Prerequisites
### Dependencies
- [Snowkube](https://snowflakecomputing.atlassian.net/wiki/spaces/EN/pages/2904949199/Snowkube)

### GitHub integration configuration adjustments
Modify contents of the following files with your Team data:
- [./github/CODEOWNERS](./.github/CODEOWNERS)
- [./github/repo_meta.yaml](./.github/repo_meta.yaml)

### Kombination setup
If you have used the [Kubernetes Portal](https://developer-portal.m1.us-west-2.aws.app.snowflake.com/containers/namespaces/)
to onboard to the Container Platform, the properly rendered [./kombination.yaml](./kombination.yaml) will be added to your 
repository via the automation. It will be rendered based on the [./setup-templates/kombination.yaml.tmpl](./setup-templates/kombination.yaml.tmpl)
template. The [./.vars.json](./.vars.json) file will be updated to include the values specified in the Kubernetes Portal form
(along with some defaults), you can anytime update it and rerender the [./kombination.yaml](./kombination.yaml) using 
the approach described below.

If you have not used the Kubernetes Portal, or you would like to easily apply some changes to the mentioned 
[./kombination.yaml](./kombination.yaml) file, you can use Snowkube to do that:

1. Update the [./.vars.json](././.vars.json) file in your repository by specifying your Namespace name there, what manifest
templates should be rendered and other metadata. It will be used in the next step as the Kombination template input.
You can take a look at the [./kombination.yaml](./kombination.yaml) and [./.example.vars.json](./.example.vars.json)
with some example values as a reference.


2. Render the Kombine template with previously filled in variables:
```sh 
snowkube render template --vars "$(cat .vars.json)" setup-templates/kombination.yaml.tmpl > kombination.yaml
```
Render CODEOWNERS:
```sh 
snowkube render template --vars "$(cat .vars.json)" setup-templates/.github/CODEOWNERS.tmpl > .github/CODEOWNERS
```

Render repo meta file:
```sh 
snowkube render template --vars "$(cat .vars.json)" setup-templates/.github/repo_meta.yaml.tmpl > .github/repo_meta.yaml
```

3. Generate the Kustomize overlays with Kombine:
```sh 
rm -rf overlays/ && snowkube get overlays .
```
While using Kubernetes Portal to onboard your namespace, the overlays will be generated for each cluster. Once your 
onboarding configuration is in place, after rerunning the above command, the generated overlays will be limited to the 
clusters associated with your namespace.

4. Commit modified content and generated overlays to the repository. ArgoCD should pick them up and apply shortly.

## About overlays generation with Kombine
This repository is using Kombine for Kustomize overlays generation. Overlays directory contents are not meant to be 
modified by hand, as they will be overwritten by Kombine.

Each time the kombination.yaml or **templates/** directory content changes, make sure to reflect them in the overlays, 
by regenerating the using mentioned above **_snowkube get overlays_** command.

In order for your Namespace to be supported by the Kombine, you will need to make sure that in your 
[onboarding configuration](https://github.com/snowflakedb/k8sc-platform/tree/master/onboarding/configs) there are no templates
other than variable templates (hence if statements etc). If you have onboarded using the Kubernetes Portal, your Namespace
should be supported out of the box, as Kubernetes Portal does not use any custom templating while generating the 
onboarding configuration.
