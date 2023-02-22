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
|회원 가입 시도|post(form-data?)|/users/signup||email, password, nickname||
|로그인|post(form-data?)|/users/signin||email, password|UserToken|
|로그아웃( 클라이언트에서 jwt 삭제)||||||
|회원 탈퇴|delete|/users|email, password|||
|인증번호로 가입 확인|fetch|/users/confirm|authNumber|||
|회원 정보 조회|get|/users/:id|||User|
|회원 정보 수정|fetch|/users/:id||nickname?, password?|User|

## Dto
User : { email, nickname}
UserToken : { email, nickname, token }



