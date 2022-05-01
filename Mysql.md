Mysql

# 용어
### 스토리지 엔진
InnoDB, Memory 등 스토리지 엔진은 사용자가 요청한 SQL 문을 토대로 DB 에 저장된 디스크나 메모리에서 필요한 데잉터를 가져오고 Mysql 엔진으로 보내주는 역할을 수행합니다. 온랑인상의 트랜잭션 발생으로 데이터를 처리하는 OLTP 환경에서는 일반적으로 InnoDB 엔진을 사용합니다.

### Mysql 엔진
사용자가 요청한 sql 문의 문법 검사를 수행하고 sql 을 최소 단위로 분리하여 원하는 데잉터를 빠르게 찾는 경로를 찾습니다. 또한, 스토리지 엔진에서 받은 데이터 중 불필요한 데이터를 제거 혹은 가공하는 역할을 합니다.

### 인덱스

### 뷰


# 기능
## 계정
### 계성생성
아래 명령어로 계정을 생성할 수 있습니다.
```
CREATE USER '사용자명'@'접속 호스트 IP' IDENTIFIED BY '비밀번호';
```

만약 특정 호스트(111.111.111.111)만 계정에 접근가능하게 하려면 'web'@'111.111.111.111' 와 같이 할 수 있고, 아무곳에서나 접근가능하게 하려면 'web'@'%' 를 합니다. 또한, 'web'@'192.68.%.%' 와 같이 특정 대역폭으로 IP 를 설정할 수도 있습니다.

참고로 사용자명이 동일해도 IP 가 다르면 다른 계정으로 취급됩니다. 따라서 권한도 각각 부여해야합니다.

### 권한부여
계정에 따라 수행할 수 있는 권한을 설정할 수 있습니다.
```
# 인스턴스 레벨단위
GRANT 권한명, 권한명 ON *.* TO '사용자명'@'접속 호스트 IP';
# 데이터베이스 레벨단위
GRANT 권한명, 권한명 ON 데이터베이스명.* TO '사용자명'@'접속 호스트 IP';
# 오브젝트 레벨단위
GRANT 권한명, 권한명 ON 데이터베이스명.오브젝트명.* TO '사용자명'@'접속 호스트 IP';
```

아래는 일반적인 예제입니다.
```
GRANT create, drop ON db1.* to 'web'@'111.111.111.111';
GRANT ALL PRIVILEGES ON *.* TO 'web'@'111.111.111.111';
```

### 권한회수
아래 명령어로 권한을 회수할 수 있습니다.
```
REVOKE 권한명, 권한명 ON *.* FROM '사용자명'@'접속 호스트 IP';
```


## Replication
### Replication 방식
Mysql 의 복제 방식은 기본적으로 동기, 비동기로 나뉩니다. 동기 방식은 Master 노드에 데이터 변경이 발생할 경우 Slave 노드까지 동시에 적용되는 것을 보장하는 방식이며, 비동기 방식은 Master 노드의 변경과 Slave 노드로의 적용이 동시에 이루어지지 않습니다. 따라서 동기 방식의 경우 Master 노드에 장애가 생겨도 Slave 노드를 통해 서비스를 이어갈 수 있지만, 비동기의 겨우 데이터 정합성에 문제가 발생할 수 있습니다.

Mysql 의 Replication 은 기본적으로 비동기로 동작합니다. Single point of failure 를 없애려는 cluster 와 달리 단순히 데이터만 복제하며, 모든 데이터가 동기화되는 cluster 와 달리 동기화가 비동기적으로 발생합니다.

cluster 와 비교하여 동기화도 보장하지 않고 쿼리를 분산할 수도 없지만, 값을 변경하기 위해서 클러스터 군을 이루는 다른 서버들도 값이 변경되었는지 확인해야하는 cluster 보다 빠르게 데이터를 변경할 수 있어 쿼리 성능이 빠르므로, 실시간 동기화가 필요없는 경우 cluster 대신 replication 을 사용합니다.

따라서, 쿼리의 중요도를 판단하여 매우 중용한 쿼리는 Master 노드로, 이외의 읽기 쿼리는 Slave 노드로 분기시켜야 합니다. (보통 Master 로 쓰기 & 읽기, Slave 로 읽기 작업을 수행합니다.)


### 동작방식
Master 노등에서 변경되는 데이터에 대한 이력을 Binary log 에 기록하면 Replication Master Thread 가 비동기적으로 이를 읽어서 slave 에 전송하고 Relay log 에 기록합니다.

![image](https://user-images.githubusercontent.com/50065692/161390553-b6690c47-f2c7-4586-8236-76ee380042bb.png)

### Binary log, Relay log
데이터 복구를 목적으로 Create, Drop 등의 DDL 과 Insert, Update 등의 DML 이벤트를 저장합니다. (일반적인 show, select 문은 저장되지 않습니다.) 아카이브된 데이터가 있고 아카이브 된 다음에 들어온 이벤트를 기록한 Binary log 가 있으면 원하는 시점으로 데이터를 복구할 수 있습니다. 데이터베이스를 변경하는 모든 이벤트가 저장되어 있으므로 이를 Slave 에서 다시 실행하는 것만으로도 복사된 데이터베이스가 만들어집니다.

바이너리 로그를 활성화하면 로그를 제어하고 변경된 이벤트를 작성해야 하므로 성능이 약간 저하됩니다. 또한, replication 을 사용하면 Master 노드에서 로그를 읽어가므로 디스크 I/O 도 발생하게 됩니다.

my.cnf 에서 활성화할 수 있습니다.
```
[mysqld]
log-bin=/data dir/base_name
```

mysqlbinlog 프로그램으로 로그를 확인할 수 있습니다.

Relay log 는 Slave 에 저장되며 Binary log 와 내용, 포맷 모두 동일합니다.

## Cluster
MySQL Cluster 는 기존의 MySQL Replication 의 Master & Slave 의 단점을 보완하고 보다 안전한 시스템 구현이 가능하게 해줍니다. 대체로 Cluster 로 묶여진 서버는 Multi Master 서버로 활용되어 어느 서버에서 데이터가 입력, 수정, 삭제 되더라도 다른 데이터 서버로의 갱신이 신속히 이루어집니다.

또한 Replication 에서와는 다르게 장애 발생시, 장애 포인트를 인지하여 스스로 복원하는 기능을 제공하고 있어 무정지 DB시스템을 원하는 고객에게 권장할만 합니다. 다량의 접속이 이루어져 DB 서버가 다운되어도 또 다른 서버로 서비스를 유지하기 위한 시스템으로 보면 됩니다.



## 트랜잭션
### autocommit
여러 줄의 쿼리에서 rollback 혹은 commit 연산을 만나면 하나의 트랜잭션이 종료됩니다. MySQL 의 기본 스토리지 엔진은 InnoDB 로, 기본적으로 autocommit (줄 단위 커밋) 모드가 켜져있는 상태이므로 트랜잭션이 지원되지 않습니다. 트랜잭션을 지원받기 위해서는 autocommit 모드를 false 로 변경해야합니다.
```
show variables like '%commit%'; // commit 모드 확인하기 
set @@autocommit=0;               // autocommit모드 false로 변경
show variables like '%commit%';
```
위 명령을 통해 세션단에서 autocommit 모드를 조작할 수 있고, DB 의 기본세팅을 변경하기 위해서는 config 파일을 작성해야합니다.
```
[mysqld]
autocommit=0
```

### DDL rollback
DDL 은 트랜잭션 안에서 실행되더라도 롤백되지 않습니다. 롤백 대상이 아니므로 항상 autocommit 됩니다.
(https://dev.mysql.com/doc/refman/5.7/en/cannot-roll-back.html)

# Lock
### Shared lock (LS, Read lock)
읽기 잠금으로, 하나의 리소스에 대해 동시에 읽을 수는 있지만 변경은 불가능하게 하는 lock 입니다. 하나의 트랜잭션에서 데이터를 읽으려고 할 때 다른 shared lock 은 허용되지만 exclusive lock 은 불가능합니다. 


### Exclusive lock (LX, Wirte lock)
쓰기 잠금으로, 하나의 트랜잭션에서 데이터를 변경할 때, 트랜잭션이 완료되기 전까지는 해당 테이블을 읽거나 쓰지못하게 합니다.

한 트랜잭션이 exclusive lock 을 취득하면 다른 트랜잭션은 shared lock 을 취득할 수 없습니다.
한 트랜잭션이 exclusive lock 을 취득하면 해당 테이블에 대해 다른 트랜잭션은 exclusive lock 을 취득할 수 없습니다.

락이 걸리는건 데이터나 테이블인거같고 걸리게한 트랜잭션이 락을 취득했다고 표현하는건가??



### Metadata lock
사용중인 오브젝트(table, trigger, event 등) 접근과 데이터 일관성을 유지하기 위해 metadata lock 을 사용합니다. 트랜잭션이 유지되는 동안에 DDL 작업이 들어오면 락이 걸리고, DDL 작업이 대기하는 동안 신규로 유입된 DML 쿼리 역시 대기상태로 빠집니다. 이떄 대기중인 쿼리들은 "Waiting for table metadata lock" state 가 됩니다. 

즉, autocommit 이 off 일 때는 어떠한 쿼리가 실행되든지간에 트랜잭션이 시작되고 commit 혹은 rollback 이 되기 전에는 사용된 모든 오브젝트에 metadata lock 이 설정되므로 DDL 을 실행할 수 없습니다. 따라서 항상 명시적으로 commit/rollback 을 작성하여 트랜잭션을 종료해주어야 합니다.

빈도가 높은 오브젝트일수록 운영 시간대에 변경하기 어렵지만 원한다면 metadata lock 을 잡는 모든 세션을 종료한 후에 적용할 수 있습니다.

lock_wait_timeout 파라미터를 별도로 설정하여 설정된 시간만 대기하고 DDL 작업을 취소할 수도 있습니다.

* Todo. 트랜잭션 실행 -> ddl 실행 => metadata lock 이 걸린 상태에서 ddl 을 취소하면 어떻게되는지??


https://suhwan.dev/2019/06/09/transaction-isolation-level-and-lock/

# Reference
* https://myinfrabox.tistory.com/38?category=804723
* https://sysdocu.tistory.com/970