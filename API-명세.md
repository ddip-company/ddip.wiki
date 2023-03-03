baseurl : ?

# resonse 예시
```
{ 
 status : 200, 
 data : { email : "", nickname : "" }
}
```


# 회원

|설명|method|url|querystring|body|response|
|---|--|-------|-----|----|--------|
|회원 가입 시도|post(form-data?)|/auth/signup||email, password, nickname||
|로그인|post(form-data?)|/auth/signin||email, password|UserToken|
|로그아웃( 클라이언트에서 jwt 삭제)||||||
|회원 탈퇴|delete|/users|email, password|||
|인증번호로 가입 확정|patch|/auth/confirm|email, authNumber||boolean|
|회원 정보 조회|get|/users/:id|||User|
|회원 정보 수정|fetch|/users/:id||nickname?, password?|boolean|

# Dto
User : { email, nickname}
UserToken : { email, nickname, token }



