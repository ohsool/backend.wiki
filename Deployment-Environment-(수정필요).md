![](https://ohsool-storage.s3.ap-northeast-2.amazonaws.com/github-wiki/%EB%B0%B0%ED%8F%AC%ED%99%98%EA%B2%BD.png)


 ## EC2 Instance (Amazon Linux AMI) Settings

### Codedeploy Agent

#### 기본 설치
Edit user data 에 삽입
인스턴스 생성 후 실행 시 작동되는 script.

```
#!/bin/bash
sudo yum -y update
sudo yum -y install ruby
sudo yum -y install wget
cd /home/ec2-user
wget https://aws-codedeploy-us-east-1.s3.amazonaws.com/latest/install
sudo chmod +x ./install
sudo ./install auto
```

#### Logo 확인

> \$ cd /opt/codedeploy-agent/deployment-root/deployxment-logs <br>
$ cat codedeploy-agent-deployments.log
<br>
</details>

## Mongo DB 

#### 기본설치 

> \$sudo su <br>
$ vi /etc/yum.repos.d/mongodb-org-4.0.repo 

```
[mongodb-org-4.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/amazon/2013.03/mongodb-org/4.0/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.0.asc
```

>\$ yum install -y mongodb-org <br>
$ service mongod start

<br>

#### 관리자 권한 설정

> \$ use admin <br>
\$ db.createUser({user: "<userName>", pwd: "<password>", roles:["root"]});
$ exit
\$ sudo service mongod start

<br>

#### 보안 설정
> \$ vi /etc/mongod.conf

```
# network interfaces
net:
  port: 27017
  bindIp: 0.0.0.0
  .
  .
  .
security:
  authorization: enabled 
```
> \$ sudo service service mongod restart

<br>

#### EC2 Security Group 설정
| IP version | Type | Port range |
|:----------:|:----------:|:----------:|
| IPv6 | Custom TCP | 27017 |
| IPv4 | Custom TCP | 27017 |



