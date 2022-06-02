**Table Of Contents**
* [What is CircleCi](#circleci)
* [CircleCi Configuration in GitHub](#continuous-integration-and-delivery)
* [Network Device Inventory Service Release Workflow](#network-device-inventory-service-release-workflow)
  * [Maven Build Inventory Job](#maven-build-inventory-job)
  * [Docker Build Inventory Job](#docker-build-inventory-job)
  * [SonarCloud Analyze Inventory Job](#sonarcloud-analyze-inventory-job)
  * [Snyk Scan Inventory Job](#snyk-scan-inventory-job)
  * [Docker Compose Test Job](#docker-compose-test-job)
  * [Docker Push to DockerHub Job](#docker-push-to-dockerhub-job)

# What is CircleCi

* Please refer to the official documentation available at https://circleci.com/ 

# Continuous Integration and Delivery

* Please refer to the official documentation available at https://circleci.com/docs/2.0/about-circleci/ for more information

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/release-workflow-v5.PNG)

# CircleCi Configuration in GitHub

* Please refer to the official documentation available at https://lab.github.com/githubtraining/continuous-integration-with-circleci

* Please refer to [.circleci/config.yml](https://github.com/lyes-s/network-device-inventory/blob/master/.circleci/config.yml) for more information

# Network Device Inventory Service Release Workflow

```
maven-build-inventory > docker-build-invntory > sonar-cloud-inventory > snyk-scan-inventory > docker-compose-up > docker-push
```
## Maven Build Inventory Job

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/maven-build.PNG)

## Docker Build Inventory Job

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/docker-build-inventory.PNG)

## SonarCloud Analyze Inventory Job

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/sonar-cloud-inventory.PNG)

## Snyk Scan Inventory Job

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/snyk-scan-inventory.PNG)

## Docker Compose Test Job

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/docker-compose-up.PNG)

## Docker Push to DockerHub Job

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/docker-push.PNG)
