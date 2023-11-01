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
|회원 가입 시도|post|/auth/signup||email, password, nickname||
|로그인|post|/auth/login||email, password|UserToken|
|로그아웃( 클라이언트에서 jwt 삭제)||||||
|회원 탈퇴|delete|/auth/withdraw||email, password||
|인증번호로 가입 확정|patch|/auth/confirm||email, authNumber|boolean|
|회원 정보 조회|get|/users/:id|||User|
|회원 정보 수정|fetch|/users||nickname?, password?, emoji? |boolean|
|닉네임으로 회원 정보 조회|get|/users|nickname||User|

# Dto
User : { email, nickname}
UserToken : { email, nickname, token }





# 번개

|설명|header|method|url|querystring|body|response|
|-------------|-----|--|-------|--------------------|-----------|--------|
|번개 생성| Authorization : Bearer {jwt} |post|/meeting||MeetingRequest||
|번개 리스트 조회| |get|meeting||| [MeetingResonse] |
|번개 검색| |get|meeting/search|size : number, page: number, keyword: string, country: string, city: string, state: string, street: string, zipCode: string, detail: string|||
|번개 수정| Authorization : Bearer {jwt} |put|/meeting/{meetingId}|| MeetingRequest ||
|번개 참가| Authorization : Bearer {jwt} |post|/meeting/{meetingId}/participate|| ||
|번개 떠나기| Authorization : Bearer {jwt} |post|/meeting/{meetingId}/leave|| ||
|번개 삭제| Authorization : Bearer {jwt} |delete|/meeting/{meetingId}||||

# Dto
MeetingRequest
```
{
	"title":"제목",
	"description":"설명",
	"address": {
		"country" : "한국",
		"city" : "서울",
		"state" : "성동구",
		"street" : "성수일로",
		"zipCode" : "1234",
		"detail" : "303호"
	},
        "meetingAt" : "2023-05-25T00:00:00" ,
	"openChat": "openChat",
	"numberOfRecruits" : 12
}
```
MeetingResonse
```
{
	"id": 1,
	"owner": {
		"id": 1,
		"email": "dltntnqo@naver.com",
		"nickname": "soob"
	},
	"title": "제목",
	"description": "설명",
	"location": {
		"country": "한국",
		"city": "서울",
		"state": "성동구",
		"street": "성수일로",
		"zipCode": "1234",
		"detail": "303호"
	},
	"meetingAt": "2023-05-25T00:00:00",
        "createdAt": "2023-06-03T03:08:48.991422",
	"numberOfRecruits": 10,
	"numberOfParticipants": 0
}
```