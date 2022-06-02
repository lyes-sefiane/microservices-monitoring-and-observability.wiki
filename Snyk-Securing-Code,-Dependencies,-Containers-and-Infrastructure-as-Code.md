**Table Of Contents**
* [What is Snyk](#what-is-snyk)
* [Securing Code, Dependencies and Containers in CircleCI Pipelines](#securing-code-dependencies-and-containers-in-circleci-pipelines)
* [Securing Code, Dependencies in GitHub](#securing-code-dependencies-in-github)
* [Snyk in Action](#snyk-in-action)

# What is Snyk

* Please refer to the official documentation available at https://snyk.io/ 'So Now You Know'

# Securing Code, Dependencies and Containers in CircleCI Pipelines

## Snyk CI/CD Integration

* Please refer to the official documentation available at https://docs.snyk.io/integrations/ci-cd-integrations

### CircleCI integration

* Please refer to the official documentation available at https://docs.snyk.io/integrations/ci-cd-integrations/circleci-integration-overview

* Please refer to [.circleci/config.yml](https://github.com/lyes-s/network-device-inventory/blob/master/.circleci/config.yml) for more information

#### Orb Declaration

```
orbs:
  snyk: snyk/snyk@1.1.2
```

#### Job Definition

```
  snyk-scan:
    parameters:
      archive:
        type: string
      image:
        type: string
    executor: docker-publisher
    steps:
      - setup_remote_docker:
          docker_layer_caching: true
      - attach_workspace:
          at: .
      - run:
          command: docker load -i <<parameters.archive>>
      - snyk/scan:
          severity-threshold: high
          docker-image-name: <<parameters.image>>
          fail-on-issues: true
```

#### Workflows Definition

```
workflows:

  network-device-inventory-development-workflow:
    jobs:
      - snyk-scan:
          name: snyk-scan-inventory
          archive: service.tar
          image: $CI_REGISTRY_USER/$SERVICE:latest

  network-device-inventory-release-workflow:
    jobs:
      - snyk-scan:
          name: snyk-scan-inventory
          archive: service.tar
          image: $CI_REGISTRY_USER/$SERVICE:latest
          filters:
            tags:
              only: /^v.*/
            branches:
              ignore: /.*/
```

# Securing Code, Dependencies in GitHub

* Please refer to the official documentation for [GitHub Integration](https://docs.snyk.io/integrations/git-repository-scm-integrations/github-integration) 

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/GithubScan.PNG)

## Snyk in Action

* Failed workflow(s) will not be displayed in Snyk (due to build/test failure or vulnerabilities discovery). fail-on-issues: true 

In the screenshot below Snyk found 2 issues (02 active critical vulnerabilities for NGINX). The CI fail.  

```
Run Snyk

Testing ********/*************:latest...

✗ Critical severity vulnerability found in pcre2/libpcre2-8-0
  Description: Out-of-bounds Read
  Info: https://snyk.io/vuln/SNYK-DEBIAN11-PCRE2-2808697
  Introduced through: meta-common-packages@meta
  From: meta-common-packages@meta > pcre2/libpcre2-8-0@10.36-2

✗ Critical severity vulnerability found in pcre2/libpcre2-8-0
  Description: Out-of-bounds Read
  Info: https://snyk.io/vuln/SNYK-DEBIAN11-PCRE2-2808704
  Introduced through: meta-common-packages@meta
  From: meta-common-packages@meta > pcre2/libpcre2-8-0@10.36-2



Organization:      lyes-s
Package manager:   deb
Project name:      docker-image|********/*************
Docker image:      ********/*************:latest
Platform:          linux/amd64
Base image:        nginx:1.22.0
Licenses:          enabled

Tested 143 dependencies for known issues, found 2 issues.

According to our scan, you are currently using the most secure version of the selected base image



Exited with code exit status 1

CircleCI received exit code 1

```

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/CircleCiBuild.PNG)