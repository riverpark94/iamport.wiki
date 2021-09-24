# 📜 API

## Common Error
  - 404 : Not Found
  - 500 : Internal Server Error

<br>
<br>


# 📃 **USERS**

#### **TABLE : Users**

| Field     | Type         | Null |   Key   | Default | Extra          |
| --------- | ------------ | ---- | ------- | ------- | -------------- |
| id        | int          | NO   | PRI, FK | NULL    | auto_increment |
| nickname  | varchar(255) | NO   |         | NULL    |                |
| email     | varchar(255) | NO   |         | NULL    |                |
| password  | varchar(255) | NO   |         | NULL    |                |
| createdAt | datetime     | NO   |         | NULL    |                |
| updatedAt | datetime     | NO   |         | NULL    |                |

***
### 📫 **POST**

- Endpoint : **[POST]** /user/join
- Description: 유저가 회원가입을 했을 때, 회원정보를 데이터베이스에 저장한다. input 값은 `email, nickname, password`를 받는다. 중복되는 값은 `email`로 구분한다.
- Request Example:
```js
{
    "email": "assignment@example.com",
    "nickname": "팬더",
    "password": "abc123"
}
```
- Response Example:
```js
{
    "data": "OK"
}
```
- ERROR : 
    - 이미 이메일이 존재할 경우 `403`
    - 이메일, 닉네임, 비밀번호 컬럼이 비었을 경우 `400`
    - 닉네임이 10자 초과인 경우 `403`
    - 비밀번호에 영문과 숫자가 포함되지 않았을 경우 `403`

***

- Endpoint : **[POST]** /user/login
- Description: 유저가 로그인을 했을 때, 회원정보를 데이터베이스에서 확인한다.
- Request Example:
```js
{
    "email": "assignment@example.com",
    "password": "abc123"
}
```
- Response Example:
```js
{
    "token": "eyV1QiLCJhbGciOiJIUzUxM..",
    "user": {
        "id": 1,
        "email": "assignment@example.com",
        "nickname": "팬더",
        ...
    }
}
```
- ERROR : 
    - 존재하지 않은 이메일일 경우 `403`
    - 비밀번호가 틀렸을 경우 `403`


***

### 📭 **DELETE**

- Endpoint : **[DELETE]**   /user/logout `인증`
- Description: 토큰을 삭제한다.
- ERROR : 
- Response Example:
```js
{
	"data": "OK"
}
```
- ERROR : 
    - 인증 정보가 없을 경우 `401`

***

- Endpoint : **[DELETE]**   /user/withdraw `인증`
- Description: Users DB에서 데이터를 삭제한다.
- Response Example:
```js
{
	"data": "OK"
}
```
- ERROR : 
    - 인증 정보가 없을 경우 `401`

<br>
<br>

***

# 📃 **Payment**

#### **TABLE : Payments**

| Field        | Type         | Null | Key | Default | Extra          |
| ------------ | ------------ | ---- | --- | ------- | -------------- |
| id           | int          | NO   | PRI | NULL    | auto_increment |
| imp_uid      | varchar(255) | NO   | FK  | NULL    |                |
| merchant_uid | varchar(255) | NO   |     | NULL    |                |
| content      | varchar(255) | NO   |     | NULL    |                |
| amount       | int          | NO   |     | 0       |                |
| cancel_amount| int          | NO   |     | 0       |                |
| createdAt    | datetime     | NO   |     | NULL    |                |
| updatedAt    | datetime     | NO   |     | NULL    |                |

