## 시스템 아키텍쳐

![image](https://github.com/dnd-side-project/dnd-9th-1-backend/assets/67851124/e17fb897-5899-4782-b607-344a635dbbde)


Github에서 main branch에 merge 이벤트가 발생하면, **Github Actions에서 배포 과정을 수행**합니다. 
배포된 프로젝트가 **AWS S3에 업로드**되어 하나의 빌드 파일로 저장됩니다. 이 때, CodeDeploy는 Github Actions에게 배포 이벤트를 알려주고, CodeDeploy는 S3에게 빌드 파일을 요청합니다. 빌드 파일을 넘겨 받게 되면, AWS CodeDeployAgent를 이용해 **실제 배포를 진행**합니다. 

이 때 사용자에게 불편을 주지 않게 하기 위해 **NginX를 이용한 무중단 배포**를 도입합니다. 다양한 배포 전략 중 Blue/Green 배포를 채택하였습니다.

추가로 Spring Boot와 Redis를 docker-compose를 이용해서 실행시킵니다. 
추후 시간이 된다면 AWS RDS를 이용해 MySQL 서버를 구매 후 MySQL Replication을 이용한 Master/Slave 분기 구조를 채택하여 구현합니다. 


## 2023-07-31

- Ubuntu 22.04 LTS, amd64, t2.micro 인스턴스 생성
- Amazon S3 생성
- AWS Certificate Manager 에서 SSL 인증서 발급하여 가비아 도메인 등로 
- 서버에 Docker(v24.0.5), Docker-compose (v2.5.0) 설치
- CodeDeploy 애플리케이션 생성 후 `appspec.yml`을 프로젝트 루트에 작성
- 로컬 프로젝트에서 `Dockerfile` 작성 (`-Dspring.profiles.active=prod`로 프로파일 설정 추가하기)

## 2023-08-01
- 프로젝트(./github/workflows)에 `deploy.yml`, `build.yml` 작성

`build.yml`
```yml
name: Java CI with Gradle

on:
  pull_request:
    branches: [ "main", "dev"]
  push: 
    branches: ["dev"]

permissions:
  contents: read

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3
    - name: Set up JDK 11
      uses: actions/setup-java@v3
      with:
        java-version: '11'
        distribution: 'temurin'
    - name: Gradle Caching
      uses: actions/cache@v3
      with: 
        path: | 
          ~/.gradle/caches
          ~/.gradle/wrapper
        key: ${{  runner.os  }}-gradle-${{  hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
        restore-keys: | 
          ${{ runner.os }}-gradle-
    - name: Make application.yml
      run: | 
        cd ./src/main
        mkdir resources
        cd ./resources
        touch ./application.yml
        touch ./application-aws.yml
        touch ./application-app.yml
        echo "$APPLICATION_APP" > ./application-app.yml
        echo "$APPLICATION" > ./application.yml
        ehco "$APPLICATION_AWS" > ./application-aws.yml
      env: 
        APPLICATION_APP: ${{   secrets.APPLICATION_APP  }}
        APPLICATION: ${{  secrets.APPLCICATION  }}
        APPLICATION_AWS: ${{  secrets.APPLICATION_AWS }}
      shell:
        bash 
    - name: Gradle Authorization
      run: chmod +x gradlew
    - name: Gradle Build Run
      run: ./gradlew bootjar
```

`deploy.yml`
```yml
name: Backend - CD
on: 
  push: 
    branches: ["dev"]
permissions: 
  contents: read
jobs: 
  build:
    runs-on: ubuntu-latest
    steps: 
    - uses: actions/checkout@v3
    - name: Set up JDK 11
      uses: actions/setup-java@v3
      with: 
        java-version: '11'
        distribution: 'temurin'
    - name: Gradle Caching
      uses: actions/cache@v3
      with: 
        path: | 
          ~/.gradle/caches
          ~/.gradle/wrapper
        key: ${{  runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties')
        restore-keys: |
          ${{ runner.os }}-gradle-
    - name: Make application.yml 
      run: | 
        cd ./src/main
        mkdir resources
        cd ./resources
        touch ./application.yml
        touch ./application-aws.yml
        touch ./application-app.yml
        echo "$APPLICATION" > ./application.yml
        echo "$APPLICATION_APP" > ./application-app.yml
        echo "$APPLICATION_AWS" > ./application-aws.yml
      env: 
        APPLICATION: ${{  secrets.APPLICATION }}
        APPLICATION_AWS: ${{  secrets.APPLICATION_AWS }}
        APPLICATION_APP: ${{  secrets.APPLICATION_APP }}
      shell: 
        bash
    - name: Gradle Authorization
      run: chmod +x gradlew
    - name: Gradle Bulid Run
      run: ./gradlew bootjar
      
    - name: Create Zip files
      run: |
        mkdir deploy
        cp ./docker/docker-compose.yml ./deploy/
        cp ./appspec.yml ./deploy/
        cp ./docker/Dockerfile ./deploy/
        cp ./scripts/*.sh ./deploy/
        cp ./build/libs/*.jar ./deploy/
        zip -r -qq -j ./dnd-9th-1-backend.zip ./deploy
    - name: Connecting to AWS
      uses: aws-actions/configure-aws-credentials@v1
      with: 
        aws-access-key-id: ${{  secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{  secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ${{ secrets.AWS_REGION  }}
    - name: Upload File to S3
      run: | 
        aws s3 cp \
        --region ap-northeast-2 \
        ./dnd-9th-1-backend.zip s3://backend-rex-bucket
    - name: Request to CodeDeploy
      run: aws deploy create-deployment --aplication-name backend-deploy-group
        --deployment-config-name CodeDeployDefault.OneAtATime
        --deployment-group-name backend-deploy-group
        --s3-location bucket=backend-rex-bucket,bundleType=zip,key=dnd-9th-1-backend.zip
```
- Github Actions에서 사용할 secrets 설정 (APPLICATION, APPLICATIO_AWS, APPLICATION_APP)
- 프로젝트에 deploy.sh 파일 작성

```sh
#!/bin/bash

cd /home/ubuntu/app
DOCKER_APP_NAME=spring

EXIST_BLUE=$(sudo docker-compose -p ${DOCKER_APP_NAME}-blue -f docker-compose.blue.yml ps | grep Up)\

echo "배포 시작일자 :  $(date +%Y)-$(date +%m)-$(date +%d) $(date +%H):$(date +%M):$(date +%S) >> /home/ubuntu/deploy.log

# green이 실행 중이면 blue up
if [ -z "$EXIST_BLUE" ]; then
    echo "blue 배포 시작" : $(date +%Y)-$(date +%m)-$(date +%d) $(date +%H):$(date +%M):$(date +%S)" >> /home/ubuntu/deploy.log
        sudo docker-compose -p ${DOCKER_APP_NAME}-blue -f docker-compose.blue.yml up -d --build
    sleep 30
    echo "green 중단 시작" : $(date +%Y)-$(date +%m)-$(date +%d) $(date +%H):$(date +%M):$(date +%S)" >> /home/ubuntu/deploy.log
        sudo docker-compose -p ${DOCKER_APP_NAME}-green -f docker-compose.green.yml down
        sudo docker image prune -af
    echo "green 중단 완료" : $(date +%Y)-$(date +%m)-$(date +%d) $(date +%H):$(date +%M):$(date +%S)" >> /home/ubuntu/deploy.log
else
    echo "green 배포 시작: $(date +%Y)-$(date +%m)-$(date +%d) $(date +%H):$(date +%M):$(date +%S)"  >> /home/ubuntu/deploy.lo
        sudo docker-compose -p ${DOCKER_APP_NAME}-green -f docker-compose.green.yml up -d --build
    sleep 30
    echo "blue 중단 시작: $(date +%Y)-$(date +%m)-$(date +%d) $(date +%H):$(date +%M):$(date +%S)"  >> /home/ubuntu/deploy.log
        sudo docker-compose -p ${DOCKER_APP_NAME}-blue -f docker-compose.blue.yml down
        sudo docker image prune -af
    echo "blue 중단 완료 : $(date +%Y)-$(date +%m)-$(date +%d) $(date +%H):$(date +%M):$(date +%S)" >> /home/ubuntu/deploy.log
fi
    echo "배포 종료 : $(date +%Y)-$(date +%m)-$(date +%d) $(date +%H):$(date +%M):$(date +%S)"  >> /home/ubuntu/deploy.log
    echo "======================= 배포 완료 ======================= " >> /home/ubuntu/deploy.log
    echo >> /home/ubuntu/deploy.log
```
- EC2에 NginX 설치하고 nginx 설정 파일 생성 (`nginx.green.conf`, `nginx.blue.conf`) 
- github push를 이용한 github actions 테스트 진행