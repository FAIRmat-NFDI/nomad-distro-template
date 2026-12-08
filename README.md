![docker image](https://github.com/{{ repository }}/actions/workflows/docker-publish.yml/badge.svg)

{% if include_template_section == "true" -%}
# NOMAD Oasis Distribution *Template*
This repository is a template for creating your own custom NOMAD Oasis distribution image.
Click [here](https://github.com/new?template_name=nomad-distro-template&template_owner=FAIRmat-NFDI)
to use this template, or click the `Use this template` button in the upper right corner of
the main GitHub page for this template.

> [!CAUTION]
> The templated repository will run a GitHub action on creation which might take a few minutes.
> After the workflow finishes you should refresh the page and this message should disappear.
> If this message persists you might need to trigger the workflow manually by navigating to the
> "Actions" tab at the top, clicking "Template Repository Initialization" on the left side,
> and triggering it by clicking "Run workflow" under the "Run workflow" button on the right.

{% endif -%}
# {{ repository_owner }}'s NOMAD Oasis Distribution

This is the NOMAD Oasis distribution of {{ repository_owner }}.
Below are instructions for how to [deploy this distribution](#deploying-the-distribution)
and how to customize it through [adding plugins](#adding-a-plugin).

> [!IMPORTANT]
> Depending on the settings of the owner of this repository, the distributed image might
> be private and require authentication to pull.
> If you want to keep the image private you need to configure and use a personal access
> token (PAT) according to the instructions in the GitHub docs [here](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#authenticating-with-a-personal-access-token-classic).
> If you want to make the image public (recommended), you should make sure that your
> organization settings allow public packages and make this package public after building it.
> You can read more about this in the GitHub docs [here](https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility).

> [!TIP]
> In order for others to find and learn from your distribution we in FAIRmat would
> greatly appreciate it if you would add the topic `nomad-distribution` by clicking the
> ⚙️ next to "About" on the main GitHub page for this repository.

In this README you will find instructions for:
1. [Deploying with Docker](#deploying-with-docker)
2. [Deploying with Kubernetes](#deploying-with-kubernetes)
3. [Configuring Worker Replicas and Resource Limits](#configuring-worker-replicas-and-resource-limits)
4. [Adding a plugin](#adding-a-plugin)
5. [The jupyter image](#the-jupyter-image)
6. [Using Docker image via plugin](#using-docker-image-via-plugin)
7. [Automated unit and example upload tests in CI](#automated-unit-and-example-upload-tests-in-ci)
8. [Setup regular package updates with Dependabot](#set-up-regular-package-updates-with-dependabot)
9. [Customizing Documentation](#customizing-documentation)
10. [Backing up the Oasis](#backing-up-the-oasis)
11. [Enabling NOMAD Actions](#enabling-nomad-actions)
12. [Updating the distribution from the template](#updating-the-distribution-from-the-template)
13. [Solving common issues](#faqtrouble-shooting)

## Deploying with Docker

Below are instructions on how to deploy this NOMAD Oasis distribution using Docker. This is the default recommended way to get started.

### Quick-start for a local Oasis

This section covers the minimal steps for getting an Oasis running locally. Note that before publishing your Oasis in any network, you need to take also the steps shown in [the before entering production section](#steps-before-entering-production).

1. Make sure you have [docker](https://docs.docker.com/engine/install/) installed.
   Docker nowadays comes with `docker compose` built in. Prior, you needed to
   install the stand-alone [docker-compose](https://docs.docker.com/compose/install/).

2. Clone the repository or download the repository as a zip file.

    ```sh
    git clone https://github.com/{{ repository }}.git
    cd {{ repository_name }}
    ```

    or

    ```sh
    curl -L -o {{ repository_name }}.zip "https://github.com/{{ repository }}/archive/main.zip"
    unzip {{ repository_name }}.zip
    cd {{ repository_name }}
    ```

3. _On Linux only,_ recursively change the owner of the `.volumes` directory to the nomad user (1000)

    ```sh
    sudo chown -R 1000 .volumes
    ```

4. Create a file for environment variables

    Before running the containers, you should create a `.env` and a `.env.north` files in the root of the repository. This file is used to store sensitive information and is ignored by git.

    If you want to generate the them with random secrets you can also run the following script from the root of the repository:

    ```sh
    bash scripts/generate-env.sh
    ```

    Alternatively you can create the `.env` and a `.env.north` files manually, At a minimum, you should add a secure secret for the API to `.env`:

    ```
    NOMAD_SERVICES_API_SECRET='***'
    NOMAD_NORTH_HUB_SERVICE_API_TOKEN='***'
    ```

    If you want to use the NORTH (NOMAD Remote Tools Hub) you also need to add the following variables to the `.env.north` file:

    ```
    SERVICE_API_TOKEN='***'
    JUPYTERHUB_CRYPT_KEY='***'
    ```
    The `SERVICE_API_TOKEN` and `NOMAD_NORTH_HUB_SERVICE_API_TOKEN` should be the same and will be used for authentication between the NORTH and the NOMAD API.

    Note: The keys should be at least 64 characters long that can be generated with: `openssl rand -hex 32`


5. Pull the images specified in the `docker-compose.yaml`

    Note that the image needs to be public or you need to provide a PAT (see "Important" note above).

    ```sh
    docker compose pull
    ```


6. And run it with docker compose in detached (--detach or -d) mode

    ```sh
    docker compose up -d
    ```

7. (Optional) You can now test that NOMAD is running with

    ```sh
    curl localhost/backend/alive
    ```

8. Finally, open [http://localhost](http://localhost) in your browser to start using your new NOMAD Oasis.

   The GUI is served from the root path, while the NOMAD API and other backend services live under `/backend` (e.g. `http://localhost/backend/api/v1`). Links using the former `/nomad-oasis` base path are redirected automatically.

You can find more details on setting up and maintaining an Oasis in the NOMAD docs here: [https://nomad-lab.eu/prod/v1/staging/docs/howto/oasis/configure.html](https://nomad-lab.eu/prod/v1/staging/docs/howto/oasis/configure.html)

### Running with rootless Docker or rootless Podman

<details>
<summary>Show setup instructions</summary>

The same `docker-compose.yaml` accepts runtime settings from `.env` or the shell.
With no overrides, it retains the Docker socket and ports 80/443.

| Variable | Default | Purpose |
| --- | --- | --- |
| `DOCKER_SOCKET` | `/var/run/docker.sock` | Host socket mounted into NORTH |
| `HTTP_PORT` | `80` | Published HTTP port |
| `HTTPS_PORT` | `443` | Published HTTPS port; TLS still requires the configuration below |
| `NOMAD_USERNS_MODE` | Empty (runtime default) | User namespace mode for app and all NOMAD workers |
| `NOMAD_SERVICES_API_PORT` | Value of `HTTP_PORT` | Public API port, which can differ when using an external reverse proxy |
| `NORTH_OAUTH_CALLBACK_URL` | `http://localhost/backend/north/hub/oauth_callback` | Public NORTH login callback |

For local HTTP access on port 8080 with rootless Podman, add these settings to
the `.env` file created above:

```dotenv
HTTP_PORT=8080
HTTPS_PORT=8443
NOMAD_USERNS_MODE=keep-id:uid=1000,gid=1000
NORTH_OAUTH_CALLBACK_URL=http://localhost:8080/backend/north/hub/oauth_callback
```

On Linux, enable the user API socket and select it before starting Compose:

```sh
systemctl --user enable --now podman.socket
export DOCKER_SOCKET="$XDG_RUNTIME_DIR/podman/podman.sock"
podman compose up -d
```

**Note:** If you're using podman-compose, v1.6 or higher is required to support nested interpolation syntax used in this docker-compose file.

The bind-mounted `.volumes/fs` directory must be writable by the user running
Podman. The Docker-specific `sudo chown -R 1000 .volumes` step above is not the
ownership rule for this mode: `keep-id` maps the invoking user to container UID
1000. On SELinux hosts, bind mounts and socket access also require appropriate
label configuration; see the [Podman socket documentation](https://docs.podman.io/en/latest/markdown/podman-system-service.1.html).

For rootless Docker, leave `NOMAD_USERNS_MODE` unset and select
`$XDG_RUNTIME_DIR/docker.sock`. Its bind-mount ownership needs separate
preparation because container UID 1000 maps to a subordinate host UID; see
[Docker UID mapping](https://docs.docker.com/engine/security/rootless/uid-gid-mapping/).

The optional `cpu_worker` and `gpu_worker` services remain commented out. When
enabled, both inherit the namespace setting and filesystem mount from
`x-nomad-base`. GPU device access must also be configured for the selected runtime;
the included NVIDIA reservation is the Docker configuration.

When changing the public hostname or enabling HTTPS, update the NOMAD public
API settings and `NORTH_OAUTH_CALLBACK_URL` together. For a nonstandard HTTPS
port, also update the HTTP-to-HTTPS redirect in `configs/nginx_https.conf`,
which otherwise targets port 443.

</details>

### Steps before entering production

Before you can host your Oasis securely under a domain, you will have to go through a few additional steps

1. Setting up host name

   In production, your Oasis will be available under a domain name of your choice. This means that in some DNS server there is a record that points a domain name to your Oasis IP address.

   Once this domain name is available, it needs to be configured in a few places. The examples below assume that your Oasis is available under `oasis.example.org`:

   1. In the NOMAD configuration, set the `services.api_host` field in `configs/nomad.yaml`. Use only the host name (including any subdomain), without `https://` or a path:

      ```yaml
      services:
        api_host: oasis.example.org
      ```

      Note that `configs/nomad.yaml` is built into the NOMAD image. For the change to take effect, either commit and push it so that a new image is built, or mount your local file into every running NOMAD service by uncommenting the `./configs/nomad.yaml:/app/nomad.yaml` line under `x-nomad-base.volumes` in `docker-compose.yaml`.

   2. In `docker-compose.yaml`, update the login callback URL of the `north` service:

      ```yaml
      OAUTH_CALLBACK_URL: "http://oasis.example.org/backend/north/hub/oauth_callback"
      ```

      Once you enable HTTPS (see the next step), this URL must use `https://` instead.

2. Configuring Secure HTTP and HTTPS Connections

   By default `docker-compose.yaml` uses the HTTP protocol for communication. This works for testing, but before entering production you must secure your setup with HTTPS; otherwise, any communication with the server-including credentials and sensitive data-can be compromised.

   The first step is to add a configuration to your `nomad.yaml` (the default configuration is stored in `configs/nomad.yaml`) that makes sure that HTTPS protocol is used by the links that the platform creates:

   ```yaml
   services:
     https: true
   ```

   Also change the `OAUTH_CALLBACK_URL` of the `north` service in `docker-compose.yaml` to use `https://`, e.g. `https://oasis.example.org/backend/north/hub/oauth_callback`.

   The second step is to setup a TLS certificate. The certificate must be issued for your Oasis host name, and it also needs to be
   renewed periodically. Depending on your setup, you have several options:

   1. You already have a certificate.

      In this case, you just need the certificate and key files.

   2. Free certificate from Let's Encrypt

      [Let's Encrypt](https://letsencrypt.org/) provides free TLS certificates for those who control a domain name. Follow their tutorials for instructions on generating a certificate. For example [with ACME client `certbot`](https://phoenixnap.com/kb/letsencrypt-docker).

   3. Self-signed certificate

      For testing, you can create a [self-signed certificate](https://en.wikipedia.org/wiki/Self-signed_certificate). Note that self-signed certificates are not recommended for production since they are not trusted by browsers. You can generate one with:

      ```sh
      mkdir tls
      openssl req -x509 -nodes -days 365 \
        -newkey rsa:2048 \
        -keyout ./tls/selfsigned.key \
        -out ./tls/selfsigned.crt \
        -subj "/CN=localhost"
      ```

      When testing under your own host name, replace `localhost` in the `CN` with it, e.g. `-subj "/CN=oasis.example.org"`.

   To start using a TLS certificate, update the `proxy` configuration in `docker-compose.yml`:
   ```diff
   - # HTTP
   - - ./configs/nginx_http.conf:/etc/nginx/conf.d/default.conf:ro

   + # HTTPS
   + - ./configs/nginx_https.conf:/etc/nginx/conf.d/default.conf:ro
   + - ./tls/selfsigned.crt:/etc/nginx/tls/mounted-nomad-oasis.crt:ro  # Path to your TLS certificate
   + - ./tls/selfsigned.key:/etc/nginx/tls/mounted-nomad-oasis.key:ro  # Path to your TLS private key
   ```


#### Updating the image
Any pushes to the main branch of this repository, such as when [adding a plugin](#adding-a-plugin), will trigger a pipeline that generates a new app and jupyter image.

1. To update your local image you need to shut down NOMAD using

    ```sh
    docker compose down
    ```

    and then repeat steps 5. and 7. above.

2. You can remove unused images to free up space by running

    ```sh
    docker image prune -a
    ```

#### NOMAD Remote Tools Hub (NORTH)

1. (First time only) Make sure that you follow the instruction about [post installation steps](https://docs.docker.com/engine/install/linux-postinstall/) to create the docker group and add your user:

    1. Create the docker group.
        ```sh
        sudo groupadd docker
        ```
    2. Add your user to the docker group.

        ```sh
        sudo usermod -aG docker $USER
        ```
    3. Log out and log back in so that your group membership is re-evaluated.

        If you're running Linux in a virtual machine, it may be necessary to restart the virtual machine for changes to take effect.

        You can also run the following command to activate the changes to groups:

        ```sh
        newgrp docker
        ```

    > [!NOTE]
    >
    > On MacOS, you may need to explicitly say that the NORTH service should run under root. You can do this but adding this to the `north` service:
    > ```
    > user: root
    > ```

2. Customize the previously generated `.env.north` file with the correct values for your Keycloak instance.

Please see the [Jupyter image](#the-jupyter-image) section below for more information on the jupyter NORTH image being generated in this repository.

NORTH and its tool containers use `nomad_oasis_north_network`. The NOMAD app and
Nginx are on both networks so notebooks can use the NOMAD API and Nginx can proxy
tool sessions. Elasticsearch, MongoDB, Temporal, and the workers use the backend
network only.

When upgrading an Oasis where NORTH tools still share `nomad_oasis_network` with
the backend, follow these steps to move tool sessions to `nomad_oasis_north_network`.

1. Ask users to save their changes in the tool's `work` folder and move any files
   they want to keep from other container-local folders into `work`. NORTH mounts
   `work` from the host, so saved files there will be available after relaunch.
2. Stop the running NORTH tool servers in JupyterHub before applying the updated
   Compose file. DockerSpawner removes each tool container when it stops and
   creates a new container on `nomad_oasis_north_network` at the next launch.
3. After the update, check that `nomad_oasis_network` has no leftover NORTH tool
   containers. Launch a fresh notebook, verify that a NOMAD API request succeeds,
   and confirm that the notebook cannot connect directly to Elasticsearch or MongoDB.


### For an existing Oasis

If you already have an Oasis running you only need to change the image in
`docker-compose.yaml` (either by setting `APP_IMAGE` in your `.env` or updating `x-images.nomad` in `docker-compose.yaml`) with `ghcr.io/{{ image_name }}:main`.

If you want to use the `nomad.yaml` from this repository you also need to comment out
the inclusion of the `nomad.yaml` under the volumes key of `x-nomad-base` in
`docker-compose.yaml`.

```yaml
volumes:
  # - ./configs/nomad.yaml:/app/nomad.yaml
```

To run the new image you can follow steps 5. and 7. [above](#for-a-new-oasis).


## Deploying with Kubernetes

As an alternative to Docker Compose, you can deploy NOMAD Oasis on Kubernetes using Helm.
A minimal `values.yaml` for single-node clusters (Minikube, Kind, k3s, etc.) is provided in the [`kubernetes/`](kubernetes/) directory.

1. Make sure you have [Helm](https://helm.sh/docs/intro/install/) (>= 3.x) and [kubectl](https://kubernetes.io/docs/tasks/tools/) installed, and a running Kubernetes cluster.

2. Add the NOMAD Helm repository:

    ```sh
    helm repo add nomad https://fairmat-nfdi.github.io/nomad-helm-charts
    helm repo update
    ```

3. Install the chart using the provided values file:

    ```sh
    helm install nomad-oasis nomad/default -f kubernetes/values.yaml --timeout 15m
    ```

4. Watch the pods come up:

    ```sh
    kubectl get pods -w
    ```

5. Once all pods are running, access the Oasis via port-forward:

    ```sh
    kubectl port-forward svc/nomad-oasis-proxy 80:80
    ```

    Then open [http://localhost](http://localhost) in your browser.

> [!NOTE]
> **Secrets:** The API secret is auto-generated by default. For production, you can
> provide your own by creating a Kubernetes secret and referencing it in your values:
>
> ```sh
> kubectl create secret generic nomad-api-secret --from-literal=password='<your-secret-here>'
> ```
>
> ```yaml
> # in kubernetes/values.yaml
> nomad:
>   secrets:
>     api:
>       existingSecret: "nomad-api-secret"
>       key: password
>       autoGenerate: false
> ```
>
> If JupyterHub (NORTH) is enabled, you should also set the hub service API token:
>
> ```sh
> kubectl create secret generic nomad-hub-token --from-literal=token='<your-token-here>'
> ```
>
> ```yaml
> nomad:
>   secrets:
>     north:
>       hubServiceApiToken:
>         existingSecret: "nomad-hub-token"
>         key: token
> ```

> [!TIP]
> To use your own distribution image, update the `nomad.image` section in `kubernetes/values.yaml`
> to point to your container registry (e.g. `ghcr.io/<your-org>/<your-repo>:main`).

For the full list of Helm chart options, environment-specific values files (AWS, Minikube, Kind),
and advanced configuration, see the [nomad-helm-charts](https://github.com/FAIRmat-NFDI/nomad-helm-charts) repository.

## Configuring Worker Replicas and Resource Limits

The `docker-compose.yaml` file is configured to run four worker replicas by default, with each limited to 4 CPU cores and 8GB of RAM. You can adjust these values to match the capacity of your server.

The relevant configuration is located in the `worker` service definition within the `docker-compose.yaml` file:

```yaml
services:
  worker:
    ...
    deploy:
      replicas: 4
      resources:
        limits:
          cpus: "4.0" # Maximum 4 CPU cores
          memory: 8G # Maximum 8GB RAM
```

-   `replicas`: The number of container instances to run for the worker service.
-   `cpus`: The maximum number of CPU cores the container can use.
-   `memory`: The maximum amount of memory the container can use.

Adjust these values based on your server's available resources to optimize performance.

## Adding a plugin

By default, no plugins are included in this distribution. You can find a list of available NOMAD plugins [here](https://nomad-lab.eu/prod/v1/oasis/gui/search/plugins). For a list of official plugins provided by FAIRmat, please see [here](https://github.com/FAIRmat-NFDI/.github/blob/main/profile/README.md). For inspiration, you can also check the list of [plugins that are installed on the production NOMAD deployment hosted by FAIRmat](https://gitlab.mpcdf.mpg.de/nomad-lab/nomad-distro/-/raw/main/pyproject.toml?ref_type=heads).

To add a new plugin to the docker image you should add it to the plugins table in the [`pyproject.toml`](pyproject.toml) file.

Here you can put either plugins distributed to PyPI, e.g.

```toml
[project.optional-dependencies]
plugins = [
  "nomad-material-processing>=1.0.0",
  "nomad-north-jupyter>=0.1.0",
]
```

or plugins in a git repository with either the commit hash

```toml
[project.optional-dependencies]
plugins = [
  "nomad-measurements @ git+https://github.com/FAIRmat-NFDI/nomad-measurements.git@71b7e8c9bb376ce9e8610aba9a20be0b5bce6775",
]
```

or with a tag

```toml
[project.optional-dependencies]
plugins = [
  "nomad-measurements @ git+https://github.com/FAIRmat-NFDI/nomad-measurements.git@v0.0.4"
]
```

To add a plugin in a subdirectory of a git repository you can use the `subdirectory` option, e.g.

```toml
[project.optional-dependencies]
plugins = [
  "ikz_pld_plugin @ git+https://github.com/FAIRmat-NFDI/AreaA-data_modeling_and_schemas.git@30fc90843428d1b36a1d222874803abae8b1cb42#subdirectory=PVD/PLD/jeremy_ikz/ikz_pld_plugin"
]
```

Once the changes have been committed to the main branch, the new image will automatically
be generated.

## The Jupyter image

In addition to the Docker image for running the oasis, this repository also builds a custom NORTH image for running a jupyter hub with the installed plugins.
This image has been added to the [`configs/nomad.yaml`](configs/nomad.yaml) during the initialization of this repository and should therefore already be available in your Oasis under "Analyze / NOMAD Remote Tools Hub / jupyter"

We currently use `quay.io/jupyter/base-notebook:2025-04-14` as our base image for Jupyter (see Dockerfile). While it includes the necessary Python packages, it does not come with `R` or `Julia` pre-installed.
If you need support for those languages, you can switch to `quay.io/jupyter/datascience-notebook:2025-04-04`, which includes both `R` and `Julia`.
The Jupyter image does not include `gcc` or `build-essential` by default. If you want to allow users to install Python packages that require compilation while running a notebook, you'll need to install these tools in the [Dockerfile](./Dockerfile#L172) or switch the base image to `quay.io/jupyter/datascience-notebook:2025-04-04`.
However, including these packages can increase the image size and may introduce security risks if arbitrary code is compiled at runtime.

Note that the `base-notebook` image is more lightweight and uses less disk space compared to the `datascience-notebook` image.

The image is quite large and might cause a timeout the first time it is run. In order to avoid this you can pre pull the image with:

```sh
docker pull ghcr.io/{{ image_name }}/jupyter:main
```

If you want additional python packages to be available to all users in the jupyter hub you can add those to the jupyter table in the [`pyproject.toml`](pyproject.toml):

```toml
[project.optional-dependencies]
jupyter = [
  "voila",
  "ipyaggrid",
  "ipysheet",
  "ipydatagrid",
  "jupyter-flex",
]
```

## Using Docker image via plugin

The recommended way to integrate the Docker image e.g., Jupyter into your NOMAD Oasis is through the plugin entry point system. This approach is cleaner, more maintainable, and automatically handles all necessary configurations.

[`nomad-north-jupyter`](https://github.com/FAIRmat-NFDI/nomad-north-jupyter) is a NOMAD plugin that provides a containerized JupyterLab environment for interactive analysis within NORTH (NOMAD Remote Tools Hub). This plugin has been added to this distribution by default via `pyproject.toml`. In `nomad.yaml`, the `NORTHTool` entry point is configured to use the [custom Jupyter image](#the-jupyter-image) built in this repository.

## Automated Unit and Example Upload Tests in CI

By default, all unit tests from every plugin are executed to ensure system stability and catch potential issues early. These tests validate core functionality and help maintain consistency across different plugins.

In addition to unit tests, the pipeline also verifies that all example uploads can be processed correctly. This ensures that any generated entries do not contain error messages, providing confidence that data flows through the system as expected.

For example upload tests, the CI uses the image built in the Build Image step. It then runs the Docker container and starts up the application to confirm that it functions correctly. This approach ensures that if the pipeline passes, the app is more likely to run smoothly in a Dockerized environment on a server, not just locally.

If you need to disable tests for specific plugins, update the **PLUGIN_TESTS_PLUGINS_TO_SKIP** variable in [.github/workflows/docker-publish.yml](./.github/workflows/docker-publish.yml#L21) by adding the plugin names to the existing list.

## Set Up Regular Package Updates with Dependabot

Dependabot is already configured in the repository's CI setup, but you need to enable it manually in the repository settings.

To enable Dependabot, go to Settings > Code security and analysis in your GitHub repository. From there, turn on Dependabot alerts and version updates. Once enabled, Dependabot will automatically check for dependency updates and create pull requests when new versions are available.

This automated process helps ensure that your dependencies stay up to date, improving security and reducing the risk of vulnerabilities.

## Customizing Documentation

By default, no documentation is built into the Oasis image. Instead, links to the official, versioned NOMAD documentation at [https://docs.nomad-lab.eu](https://docs.nomad-lab.eu) will be used. However, if you'd like to serve customized documentation from your Oasis instance, and change the GUI links to lead to them, you can follow these steps:

1. First, [fork the nomad-docs repository](https://github.com/FAIRmat-NFDI/nomad-docs/fork).
2. Make your desired changes in your fork.
3. In the [.github/workflows/docker-publish.yml](./.github/workflows/docker-publish.yml#L19) file, set **both** of the following variables:
   - `NOMAD_DOCS_REPO`: the URL of your forked repository.
   - `NOMAD_DOCS_REPO_REF`: the branch, tag, or commit to build, e.g. the tag matching your `nomad-lab` version.
4. In your `nomad.yaml`, change the documentation URL to point to the `/docs` subpath of your Oasis:

   ```yaml
   documentation:
     url: '<your-public-oasis-url>/docs`
   ```

The documentation is only built when both variables are set, and is then served under `/docs` on your Oasis. When building the image locally, you can pass the same values as build arguments:

```sh
docker build \
  --build-arg NOMAD_DOCS_REPO=https://github.com/<your-org>/nomad-docs.git \
  --build-arg NOMAD_DOCS_REPO_REF=<branch-tag-or-commit> \
  .
```

## Backing up the Oasis

For detailed instructions on backing up the data on your Oasis we recommend reading the
[NOMAD documentation on administration](https://nomad-lab.eu/prod/v1/staging/docs/howto/oasis/administer.html#backups).

As part of this repository there is a bash script for running the mongodump in `scripts/backup-mongo.sh`.
1. Make sure you are in the top directory of this repository and that the `mongo` service (container `nomad_oasis_mongo`) is running.

2. Run the script:

    ```sh
    bash scripts/backup-mongo.sh
    ```

3. Check that a `nomad_oasis_v1` mongodump was created in `.volumes/mongo` and that the
dump was added to the logfile.

    ```sh
    ls .volumes/mongo
    cat .volumes/mongo/backup.log
    ```

4. (Optional) Add the script to the crontab to run for example every night at 2 am.
From the top directory of this repository, run:

    ```sh
    (crontab -l 2>/dev/null; echo "0 2 * * * bash $(realpath scripts/backup-mongo.sh)") | crontab -
    ```

    Finally, check that the cronjob was added:

    ```sh
    crontab -l
    ```

> [!CAUTION]
> This will only dump the NOMAD mongo data onto the server. It is still up to you
> to setup a proper backup of the dump in the `.volumes/mongo` directory as well as all
> the raw files in the `.volumes/fs` directory.

## Enabling NOMAD Actions

To enable NOMAD Actions, you need to decide whether you need a CPU worker, a GPU worker, or both, and then make the following changes:

1.  **Enable the required worker service(s) in `docker-compose.yaml`:**

    Uncomment the `cpu_worker` service, the `gpu_worker` service, or both in the `docker-compose.yaml` file depending on your needs.

2.  **Enable the corresponding build step(s) in the Docker publish workflow:**

    In the `.github/workflows/docker-publish.yml` file, uncomment the build step(s) corresponding to the worker(s) you enabled in the `docker-compose.yaml` file.

3.  **Adjust deployment resources:**

    If necessary, adjust the deployment resources (e.g., CPU, memory, replicas) for the enabled worker service(s) in the `docker-compose.yaml` file to match your server's capacity.

## Releasing the distribution

Every push to `main` or `develop` publishes images tagged with the branch name. To
publish a release, push a tag `vX.Y.Z` on a commit on `main`:

```sh
git tag -a v1.0.0 -m v1.0.0 origin/main
git push origin v1.0.0
```

This runs [release.yml](.github/workflows/release.yml). It checks that the tag is on
`main` and that `uv.lock` is up to date, runs the plugin tests, publishes
`ghcr.io/{{ image_name }}:v1.0.0` and `ghcr.io/{{ image_name }}/jupyter:v1.0.0`
(and moves `latest` to them), tests the images and creates a GitHub release with the
image names and the NOMAD versions. It is safe to re-run: the images are pushed again
and an existing release is left as it is.

## Updating the distribution from the template

In order to update an existing distribution with any potential changes in the template you can add a new `git remote` for the template and merge with that one while allowing for unrelated histories:

```sh
git remote add template https://github.com/FAIRmat-NFDI/nomad-distro-template
git fetch template
git merge template/main --allow-unrelated-histories
```

Most likely this will result in some merge conflicts which will need to be resolved. At the very least the `Dockerfile` and GitHub workflows should be taken from "theirs":

```sh
git checkout --theirs Dockerfile
git checkout --theirs .github/workflows/docker-publish.yml
git checkout --theirs .github/workflows/release.yml
```

The lock file merge conflicts can be resolved to use your versions instead of the template repository resolution.
```sh
git checkout --ours uv.lock
```

For detailed instructions on how to resolve the merge conflicts between different version we refer you to the latest template release [notes](https://github.com/FAIRmat-NFDI/nomad-distro-template/releases/latest)

Once the merge conflicts are resolved you should add the changes and commit them

```sh
git add -A
git commit -m "Updated to new distribution version"
```

Ideally all workflows should be triggered automatically but you might need to run the initialization one manually by navigating to the "Actions" tab at the top, clicking "Template Repository Initialization" on the left side, and triggering it by clicking "Run workflow" under the "Run workflow" button on the right.

## Migration steps

Sometimes there are significant changes in these distribution templates, and you will be required to take additional action upon updating to a newer version.

For detailed migration instructions, please refer to the [NOMAD Oasis Migration Guide](https://docs.nomad-lab.eu/howto/oasis/migrate.html).

For the migration from NOMAD 1.4.3 to 2.0, `docker-compose.es7.yaml` provides a temporary
Elasticsearch 7 service alongside the Elasticsearch 9 service in `docker-compose.yaml`.
Use both files only during direct index migration, following the
[NOMAD 2.0 migration guide](https://docs.nomad-lab.eu/howto/oasis/migrate/v2.0.html).
Rebuilding the search index from MongoDB and archive files does not require this overlay.

## FAQ/Trouble shooting

<details>
<summary>MongoDB refuses to start on newer Linux kernels</summary>

If the `mongo` container fails to start, check its logs:

```sh
docker compose logs mongo
```

The following message indicates a known incompatibility between MongoDB's
TCMalloc allocator and newer Linux kernels:

```text
MongoDB cannot start: Linux kernel versions 6.19 and newer has a known incompatibility with this version of MongoDB.
```

Containers use the kernel of their Linux host (or the Linux VM provided by your
container runtime on macOS/Windows). Changing the NOMAD image does not change
that kernel. The Oasis administrator must apply the appropriate workaround:

1. **Prefer updating the host or container-runtime VM kernel.** According to
   [MongoDB's platform support notes](https://www.mongodb.com/docs/manual/administration/production-notes/#platform-support-notes),
   the kernel incompatibility affects versions 6.19 through 7.0.13 and is resolved
   in 7.0.14 and later. However, some MongoDB versions may still reject newer
   kernels: [issue #245](https://github.com/FAIRmat-NFDI/nomad-distro-template/issues/245)
   reports MongoDB 8.0.28 refusing to start on kernel 7.1.5. If this happens, try
   the environment-variable workaround below.

2. **If updating the kernel is not possible or MongoDB still refuses to start,**
   add this entry to the existing `mongo.environment` list in `docker-compose.yaml`,
   keeping the other entries:

   ```yaml
   services:
     mongo:
       environment:
         - MONGO_DATA_DIR=/data/db
         - MONGO_LOG_DIR=/dev/null
         - GLIBC_TUNABLES=glibc.pthread.rseq=1
   ```

   This [reported workaround](https://miliucci.org/post/mongodb-tcmalloc-rseq/)
   may reduce performance. Recreate the container to apply it, then check the logs:

   ```sh
   docker compose up -d --force-recreate mongo
   docker compose logs mongo
   ```

> [!WARNING]
> **Development-only fallback:** MongoDB `docker.io/mongo:8.0.4` has also been
> reported to start on affected kernels, but this old version has known security
> vulnerabilities (see the [8.0.5 release notes](https://www.mongodb.com/docs/v8.0/release-notes/8.0/#8.0.5---feb-20--2025)).
> Do not use it in production or downgrade an existing Oasis database in place.
> If needed for a disposable local test, change only the `mongo` service's `image`
> to `docker.io/mongo:8.0.4` and use a separate, empty data volume.

The template already uses the floating `docker.io/mongo:8.0` tag. Pulling it with
`docker compose pull mongo` obtains the latest available 8.0 patch, but a newer
patch is not a confirmed fix for this issue. Check the upstream
[MongoDB issue](https://jira.mongodb.org/browse/SERVER-121912) and
[template issue #245](https://github.com/FAIRmat-NFDI/nomad-distro-template/issues/245)
for updates before removing a workaround or changing MongoDB major versions.

</details>

### Pulling the distribution image

- _I get an_ `Error response from daemon: Head "https://ghcr.io/v2/{{ image_name }}/manifests/main": unauthorized` _when trying to pull my docker image._

   Most likely you have not made the package public or provided a personal access token (PAT).
You can read how to make your package public in the GitHub docs [here](https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility)
or how to configure a PAT (if you want to keep the distribution private) in the GitHub
docs [here](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#authenticating-with-a-personal-access-token-classic).
