## 시스템 아키텍쳐

Github에서 main branch에 merge 이벤트가 발생하면, **Github Actions에서 배포 과정을 수행**합니다. 
배포된 프로젝트가 **AWS S3에 업로드**되어 하나의 빌드 파일로 저장됩니다. 이 때, CodeDeploy는 Github Actions에게 배포 이벤트를 알려주고, CodeDeploy는 S3에게 빌드 파일을 요청합니다. 빌드 파일을 넘겨 받게 되면, AWS CodeDeployAgent를 이용해 **실제 배포를 진행**합니다. 

이 때 사용자에게 불편을 주지 않게 하기 위해 **NginX를 이용한 무중단 배포**를 도입합니다. 다양한 배포 전략 중 Blue/Green 배포를 채택하였습니다.

추가로 Spring Boot와 Redis를 docker-compose를 이용해서 실행시킵니다. 
추후 시간이 된다면 AWS RDS를 이용해 MySQL 서버를 구매 후 MySQL Replication을 이용한 Master/Slave 분기 구조를 채택하여 구현합니다. 

1. EC2 생성
2023-07-31 : Ubuntu 22.04 LTS, amd64, t2.micro 인스턴스 생성

