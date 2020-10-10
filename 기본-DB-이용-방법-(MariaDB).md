# mariadb


### 설치

```python
# MariaDB 10.5 CentOS repository list - created 2020-09-29 08:50 UTC
# http://downloads.mariadb.org/mariadb/repositories/

# CentOS
vi /etc/yum.repos.d/
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.5/centos7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
sudo yum install MariaDB-server MariaDB-client


# ubuntu
sudo apt-key adv --fetch-keys 'https://mariadb.org/mariadb_release_signing_key.asc'
sudo add-apt-repository 'deb [arch=amd64,arm64,ppc64el] https://ftp.harukasan.org/mariadb/repo/10.5/ubuntu bionic main'
apt update -y
apt dist-upgrade -y
apt install mariadb-server -y
apt install python3-pymysql -y
```

### 실행

```python
systemctl start mariadb
systemctl enable mariadb

mysql
mysql -u root -p

mysql_secure_installation

# 접속 허용 방법
vi /etc/my.cnf
>
[mysqld]
skip-networing = 1 # 내부 로컬 접속
bind-address = 172.16.91.100 # 특정 호스트에서 접근 허용
```

### MariaDB 외부 접속 허용
```
vi /etc/mysql/mariadb.conf.d/50-server.cnf
# bind-address를 주석 처리
service mysql restart
```

### 생성

```python
#db 생성
CREATE DATABASE <name>;
SHOW DATABASES;

#테이블 생성
CREATE TABLE <t name> (
	# filed-name1 data-type option,
  num int AUTO_INCREMENT,
  name varchar(50) not null,
  email varchar(50),
  primary key(num)
);
SHOW TABLES;

#필드 확인
DESCRIBE <t name>;

# 데이터베이스 선택
USE <name>;

#(세로)필드
#(가로)레코드
```

### 테이블 필드

```bash

# 테이블에 필드 추가(세로운 속성 넣기)
# ALTER TABLE <t name> ADD <filed name> type [option];
ALTER TABLE user ADD phone varchar(20);

# 테이블에 필드 제거
# ALTER TABLE table-name DROP COLUMN filed-name;
ALTER TABLE user DROP COLUMN phone;

# 테이블 필드 이름 수정
# ALTER TABLE table-name CHANGE old-field-name new-field-name type [option];
ALTER TABLE user CHANGE num id int AUTO_INCREMENT;

# 테이블 삭제
DROP { DATABASE | TABLE } name
```

### 사용자 추가

```bash
# 사용자 권한 추가
grant all privileges on [데이터베이스명.테이블명] to [사용자@호스트] \
identified by '비밀번호' [with grant option];

GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'localhost' \
IDENTIFIED BY 'stack';

grant all privileges on testdb.* to 'tester'@'%' identified by 'stack';

#사용자 생성
CREATE USER <username>@<host> IDENTIFIED BY 'password';

<host>
localhost # 로컬 호스트만 접속 허용 
172.168.19.100 # 특정 호스트만 접속 허용 
172.168.19.% # 해당 네트워크의 /24만 접속 허용
% # 모든 호스트 허용

# 사용자 생성 확인
USE mysql;
SELECT Uuser,Host,Passworkd From user WHERE User = 'user01';

# GRANT permission ON database-name.table-name TO user-name@host;
GRANT SELECT,INSERT ON Nobreak.user TO user01@localhost;
FLUSH PRIVILEGES;
SHOW GRANTs FOR user01@localhost;

# 권한 회수
# REVOKE permission ON database-name.table-name TO user-name@host;
```

### 데이터 조회

```bash
# SELECT field-name1, field-name2 ... FROM table-name [WHERE condition]
SELECT User,Host,Password FROM user;
```


### 데이터 삽입

```bash
# INSERT INTO table-name (field-name1, field-name2 ...) VALUES (value1,value2 ...)
INSERT INTO usertb (name,email) VALUES ('CHUSOO', 'CHIN@naver.com');

# SELECT * FROM usertb;
```

### 데이터 수정

```bash
# UPDATE table-name SET field-name = value ... [WHERE condition]
UPDATE user SET email = 'name@naver.com' WHERE name = 'han';
```

### 데이터 삭제

```bash
# DELETE FROM table-name WHERE condition;
DELETE FROM user WHERE id = 2;

SELECT * FROM user;
```