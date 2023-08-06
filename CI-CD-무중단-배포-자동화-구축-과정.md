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

![image](https://github.com/dnd-side-project/dnd-9th-1-backend/assets/67851124/d67e82b0-d75e-45a0-8f76-cf8591235fa4)


## 2023-08-02
### 👻 Trouble Shooting 
Github Actions에서 Gradle 빌드 시 플러그인을 찾을 수 없다는 에러가 뜨는 오류가 있었다.
```
Could not resolve org.springframework.boot:spring-boot-gradle-plugin:3.0.9.
```
문제는 Spring Boot 3.x 이상의 버전과 Java 11 버전을 사용하는 것이었다.  https://jojoldu.tistory.com/698 이 블로그를 참고해서 17버전을 사용해야함을 알게 되었고,  `build.yml`을 수정해서 17 버전으로 JDK를 다운로드 받도록 하여 문제를 해결하였다. 

추가로, Region을 Seoul로 설정하지 않아 CodeDeploy Application이 Github Actions의 배포 과정에서 인식되지 않는 문제가 있었다. Seoul Region으로 변경 후 애플리케이션을 생성하여 해결.

## 2023-08-03
### 👻 Trouble Shooting 
CodeDeploy가 배포 요청을 받은 후 아래와 같은 에러로 배포를 수행하지 않았다. 
> The IAM role arn:aws:iam::826315159920:role/dnd-9th-1-iam-for-codedeploy does not give you permission to perform operations in the following AWS service: AmazonEC2. Contact your AWS administrator if you need help. If you are an AWS administrator, you can grant permissions to your users or groups by creating IAM policies.

현재 CodeDeploy의 IAM 역할이 EC2에 접근하여 build 파일을 업로드할 수 없는 상황이다. 이를 수정하기 위해 기존 CodeDeploy에 연결한 역할에 따로 정책을 설정하지 않고 CodeDeploy 사용사례로 설정한 기본값을 사용하는 것으로 변경하여 해결하였다. 

> The overall deployment failed because too many individual instances failed deployment, too few healthy instances are available for deployment, or some instances in your deployment group are experiencing problems.
추가로, 두 번째 배포에서는 이런 에러가 떴는데 로그를 확인해보니 appspec.yml에 os를 잘못 기입한 것이 문제였다. os를 ubuntu가 아닌 linux로 수정하여 해결하였다. 

![image](https://github.com/dnd-side-project/dnd-9th-1-backend/assets/67851124/4f2d6d45-88af-4ac0-a380-ce92b6617a93)

![image](https://github.com/dnd-side-project/dnd-9th-1-backend/assets/67851124/d35feb8a-b77f-4ce8-a954-0fd63bf46476)

배포 완료! EC2에서 `deploy.log`를 확인하니 아래와 같이, deploy.sh에 입력한 로그가 잘 찍히며 blue/green 인프라가 잘 작동한 걸 확인할 수 있다. 

![image](https://github.com/dnd-side-project/dnd-9th-1-backend/assets/67851124/d8d41955-f772-4e16-a988-46f676124e03)

- 가비아에서 도메인 `dnd9th.site` 구매
- ACM(Aws Certificate Manager)에서 도메인 인증서 발급
- ALB(Application Load Balancing)에서 인증서 등록

## 2023-08-04 

ALB에서 인증서를 등록하는 대신, ACM에서 발급한 인증서를 NginX 웹 서버 설정에서 등록한다. 
> ALB를 사용하지 않는 이유는 단일 EC2 서버를 이용해서 블루 그린 무중단 배포를 구현하기 위함이다. ALB는 여러 대의 인스턴스들 사이에서 트래픽을 분산하는 역할을 하기 때문에 블루 그린 배포를 하기 위해 두 대 이상의 서버를 구매해야 하는 단점이 있었다. 따라서 단일 EC2 서버에서 블루 그린 배포를 수행하기 위해 Docker 환경에서 두 개의 WAS 서버를 두고, NginX를 통해 트래픽을 전환한다. 

- SSL 인증서 생성 후 nginx 설정에 적용
- blue/green 무중단 배포를 위한 nginx 설정 수정
- deploy.sh에 health check과 nginx reload 부분 추가

## 2023-08-05
- deploy.sh를 run_new_was.sh와 health_check.sh, switch.sh 로 나눠서 작성

## 2023-08-06
- docker-compose를 제외하고 port number를 이용해 블루/그린 배포를 구현하는 것으로 수정
- 배포 스크립트가 모두 정상적으로 실행되었고, port switching도 확인하였으나 `nohup`으로 애플리케이션을 실행하였음에도 서버에 접속할 수 없는 문제가 있었다. 
> 해결 : 서버에 접속할 수 없던 것은 인스턴스를 한 번 재시작하면서 IP가 변경되었기 때문이었다. 따라서 고정 IP를 발급받고 DNS 설정을 수정하여 이 문제를 해결하였다. 

![image](https://github.com/dnd-side-project/dnd-9th-1-backend/assets/67851124/ea3f4ad4-0f6a-4941-a05c-373f0bb7f060)

80 포트로 접속하면 현재 구동 중인 포트의 번호가 자동으로 지정되어 화면에 나타나게 된다. 
- https 접속을 위해 `cerbot-auto`를 사용하여 인증서를 발급하고 nginx에 적용하였다. 

![image](https://github.com/dnd-side-project/dnd-9th-1-backend/assets/67851124/8038abf0-8216-46cf-9444-cfb811912fd9)

CI/CD 구축 완료 ! 💪💪💪