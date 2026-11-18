# IITM BS MLOps -- Week 6 Video Demonstration Script

**Assignment:** Integrating Continuous Deployment into the IRIS
Pipeline\
**Student:** Nitin Chauhan\
**Roll Number:** 22f2001251\
**Repository:** `22f2001251_MLOPS_WEEKLY_ASSIGNMENT`\
**Branch:** `week_6`\
**Suggested recording length:** 12--15 minutes

------------------------------------------------------------------------

## Before recording: Prepare the browser

Open these pages in separate browser tabs. Keep the tabs in this order
so the demonstration flows smoothly.

1.  **GitHub repository** -- open your own repository, select the
    `week_6` branch, and keep the project file list visible.
2.  **GitHub Actions** -- open the latest successful deployment workflow
    run in your repository.
3.  **Google Cloud project** -- open the GCP Console for project
    `project-97a8c7d5-b469-40bc-80c`.
4.  **Artifact Registry** -- open the repository containing the IRIS
    Docker image.
5.  **GKE cluster** -- open the `iris-prediction-cluster` cluster.
6.  **Kubernetes Service** -- open the `iris-classifier-service` details
    page.
7.  **Live API documentation** -- open `http://34.134.246.110/docs`.

Useful GCP pages:

-   [GCP
    project](https://console.cloud.google.com/welcome?project=project-97a8c7d5-b469-40bc-80c)
-   [Artifact
    Registry](https://console.cloud.google.com/artifacts?project=project-97a8c7d5-b469-40bc-80c)
-   [GKE
    clusters](https://console.cloud.google.com/kubernetes/list?project=project-97a8c7d5-b469-40bc-80c)
-   [GKE cluster:
    iris-prediction-cluster](https://console.cloud.google.com/kubernetes/clusters/details/us-central1/iris-prediction-cluster?project=project-97a8c7d5-b469-40bc-80c)
-   [Kubernetes Service:
    iris-classifier-service](https://console.cloud.google.com/kubernetes/service/us-central1/iris-prediction-cluster/default/iris-classifier-service/overview?project=project-97a8c7d5-b469-40bc-80c)
-   [Kubernetes Deployment:
    iris-classifier-deployment](https://console.cloud.google.com/kubernetes/deployment/us-central1/iris-prediction-cluster/default/iris-classifier-deployment?project=project-97a8c7d5-b469-40bc-80c)
-   [Live FastAPI Swagger UI](http://34.134.246.110/docs)
-   [Live API root](http://34.134.246.110/)

**Recording safety:** Never display the contents of GitHub Secrets,
service-account private keys, access tokens, or passwords. Show secret
names only. Do not claim an implementation detail unless it is visible
in your repository or GCP console.

------------------------------------------------------------------------

# Video script

## Opening -- Introduction

**On screen:** GitHub repository, with the `week_6` branch selected.

**Say:**

"Hello everyone. My name is Nitin Chauhan, and my IITM BS roll number is
22f2001251.

In this video, I will demonstrate my Week 6 MLOps assignment, titled
*Integrating Continuous Deployment into the IRIS Pipeline*.

The objective of this assignment is to containerize an IRIS inference
API using Docker and deploy it to Kubernetes on Google Cloud Platform. I
have used GitHub Actions to automate the build, push, and deployment
process.

I will first explain the problem and the architecture, then show the
application files and cloud configuration, demonstrate the GitHub
Actions workflow, explain Kubernetes Pods and Services, and finally make
a prediction request against the deployed API."

## A. Explain the problem statement

**On screen:** Keep the GitHub repository open. Briefly show the
`week_6` branch.

**Say:**

"In earlier stages of the MLOps workflow, we worked on machine learning
development, model training and evaluation, and continuous integration.

However, a model and tested application code are not sufficient on their
own. We also need a reliable way to package the inference application,
publish that package, deploy it to cloud infrastructure, and make it
available to users.

The problem addressed in this assignment is the missing automated
deployment path between validated application code and a running
prediction API.

Continuous Deployment completes this path. When the configured GitHub
Actions trigger occurs, the workflow builds a Docker image, pushes it to
Google Artifact Registry, and deploys that image to Google Kubernetes
Engine.

The final result is an accessible IRIS prediction API running in the
cloud."

## B. Explain the approach and architecture

**On screen:** Show the repository structure or a simple architecture
diagram if you have one in the repository.

**Say:**

"My approach is to connect the source-code repository, the automated
workflow, the container registry, and the Kubernetes environment.

The sequence is:

1.  Code is pushed to the configured GitHub branch.
2.  GitHub Actions starts the workflow.
3.  The workflow authenticates with Google Cloud using the configured
    service-account credentials or authentication method.
4.  Docker builds the application image using the Dockerfile.
5.  The image is pushed to Google Artifact Registry.
6.  The workflow obtains access to the GKE cluster and applies the
    Kubernetes deployment configuration.
7.  Kubernetes runs the application in Pods.
8.  A Kubernetes Service provides a stable endpoint to access the
    application.

This automates the path from a code change to a deployed prediction
API."

**On screen:** If useful, point to the workflow and the Kubernetes
manifest files. Do not spend time describing files that are not present
in the repository.

## C. Explain and demonstrate the cloud compute setup

**On screen:** Switch to Google Cloud Console. Show the selected project
and then open GKE.

**Say:**

"I am using Google Cloud Platform for the cloud infrastructure.

The GKE cluster used for this deployment is named
`iris-prediction-cluster`, and it is located in the `us-central1`
region.

Google Kubernetes Engine provides a managed Kubernetes control plane.
The application workload runs on the cluster's worker-node compute
resources. Kubernetes schedules and manages the application Pods on
those nodes.

I will now show the cluster in the Google Cloud Console."

**On screen actions:**

1.  Open **Kubernetes Engine → Clusters**.
2.  Select `iris-prediction-cluster`.
3.  Show the cluster status and location.
4.  Show the node-pool or node details available in the console.

**Say:**

"This is the GKE cluster used by the deployment. GKE manages the
Kubernetes control plane, while the worker nodes provide compute
capacity for the Pods that run the application."

### Show Artifact Registry

**On screen:** Open **Artifact Registry** and select the repository
containing the IRIS image.

**Say:**

"Google Artifact Registry stores the Docker image produced by the
deployment workflow. The workflow pushes the image here, and GKE uses
the image reference in the Kubernetes deployment to run the
application."

Point to the actual repository and image name shown in the console. Do
not guess or narrate an image tag that is not visible.

### Explain the service account and permissions

**On screen:** Open **IAM & Admin → Service Accounts**. Show the
relevant service account and its granted roles. Then, if needed, show
the GitHub Actions secret names without opening their values.

**Say:**

"GitHub Actions needs an identity that is allowed to access the required
Google Cloud resources.

For this purpose, the workflow uses a Google Cloud service account and
the required IAM permissions for the registry and GKE deployment
operations.

The authentication material is stored in GitHub Actions Secrets rather
than being hardcoded in the repository. This protects sensitive
credentials from being exposed in source code."

**Important:** Do not reveal or read out private key contents or secret
values. Describe only the authentication method and permissions that are
actually configured.

## D. Explain the input files and data

**On screen:** Return to GitHub and show the `week_6` branch file list.

**Say:**

"The main input to this deployment is the IRIS inference application,
together with the model and the dependencies it requires.

The application accepts flower measurements and returns a predicted IRIS
species.

The deployment also depends on configuration files. The Dockerfile
describes how to package the application. The GitHub Actions workflow
describes the automated build, push, and deployment steps. Kubernetes
manifests describe the desired application deployment and how it is
exposed through a Service.

I will briefly open the important files so that their purpose is clear."

**On screen actions:**

-   Open the inference application file and point to the prediction
    endpoint and model-loading or prediction logic.
-   Open the dependency file and point to the required Python packages.
-   Open the model file or model-loading path, if it is stored in the
    repository or packaged as part of the build.
-   Open the Dockerfile.
-   Open the Kubernetes Deployment and Service manifests.
-   Open the GitHub Actions workflow under `.github/workflows/`.

Only describe the actual filenames and implementation you can show.

## E. Explain and demonstrate the sequence of actions performed

**On screen:** Open the GitHub Actions workflow YAML file.

**Say:**

"This workflow automates the deployment steps. It runs on the
GitHub-hosted runner when the configured trigger occurs.

The workflow checks out the repository, authenticates with Google Cloud,
configures Docker authentication for Artifact Registry, builds the
Docker image, pushes the image to the registry, connects to the GKE
cluster, and applies the Kubernetes deployment configuration.

The exact steps are defined in this workflow file."

**On screen actions:**

1.  Point to the workflow trigger.
2.  Point to the repository checkout step.
3.  Point to the Google Cloud authentication step.
4.  Point to the Docker build and push steps.
5.  Point to the GKE credentials or cluster-access step.
6.  Point to the Kubernetes deployment step.

**Say:**

"Now I will show an actual workflow execution."

**On screen:** Open **GitHub → Actions → latest successful deployment
run**.

Show the run, job, and successful steps. Expand relevant steps so the
evaluator can see the build, push, and deployment operations.

**Say:**

"This run shows the automated workflow completing its configured steps.
The image is built and pushed to Artifact Registry, and the deployment
configuration is applied to GKE.

This is the Continuous Deployment part of the assignment: the deployment
process is automated through GitHub Actions rather than requiring me to
manually repeat each deployment command."

If the run shown is not the latest or does not correspond to the
currently deployed image, explain that accurately.

## F. Explain the Dockerfile, scripts, and Kubernetes configuration

### Dockerfile

**On screen:** Open `Dockerfile` in GitHub.

**Say:**

"A Dockerfile contains the instructions used to build a Docker image.

The base-image instruction selects the runtime environment. The
working-directory instruction sets the application directory. The copy
instructions add the application and required files. The dependency
installation step installs the Python packages. The exposed port
documents the port used by the application, and the startup command
launches the inference API.

The result is a Docker image containing the application and the
environment it needs to run."

Point to the instructions that actually exist in your Dockerfile:

-   `FROM` -- selects the base image.
-   `WORKDIR` -- sets the working directory.
-   `COPY` -- copies application files.
-   `RUN` -- executes build-time commands such as dependency
    installation.
-   `EXPOSE` -- documents the application port.
-   `CMD` or `ENTRYPOINT` -- defines the container startup command.

### Inference application

**On screen:** Open the FastAPI inference application.

**Say:**

"This is the inference application. It receives the input measurements,
passes them to the loaded machine learning model, and returns the
predicted species through an API response.

This application is packaged into the Docker image and runs inside the
Kubernetes environment."

### Kubernetes Deployment

**On screen:** Open the actual Deployment YAML or the Deployment details
in GCP.

**Say:**

"The Kubernetes Deployment describes the desired state of the
application. It specifies the container image and the number of replicas
that Kubernetes should maintain.

Kubernetes continuously works to keep the actual state aligned with this
desired state. If a managed Pod becomes unhealthy or is lost, Kubernetes
can create a replacement to maintain the requested replica count."

### Kubernetes Service -- important networking explanation

**On screen:** Open the actual Service YAML in GitHub, then open the GCP
Service details page.

**Say:**

"Pods are not permanent network endpoints. If a Pod is replaced, its IP
address can change. A Kubernetes Service provides a stable way to access
a group of Pods.

In this project, the Service is named `iris-classifier-service`. Its
type is `LoadBalancer`.

The Service selects the application Pods using the label
`app: iris-classifier`. The GCP console shows the Service's external IP
as `34.134.246.110`.

The Service listens on port 80 and forwards traffic to target port 8200,
where the application is listening inside the Pod.

This means that users can access the API through the Service's external
endpoint without needing to know the individual Pod IP addresses."

**On screen:** In GCP, show the Service details and point to:

-   Service name: `iris-classifier-service`
-   Type: `LoadBalancer`
-   External IP: `34.134.246.110`
-   Service port: `80`
-   Target port: `8200`
-   Selector/label: `app: iris-classifier`

The current GCP Service page also shows:

-   Cluster IP: `34.118.237.167`
-   Node port: `31140`
-   Protocol: `TCP`

Explain only the fields that are visible in the console.

### Pod versus container

**On screen:** Open the GKE Deployment and its running Pods.

**Say:**

"A Docker container is a running instance of a Docker image. It contains
the application and its runtime environment.

A Kubernetes Pod is the smallest deployable unit in Kubernetes. A Pod
can contain one or more containers that share networking and storage
resources.

In this project, the IRIS application runs in a container inside a
Kubernetes Pod.

Kubernetes deploys Pods rather than managing standalone containers
directly because Pods provide a common abstraction for managing
container workloads, networking, storage, and lifecycle.

The Deployment manages the desired number of Pods, and the Service
provides a stable network endpoint to reach the selected Pods."

## G. Explain errors encountered and how they were resolved

**On screen:** Show relevant previous GitHub Actions logs, GCP error
messages, or configuration changes if available.

**Say:**

"During implementation, I had to check the configuration across the
application, Google Cloud permissions, container registry, and
Kubernetes deployment.

When a workflow or deployment step did not work as expected, I used the
error output and service configuration to identify the issue, corrected
the relevant configuration or permissions, and reran the required step.

The main troubleshooting areas in a deployment like this include Google
Cloud IAM permissions, Artifact Registry authentication, GKE cluster
access, image references, Kubernetes manifests, and Service networking.

I am showing the actual errors and fixes that I encountered here."

**Important:** Replace this general explanation with your actual error
messages and the exact fixes you applied if you have those logs. Do not
present a possible error as an error you definitely encountered.

## H. Demonstrate the working pipeline in GCP

**On screen:** Open GKE → Workloads → `iris-classifier-deployment`.

**Say:**

"Now I will demonstrate the deployed application in Google Cloud.

The Deployment is named `iris-classifier-deployment`. The GCP Service
details currently show two out of two Pods available.

I will open the Deployment and show the running Pods."

**On screen actions:**

1.  Open the Deployment.
2.  Show its status and desired/available replicas.
3.  Open the Pod list.
4.  Show both Pods in `Running` state.
5.  Open a Pod's details and show the container image reference.
6.  Return to the Service page and show its external endpoint.

The Service details previously showed these two running Pods:

-   `iris-classifier-deployment-56cb8b78f6-ccqpx` -- `Running`
-   `iris-classifier-deployment-56cb8b78f6-94djr` -- `Running`

Their displayed internal Pod IPs were `10.94.128.13` and `10.94.128.14`.
These are internal addresses, not public API URLs.

**Say:**

"The Pods are running inside the cluster. The LoadBalancer Service
exposes the application externally and forwards traffic to the selected
application Pods."

## I. Explain output files/data and demonstrate a prediction

**On screen:** Open the live FastAPI documentation at:

`http://34.134.246.110/docs`

**Say:**

"This is the FastAPI Swagger documentation for the deployed IRIS
inference service.

I will now test the application by sending a prediction request."

**On screen actions:**

1.  Find the prediction endpoint.
2.  Expand it.
3.  Click **Try it out**.
4.  Enter valid sample measurements using the exact request schema
    displayed by the API.
5.  Click **Execute**.
6.  Show the HTTP response code and prediction response.

**Say after the successful response:**

"The API has accepted the input and returned a prediction. This
demonstrates that the deployed inference application is responding
through the public Kubernetes Service endpoint.

The input consists of the flower measurements, and the output contains
the prediction returned by the model."

### Show the root and health endpoints

**On screen:** Open the root endpoint:

`http://34.134.246.110/`

The previously verified response was:

``` json
{
  "service": "Iris Species Prediction Service",
  "student": "Nitin Chauhan (22f2001251)",
  "status": "online",
  "version": "1.0.0"
}
```

Then show the health endpoint if it is available at the route configured
by your application. The previously verified health response was:

``` json
{
  "status": "ok",
  "model_loaded": true
}
```

**Say:**

"The root endpoint confirms that the service is online. The health
endpoint confirms that the application is healthy and that the model is
loaded.

Together with the successful prediction request, these checks
demonstrate that the deployed API is working."

**Output explanation:**

"The input to the API is a set of IRIS flower measurements. The output
is the predicted IRIS species returned in the API response. The exact
output fields are visible in the response generated by the prediction
endpoint."

## Optional Task 6 -- MLflow model bundled in the image

**On screen:** Show the relevant Docker build logic and model-loading
code only if you implemented this optional task.

**Say:**

"As an optional extension, the assignment describes fetching the best
model from the MLflow Model Registry during the Docker build and
packaging it into the image.

If this is implemented, the container can load the bundled model locally
at runtime without needing to contact MLflow for each prediction.

Here is the relevant implementation."

Do not claim Task 6 is complete unless you have actually implemented and
verified it.

## J. Explain learnings and conclude

**On screen:** Return to the successful GitHub Actions run, then finish
on the live API documentation or successful prediction response.

**Say:**

"Through this assignment, I learned how to connect application code,
Docker, a container registry, GitHub Actions, and Kubernetes into an
automated deployment pipeline.

I learned how to:

1.  Containerize a machine learning inference API using Docker.
2.  Build and publish Docker images to Google Artifact Registry.
3.  Configure Google Cloud service-account authentication and IAM
    permissions.
4.  Automate deployment operations using GitHub Actions.
5.  Deploy and manage application workloads using Google Kubernetes
    Engine.
6.  Understand the difference between a Docker container and a
    Kubernetes Pod.
7.  Use Kubernetes Deployments to maintain application replicas.
8.  Use Kubernetes Services and LoadBalancer networking to expose an
    application.
9.  Verify a deployed machine learning API using health checks and
    prediction requests.

The key learning is that Continuous Deployment automates the path from a
code change to a running application in the cloud.

With this, I have completed my demonstration of the Week 6 MLOps
assignment.

Thank you."

------------------------------------------------------------------------

# Final recording checklist

Before submitting, verify that the video includes all of the following:

-   [ ] Problem statement explained.
-   [ ] Approach and deployment architecture explained.
-   [ ] GCP project, cluster, and compute configuration demonstrated.
-   [ ] Input application, model, and dependency files explained.
-   [ ] Sequence of actions in GitHub Actions demonstrated.
-   [ ] Dockerfile, inference code, Deployment, and Service
    configuration explained.
-   [ ] Actual errors and their resolutions discussed, if applicable.
-   [ ] Working GCP deployment and running Pods demonstrated.
-   [ ] Prediction input and API output demonstrated.
-   [ ] Learnings and conclusion explained.
-   [ ] Repository link and video are both ready for submission.

## Final URLs to use during the demonstration

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Purpose                             URL
  ----------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  API root                            `http://34.134.246.110/`

  FastAPI documentation               `http://34.134.246.110/docs`

  GCP project                         `https://console.cloud.google.com/welcome?project=project-97a8c7d5-b469-40bc-80c`

  GKE cluster                         `https://console.cloud.google.com/kubernetes/clusters/details/us-central1/iris-prediction-cluster?project=project-97a8c7d5-b469-40bc-80c`

  Kubernetes Service                  `https://console.cloud.google.com/kubernetes/service/us-central1/iris-prediction-cluster/default/iris-classifier-service/overview?project=project-97a8c7d5-b469-40bc-80c`

  Kubernetes Deployment               `https://console.cloud.google.com/kubernetes/deployment/us-central1/iris-prediction-cluster/default/iris-classifier-deployment?project=project-97a8c7d5-b469-40bc-80c`
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**Final reminder:** The GCP Service page was observed showing the
LoadBalancer IP `34.134.246.110`, ports `80 → 8200`, and two running
Pods. Recheck the live status and endpoint immediately before recording,
because cloud resources and IP assignments can change.
