# Gitlab

## Introduction

### Purpose

### References

* [Tutorial: Create and run your first GitLab CI/CD pipeline](https://docs.gitlab.com/ee/ci/quick_start/)

## Installing gitlab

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

* [Install GitLab Runner](https://docs.gitlab.com/runner/install/)

#### create the docker image

#### Register the runner on the gitlab server

* login to gitlab as an admin
* click 'Admin Area' in the bottom of the left pane.
* click 'Runners' under 'CI/CD'
* fill out the information, click 'create'
  * when you click create for some reason it tries to reach example.gitlab.com ????
  * in the browser bar change the 'gitlab.example.com' part to the address of your gitlab server

* on the client
  * ssh-keygen -t rsa -b 2048
  * gitlab-runner register --url http://172.17.0.2 --token glrt-QhEwbZeBJhMiifAK2ae-
  * [choose an executor](https://docs.gitlab.com/runner/executors/)
    * try ssh
      * address: 172.17.0.3
      * port: 22
      * ssh user: gitlab-runner
      * password: SuperSecret
        * why on earth doesn't it use ssh-id?
      * Path to ssh id: /home/gitlab-runner/.ssh/id_rsa.pub
        * is this on the runner or the server?
  * ssh-keyscan -H 172.17.0.2 >/home/gitlab-runner/.ssh/known_hosts
  * gitlab-runner run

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

* sudo gitlab-runner register --url http://gitlab.example.com/ --registration-token J5orBtNsggdjYohmcvx3
[](https://docs.gitlab.com/17.0/ee/architecture/blueprints/runner_tokens/index.html#using-the-authentication-token-in-place-of-the-registration-token)


## Introduciton to gitlab

* [GitLab CI CD Tutorial for Beginners [Crash Course]](https://www.youtube.com/watch?v=qP8kir2GUgo)
  * [gitlab-cicd-crash-course](https://gitlab.com/nanuchi/gitlab-cicd-crash-course.git)

* .gitlab-cy.yml

## logging

* https://about.gitlab.com/blog/2018/04/13/monitoring-your-gitlab-environment-with-the-elk-stack/
* https://about.gitlab.com/solutions/value-stream-management/
* https://docs.gitlab.com/ee/administration/monitoring/prometheus/
* https://docs.gitlab.com/ee/ci/yaml/script.html
* https://docs.gitlab.com/ee/administration/job_logs.html

