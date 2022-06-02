**Table Of Contents**
* [What is SonarCloud ?](#what-is-sonarcloud-)
* [Analysis Method](#analysis-method)
  * [CI Based Analysis](#ci-based-analysis)

# What is SonarCloud ?

* Please refer to the official documentation available at https://docs.sonarcloud.io/

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/sonarcloud-v2.PNG)

# Analysis Method

* Please refer to the official documentation available at https://docs.sonarcloud.io/getting-started/github/

## CI-based Analysis

### Prerequisite

1. Analyze projects - Select repositories (including Organization Import/Creation)
2. Navigate to Administration > Analysis Method & Deactivate SonarCloud Automatic Analysis

### CircleCI

* Please refer to [.circleci/config.yml](https://github.com/lyes-s/network-device-inventory/blob/master/.circleci/config.yml) for more information

#### Orb Declaration

```
orbs:
  sonarcloud: sonarsource/sonarcloud@1.1.0
```

#### Job Definition

```
jobs:
  sonar-cloud:
    parameters:
      image:
        type: string
        default: cimg/openjdk:11.0.13
      command:
        type: string
    docker:
      - image: <<parameters.image>>
    steps:
      - checkout
      - run:
          name: Analyze on SonarCloud
          command: <<parameters.command>>
```

#### Workflows Definition

* Please refer to the official documentation available at https://circleci.com/docs/2.0/contexts/ regarding the context usage

```
workflows:
  network-device-inventory-development-workflow:
    jobs:
      - sonar-cloud:
          name: sonar-cloud-inventory
          command: mvn verify sonar:sonar -Dsonar.projectKey=$PROJECT_KEY -Dsonar.host.url=$HOST_URL -Dsonar.organization=$ORGANIZATION
          context:
            - SonarCloud

  network-device-inventory-release-workflow:
    jobs:
      - sonar-cloud:
          name: sonar-cloud-inventory
          command: mvn verify sonar:sonar -Dsonar.projectKey=$PROJECT_KEY -Dsonar.host.url=$HOST_URL -Dsonar.organization=$ORGANIZATION
          context:
            - SonarCloud
          filters:
            tags:
              only: /^v.*/
            branches:
              ignore: /.*/
```

