# Gitlab

## Introduction

### Purpose

### References

- [Tutorial: Create and run your first GitLab CI/CD pipeline](https://docs.gitlab.com/ee/ci/quick_start/)

## Installing gitlab

### Installing gitlab in docker-compose.yaml

See: .../gitlab_server/deployment/DockerCompose/README.md

- https://medium.com/@BuildWithLal/gitlab-setup-using-docker-compose-a-beginners-guide-3dbf1ef0cbb2
- https://dev.to/teetoflame/setting-up-a-gitlab-server-community-edition-and-a-gitlab-runner-using-docker-compose-ob6

- Go to [Install GitLab](https://about.gitlab.com/install/)
  - Scroll to the 'Cloud native' header
  - Click the link for the Docker 'Installation details'
- [Install GitLab in a Docker container](https://docs.gitlab.com/install/docker/)
  - Find the CE image at: https://hub.docker.com/r/gitlab/gitlab-ce
    - Select the latest release tag.
    - Currently: docker pull gitlab/gitlab-ce:19.1.0-ce.0
- Create directories
  - mkdir -p deployment/DockerCompose
  - cd deployment/DockerCompose
  - touch docker-compose.yaml
  - touch start_docker_env.sh
  - chmod +x start_docker_env.sh
- Follow [Install GitLab in a Docker container](https://docs.gitlab.com/install/docker/installation/)
  - Fill out docker-compose.yaml according to [Install GitLab by using Docker Compose](https://docs.gitlab.com/install/docker/installation/#install-gitlab-by-using-docker-compose)
- Start the servers: docker compose up
- Wait 10-15 until things settle
- Get the root password
  - docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password


- docker volume inspect dockercompose_gitlab_config | grep Mountpoint
- docker volume inspect dockercompose_gitlab_data | grep Mountpoint
- docker volume inspect dockercompose_gitlab_logs | grep Mountpoint

Named volumes survive docker system prune by default — they are only removed if you explicitly run docker volume prune or docker system prune --volumes.

#### Configuration gitlab server

- https://docs.gitlab.com/install/docker/configuration/
- https://docs.gitlab.com/install/docker/configuration/#pre-configure-docker-container

- https://docs.gitlab.com/omnibus/settings/configuration/


- GITLAB_OMNIBUS_CONFIG

#### Connect to the instance

- get local machines IP address
  - ip a
- add local resolution to the address
  - sudo vi /etc/hosts
    - 192.168.1.128 gitlab.example.com
- Connect browser to server: http://gitlab.example.com
  - Accept the warnings
- login as root
- skip group and project creation

#### Post installation

- https://docs.gitlab.com/install/next_steps/

#### Manually create user

- As admin
  - Overview -> Users
  - Click the 'New User' button in the top right of the Main pane
  - fill out the information
  - save
  - edit user again
  - fill out the password
  - click the button 'Save changes'
- logout
- login as user
  - you will be prompted for the current password and the new password
  - you are then logged out and have to logg in with the new password
- First project
  - Group: firstgroup
  - Project name: first-project
  - template: Blank project

### Configure runners

- [GitLab Runner](https://docs.gitlab.com/runner/)
- [Find Configure the GitLab Runner](https://dev.to/teetoflame/setting-up-a-gitlab-server-community-edition-and-a-gitlab-runner-using-docker-compose-ob6)
  - TODO create a vm on the lan VM host?

- Create a new instance runner and get the token
  - login to the the gitlab server
  - go to Groups
  - click the vertiacl dot thing
  - click edit
  - Build -> Runners
  - Click: Create group runner
    - enable: Run untagged jobs
    - click: Create runner

docker exec -it gitlab-runner gitlab-runner register \
  --url https://gitlab.example.com \
  --token <YOUR_TOKEN> \
  --executor docker \
  --docker-image alpine:latest \
  --description "docker-runner" \
  --non-interactive


docker exec -it gitlab-runner gitlab-runner register \
  --url http://gitlab.example.com \
  --token glrt-REDACTED \
  --executor docker \
  --docker-image alpine:latest \
  --description "docker-runner" \
  --non-interactive

### Configure Container registry

- https://docs.gitlab.com/install/next_steps/#container-registry

### Backup and restore

- [Backup and upgrade](https://docs.gitlab.com/install/next_steps/#backup-and-upgrade)
- [Back up and restore overview](https://docs.gitlab.com/administration/backup_restore/)
- https://docs.gitlab.com/administration/backup_restore/backup_gitlab/
- [Create global server hooks for all repositories](https://docs.gitlab.com/administration/backup_restore/backup_gitlab/#storing-configuration-files)


### Deploy the GitLab Helm chart

- [Deploy the GitLab Helm chart](https://docs.gitlab.com/charts/installation/deployment/)
- [GitLab Helm chart deployment options](https://docs.gitlab.com/charts/installation/command-line-options/)
- [Setup gitlab on minikube using helm3](https://gist.github.com/nirbhabbarat/8fe32ccaaacc782272c9f49a753e97b4)
- [GitLab on minikube](https://cnwachukwu.gitlab.io/iblogatgitlab/simple-way-to-install-gitlab-locally/)
- name resolve helpers
  - [PSA : Earlier I mentioned nip.io for DNS. Do not use it, the owner of the company passed away](https://www.reddit.com/r/selfhosted/comments/1j3q9kp/psa_earlier_i_mentioned_nipio_for_dns_do_not_use/)
  - [nip.io & sslip.io](https://sslip.io/)
  - [traefik.me runs a custom DNS server on the public Internet.](https://traefik.me/)
    - When your computer looks up a traefik.me domain, the traefik.me DNS server extracts the IP address from the domain and sends it back in the response.
- [Let's Encrypt - Encryption for Everybody](https://letsencrypt.org/)

#### Minimal helm installation

- `helm upgrade --install gitlab gitlab/gitlab -f https://gitlab.com/charts/gitlab/raw/master/examples/values-minikube-minimum.yaml   --timeout 600s   --set global.hosts.domain=$(minikube ip).traefik.me   --set global.hosts.externalIP=$(minikube ip)`
- `kubectl get secret gitlab-wildcard-tls-ca -ojsonpath='{.data.cfssl_ca}' | base64 --decode > gitlab.192.168.49.2.traefik.me.ca.pem`
- wait 8-10 min for everything to get installed
  - kubectl get pods
- `curl https://gitlab.192.168.49.2.traefik.me/`
  - successfull response: `curl: (60) SSL certificate problem: unable to get local issuer certificate`
- kubectl get secret gitlab-gitlab-initial-root-password -ojsonpath='{.data.password}' | base64 --decode ; echo
  - Generates the root password
    - 0xQClXt0dQebybcpMMLtVYcN9Ajn9PhGhdUneRcLeteNF31CqeVyMnoU0rXiW51y

#### Add gitlab runner

- [GitLab Runners inMiniKube](https://medium.com/devops-configuration-experiences/gitlab-runners-inminikube-72e3d8a21b61)
- [Registering runners](https://docs.gitlab.com/runner/register/)
- [Install GitLab Runner](https://docs.gitlab.com/runner/install/)
- TODO Read: [Get started with GitLab Runner](https://docs.gitlab.com/user/get_started/get_started_runner/)

- Create the runner token on the gitlab server
  - login as root
  - click the 'Admin' button at the bottom of the right pane
  - click 'CI/CD' in the right pane
  - Click 'Runners'
  - Click 'Create instance runner' in the top right
    - tags: k8s
    - Enable Run untagges jobs
    - Runner description: My first runner
    - Maximum job timeout: ?
  - Click 'Create runner' button

--token glrt-KhhyY1iYqBp2GvR13w7qbW86MQp0OjEKdToxCw.01.121dpwqf0

```bash
helm repo add gitlab https://charts.gitlab.io
helm repo update
```

- create a secret with the gitlab root cert
  - kubectl create secret generic gitlab-ca --from-file=gitlab.192.168.49.2.traefik.me.crt=${HOME}/gitlab.192.168.49.2.traefik.me.ca.pem --namespace=gitlabrunner
    - [Create a Kubernetes secret](https://docs.gitlab.com/runner/install/kubernetes_helm_chart_configuration/#create-a-kubernetes-secret)
  - kubectl create secret generic gitlab-ca --from-file=ca.crt=${HOME}/gitlab.192.168.49.2.traefik.me.ca.pem --namespace=gitlabrunner

values.yaml - [offical values.yaml file](https://gitlab.com/gitlab-org/charts/gitlab-runner/blob/main/values.yaml)

```yaml
gitlabUrl: https://gitlab.192.168.49.2.traefik.me
certsSecretName: gitlab-ca
runnerRegistrationToken: "glrt-KhhyY1iYqBp2GvR13w7qbW86MQp0OjEKdToxCw.01.121dpwqf0"
rbac:
  create: true
runners:
  privileged: true
```

- TODO see if I can run this without privileged: true

- `helm install --namespace gitlabrunner --create-namespace -f values.yaml gitlab-runner gitlab/gitlab-runner`

```text
$ helm install --namespace gitlabrunner --create-namespace -f  ~/tmp/gitlab_runner_values.yaml gitlab-runner gitlab/gitlab-runner
NAME: gitlab-runner
LAST DEPLOYED: Thu Aug  7 15:28:28 2025
NAMESPACE: gitlabrunner
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
Your GitLab Runner should now be registered against the GitLab instance reachable at: "https://gitlab.192.168.49.2.traefik.me"

Runner namespace "gitlabrunner" was found in runners.config template.

#############################################################################################
## WARNING: You enabled `rbac` without specifying if a service account should be created.  ##
## Please set `serviceAccount.create` to either `true` or `false`.                         ##
## For backwards compatibility a service account will be created.                          ##
#############################################################################################
```

- helm --namespace gitlabrunner get all gitlab-runner

#### Troubleshooting gitlab-runner

- kubectl get secret gitlab-ca -n gitlabrunner -o jsonpath="{.data.ca\.crt}" | base64 -d | openssl x509 -text -noout

[](https://docs.gitlab.com/runner/install/kubernetes_helm_chart_configuration/#access-gitlab-with-a-custom-certificate)

#### Remove

helm uninstall gitlab-runner --namespace gitlabrunner
kg delete secret gitlab-ca

docker run --rm -it -v ~/.kube/config:/root/.kube/config quay.io/derailed/k9s

#### Maximum installation

- minikube start
- minikube addons enable ingress
- kubectl config current-context
- kubectl get nodes
- create a Let’s Encrypt account?

```bash
helm repo add gitlab https://charts.gitlab.io/
helm repo update
helm upgrade --install gitlab gitlab/gitlab \
  --timeout 600s \
  --set global.hosts.domain=$(minikube ip).traefik.me \
  --set global.hosts.externalIP=$(minikube ip) \
  --set certmanager-issuer.email=me@example.com
```

- global.hosts.domain - Domain name that will be used for all publicly exposed services.
  - TODO what does that mean?
- global.hosts.externalIP - global.hosts.externalIP
  - TODO what does that mean?
- certmanager-issuer.email - Email for Let’s Encrypt account

### Installing a docker gitlab

[gitlab docker](https://docs.gitlab.com/omnibus/docker/)

1. sudo mkdir -p /srv/gitlab
2. sudo chown ${USERNAME}:${USERNAME} /srv/gitlab
3. export GITLAB_HOME=/srv/gitlab
4. sudo docker run --detach \
   --hostname gitlab.example.com \
   --publish 443:443 --publish 80:80 --publish 22:22 \
   --name gitlab \
   --restart always \
   --volume $GITLAB_HOME/config:/etc/gitlab \
   --volume $GITLAB_HOME/logs:/var/log/gitlab \
   --volume $GITLAB_HOME/data:/var/opt/gitlab \
   gitlab/gitlab-ce:latest

root password at: /etc/gitlab/initial_root_password

### Install GitLab Runner

- [Runners](https://docs.gitlab.com/runner/)
  - Install an application on the instance that will will allow it to communicate with the gitlab server, after registration.
- [Install GitLab Runner](https://docs.gitlab.com/runner/install/)
- [Install runner on OSX](https://docs.gitlab.com/runner/install/osx.html)
- [Control jobs that a runner can run](https://docs.gitlab.com/ee/ci/runners/configure_runners.html#control-jobs-that-a-runner-can-run)



#### create the docker image

#### Register the runner on the gitlab server

- login to gitlab as an admin
- click 'Admin Area' in the bottom of the left pane.
- click 'Runners' under 'CI/CD'
- fill out the information, click 'create'
  - when you click create for some reason it tries to reach example.gitlab.com ????
  - in the browser bar change the 'gitlab.example.com' part to the address of your gitlab server

- on the client
  - ssh-keygen -t rsa -b 2048
  - `gitlab-runner register --url http://172.17.0.2 --token glrt-QhEwbZeBJhMiifAK2ae-`
  - [choose an executor](https://docs.gitlab.com/runner/executors/)
    - try ssh
      - address: 172.17.0.3
      - port: 22
      - ssh user: gitlab-runner
      - password: SuperSecret
        - why on earth doesn't it use ssh-id?
      - Path to ssh id: /home/gitlab-runner/.ssh/id_rsa.pub
        - is this on the runner or the server?
  - ssh-keyscan -H 172.17.0.2 >/home/gitlab-runner/.ssh/known_hosts
  - gitlab-runner run

/home/gitlab-runner/.gitlab-runner/config.toml

```toml
concurrent = 1
check_interval = 0
shutdown_timeout = 0

[session_server]
  session_timeout = 1800

[[runners]]
  name = "first-runner"
  url = "http://172.17.0.2"
  id = 2
  token = "glrt-QhEwbZeBJhMiifAK2ae-"
  token_obtained_at = 2024-08-04T11:37:50Z
  token_expires_at = 0001-01-01T00:00:00Z
  executor = "ssh"
  [runners.custom_build_dir]
  [runners.cache]
    MaxUploadedArchiveSize = 0
    [runners.cache.s3]
    [runners.cache.gcs]
    [runners.cache.azure]
  [runners.ssh]
    user = "gitlab-runner"
    password = "SuperSecret"
    host = "172.17.0.3"
    port = "22"
    identity_file = "/home/gitlab-runner/.ssh/id_rsa"
```

#### registration token, deprecated in 15.6

- `sudo gitlab-runner register --url http://gitlab.example.com/ --registration-token J5orBtNsggdjYohmcvx3`

[](https://docs.gitlab.com/17.0/ee/architecture/blueprints/runner_tokens/index.html#using-the-authentication-token-in-place-of-the-registration-token)

## Introduciton to gitlab

- [GitLab CI CD Tutorial for Beginners [Crash Course]](https://www.youtube.com/watch?v=qP8kir2GUgo)
  - [gitlab-cicd-crash-course](https://gitlab.com/nanuchi/gitlab-cicd-crash-course.git)

- .gitlab-cy.yml

### gitlab compliance

- [ompliance pipelines in favor of security policies](https://about.gitlab.com/blog/why-gitlab-is-deprecating-compliance-pipelines-in-favor-of-security-policies/)
- [Compliance frameworks](https://docs.gitlab.com/user/compliance/compliance_frameworks/)
  - 'compliance center' is under the 'secure' entry for the Group.

- How do we enroll a project in the compliance framework? Do we mannually add it to the framwork via the compliance center?

## Pipeline

- needs

#### needs

- [Make jobs start earlier with needs](https://docs.gitlab.com/ci/yaml/needs/)
- [Pipeline architecture](https://docs.gitlab.com/ci/pipelines/pipeline_architectures/#basic-pipelines)

## logging

- [](https://about.gitlab.com/blog/2018/04/13/monitoring-your-gitlab-environment-with-the-elk-stack/)
- [](https://about.gitlab.com/solutions/value-stream-management/)
- [](https://docs.gitlab.com/ee/administration/monitoring/prometheus/)
- [](https://docs.gitlab.com/ee/ci/yaml/script.html)
- [](https://docs.gitlab.com/ee/administration/job_logs.html)

## Other solutions

### Using Package registry

- find it under the repo in the left pane: Deploye -> Package registry

```bash
#!/usr/bin/bash

# ./base_image/upload_package.sh eza 0.23.4 eza ~/tmp/eza

# Expected return value: {"message":"201 Created"}%

TOKEN_FILE="${HOME}/.tokens/gitlab_macau_setup_api"

PROJECT_ID="TODO_COMPANY_ID"
REPO_NAME="TODO_REPO_NAME"

PACKAGE_NAME=$1
PACKAGE_VERSION="$2"
PACKAGE_FILENAME="$3"
UPLOAD_FILENAME="$4"

if [[ -z "$4" ]]; then
  echo "!!! parameters missing, please use:"
  echo "    $0 PACKAGE_NAME PACKAGE_VERSION PACKAGE_FILENAME UPLOAD_FILENAME"
  exit 1
fi

if [[ -z "${GITLAB_TOKEN}" ]]; then
  echo "III GITLAB_TOKEN read from ENV"
  if [[ -f "${TOKEN_FILE}" ]];then
    GITLAB_TOKEN=$(head -1 "${TOKEN_FILE}")
    echo "III GITLAB_TOKEN read from ${TOKEN_FILE}"
  else
    echo "!!! GITLAB_TOKEN env var not set and file does not exist: ${TOKEN_FILE}"
    exit 1
  fi
fi


curl --header "PRIVATE-TOKEN: $GITLAB_TOKEN" --upload-file "${UPLOAD_FILENAME}" "https://gitlab.com/api/v4/projects/${PROJECT_ID}%2F${REPO_NAME}/packages/generic/${PACKAGE_NAME}/${PACKAGE_VERSION}/${PACKAGE_FILENAME}"
```

#### Create a token for the package registry

- Token name: some_token_name
- Token description: Used for package registry access.
- Expiration date: ?
- Select a role: Developer
- scope: read_repository
- save in: ~/tokens/gitlab_MY_CONTAINER_repository

#### Pull image

- docker login registry.gitlab.com
  - username
  - password:
    - content of ~/tokens/gitlab_MY_CONTAINER_repository

## Runners / Executors

- [Executor](https://docs.gitlab.com/runner/executors/index.html)

### Runner architecture

- Gitlab support multiple executors
  - Shell
    - Most basic and simple
    - Easy to debug
    - Limitations see under Shell executor
  - Docker
    - Commands are executed inside a container
    - Jobs run on user provided docker images.
    - Each job runs in a separate and isolated container.
  - Docker Autoscaler Executor
    - Creates instances on demands.
    - Uses fleeting plugins to autoscale, which is an abstraction for cloud providers' instance groups
      - AWS
      - Azure
      - GPC
  - kubernetes - will start containers
  - SSH
  - VMs
    - slow
  - ...

When registering the runner, you chooose your type of executor.

- You can register multiple runners on the same host.


#### Execution flow

1. The Runner requests new jobs from the GitLab instance.
2. The Runner gathers and sends the job payload to the Executor
3. The Executor clones the sources or downloads the artifacts fromt he GitLab instance and executes the job.
4. The Executor returns the job output and status to the Runner.
4. The Runner updates the job output and status to t e GitLab instance.


#### Shell executor

- The runner will fetch a job from the gitlab server
- The runner will execute the job in the shell of the local runner.
  - Simplest executor
  - Called a shell executor.
  - All required programs for the execution of the jobs need to be installed manually.
  - There is no cleaning of the build environment, so there are leftovers of every job execution.
    - You need to clean up yourself.

### Project runners

- [](https://docs.gitlab.com/ee/ci/runners/runners_scope.html#project-runners)

## Webhooks

- [Webhooks](https://docs.gitlab.com/user/project/integrations/webhooks/)

### Webhook configurations

- `https://your-webhook-url.com/hook?slack-channel-name-list=tpm,beta`


### Merge request events

- [Merge request events](https://docs.gitlab.com/user/project/integrations/webhook_events/#merge-request-events)
- [Complete payload example](https://docs.gitlab.com/user/project/integrations/webhook_events/#complete-payload-example)
- [private e-mail are redacted in webhooks](https://docs.gitlab.com/development/webhooks/#what-should-not-be-in-a-webhook-payload)

- [Custom headers](https://docs.gitlab.com/user/project/integrations/webhooks/#custom-headers)
- [Custom webhook template](https://docs.gitlab.com/user/project/integrations/webhooks/#custom-webhook-template)

### n8n workflow

- create the lb
- deploy the vm
- Create the workflow
  - Add a webhook
  - POST
  - header authentication
    - Name: X-Gitlab-Token
    - Value: TOKEN_KEY_ENTERED_IN_GITLAB


- Optional [Create a slack app to allow access to channels](n8n.md### configure Access to slack).


```text
changes
updated_at
previous:2026-03-11 13:32:04 UTC
current:2026-03-13 22:32:50 UTC
updated_by_id
previous:null
current:22698729
reviewers
previous:[empty array]
current
0
id:21826781
name:GitLab Duo
username:GitLabDuo
avatar_url:https://gitlab.com/uploads/-/system/user/avatar/21826781/duo-bot.png
email:[REDACTED]
state:unreviewed
re_requested:false
```


print all current labels: {{ $json.body.object_attributes.labels.map(l => l.title).join(', ') }}

#### n8n - Select channel based on project.name

- Resource: Message
- Operation: Send
- Send Message To: Channel
- Channel
  - expression
  - `{{ $json.body.project.name === 'infrastructure' ? '#mr-infrastructure-team' : '#infrastructure-n8n-testing' }}`


```json
{{ $json.body.project.name === 'my-project' ? 'infrastructure-alerts' : 'general' }}
```

{{ $json.body.project.name === 'infrastructure' ? '#mr-infrastructure-team' : '#infrastructure-n8n-testing' }}


```json
{{ ({
  'project-a': 'channel-a',
  'project-b': 'channel-b',
  'project-c': 'channel-c'
})[$json.body.project.name] ?? 'general' }}
```
## .gitlab-ci.yml

- job entries
  - [image](https://docs.gitlab.com/ee/ci/yaml/#image) - specify the image, only has effect on docker runners.
  - [only](https://docs.gitlab.com/ci/yaml/#only--except) - Unless any exceptions are made, then the pipeline is run in any branch that is created.
  - [needs](https://docs.gitlab.com/ci/yaml/#needs) - defines a list of job dependencies.
  - [scripts](https://docs.gitlab.com/ci/yaml/#script) - execute script commands.

- global entries
  - [image](https://docs.gitlab.com/ee/ci/yaml/#image) - specify the image, only has effect on docker runners. Affects all jobs, except for jobs with their own image specification.
  - [stages](https://docs.gitlab.com/ci/yaml/#stages) - defines the block in which jobs are separated
    - If not expressed there is a default stages list.
    - If the is a compliance framework in place, then the stages in the framwork is the only valid stages and can not be overwritten.
  - [variables - predefined](https://docs.gitlab.com/ci/variables/predefined_variables/)
  - [workflow](https://docs.gitlab.com/ci/yaml/workflow/) - define in what situation the whole pipeline is active.



In the gitlab web console choose : Build -> Pipeline editor, then the validate tab