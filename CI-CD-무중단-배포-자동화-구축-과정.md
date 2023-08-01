## 시스템 아키텍쳐

![image](https://github.com/dnd-side-project/dnd-9th-1-backend/assets/67851124/e17fb897-5899-4782-b607-344a635dbbde)


Github에서 main branch에 merge 이벤트가 발생하면, **Github Actions에서 배포 과정을 수행**합니다. 
배포된 프로젝트가 **AWS S3에 업로드**되어 하나의 빌드 파일로 저장됩니다. 이 때, CodeDeploy는 Github Actions에게 배포 이벤트를 알려주고, CodeDeploy는 S3에게 빌드 파일을 요청합니다. 빌드 파일을 넘겨 받게 되면, AWS CodeDeployAgent를 이용해 **실제 배포를 진행**합니다. 

이 때 사용자에게 불편을 주지 않게 하기 위해 **NginX를 이용한 무중단 배포**를 도입합니다. 다양한 배포 전략 중 **Blue/Green** 배포 전략을 채택하였습니다. 
> Blue/Green 무중단 배포란, 새로운 버전을 새로운 인스턴스에 배포하고, 배포 일정이 되면 이전 버전의 트래픽을 새로운 버전으로 일제히 전환하는 무중단 배포 전략입니다. 이전 버전을 Blue, 새로운 버전을 Green이라고 칭합니다.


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
- 프로젝트(`./github/workflows`)에 [`build.yml`](https://github.com/dnd-side-project/dnd-9th-1-backend/blob/main/.github/workflows/build.yml), [`deploy.yml`](https://github.com/dnd-side-project/dnd-9th-1-backend/blob/main/.github/workflows/deploy.yml) 작성

- Github Actions에서 사용할 secrets 설정 (`APPLICATION_AWS`)
- 프로젝트에 [`deploy.sh`](https://github.com/dnd-side-project/dnd-9th-1-backend/blob/main/deploy.sh) 파일 작성
> 8081 포트를 Blue, 8082 포트를 Green으로 지정하였습니다. 

- CodeDeploy 애플리케이션, 배포 그룹 생성 및 `deploy.yml`에 코드 추가. EC2에 CodeDeploy-Agent를 설치하여 AWS CodeDeploy와 EC2의 통신을 수행
- EC2에 NginX 설치하고 nginx 설정 파일 생성 (`nginx.green.conf`, `nginx.blue.conf`) 

- github push를 이용한 github actions 테스트 진행