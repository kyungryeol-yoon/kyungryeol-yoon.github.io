---
title: "[MySQL] MySQL 사용자 추가(권한추가)"
date: 2016-11-02
tags: [database, mysql, create, user]
description: "MySQL 사용자 추가와 권한 부여 방법. create user로 계정·암호를 만들고 Host '%'로 외부 접근을 허용하거나 사용자를 삭제하는 방법을 정리한다."
---

## 사용자 추가

```sql
mysql> create user user_id;
```

### 사용자(user)를 추가하면서 패스워드까지 설정

```sql
mysql> create user user_id@localhost identified by 'PASSWORD';
```

### 외부 접근을 허용하는 사용자 추가

> 💡 기존에 사용하던 계정에 외부 접근 권한을 부여하려면, Host를 '%'로 하여 똑같은 계정을 추가한다.

- `%`는 외부에서의 접근을 허용한다는 의미다.

```sql
mysql> create user 'user_id'@'%' identified by 'PASSWORD';
```

## 다른 방법: mysql.user 테이블에 직접 추가

- mysql database 선택

```sql
mysql> USE mysql;
mysql> INSERT INTO user (Host, User, Password) VALUES ('localhost', 'userid', password('PASSWORD'));
mysql> INSERT INTO user (Host, User, Password) VALUES ('%', 'userid', password('PASSWORD'));
mysql> FLUSH privileges;
```

### 등록된 모든 사용자 ID 조회

```sql
mysql> select * from user;
```

## 사용자 삭제

- `drop user`로 삭제

```sql
mysql> drop user 'User_ID'@localhost;
```

- user 테이블에서 직접 삭제

```sql
mysql> delete from user where user = 'User_ID';
```
