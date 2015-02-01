## 천사의 섬 REST API

(세션에 로그인 정보 들어있다고 가정)

### 최초 로그인 (아이디 설정)
* path : /api/login
* parameter : authkey(string), name(string)
* response : result(string - "succeed" / "failed"), error(string)

### 로그인
* path : /api/login
* parameter : authkey(string)
* response : result(string = "succeed" / "failed"), error(string)

### 도움이 필요한 포스팅 목록
* path : /api/need
* parameter : category(string)
* response :
```
[
	{ id : 12, title : “title sample”, contents : “content sample …”, photo : null },
	{ id : 15, title : “title sample”, contents : “content sample …”, photo : “/photo/sample1.png" },
]
```

### 내가 쓴 포스팅 목록
* path : /api/mypost
* parameter : category(string)
* response :
```
[
	{ id : 12, title : “title sample”, contents : “content sample …”, photo : null },
	{ id : 15, title : “title sample”, contents : “content sample …”, photo : “/photo/sample1.png" },
]
```

### 따뜻한 편지
* path : /api/letter
* parameter : (none)
* response :
```
[
	{ id : 12, title : “title sample”, contents : “content sample …”, photo : null },
	{ id : 15, title : “title sample”, contents : “content sample …”, photo : “/photo/sample1.png" },
]
```

### 내용 보기
* path : /api/view
* parameter : id(int)
* response :
```
[
	{ writer : “nickname_1234”, comment : “ak_ple_hahahaha” }
]
```

### 글쓰기 (POST-json)
* path : /api/write
* parameter : category(string - “praise” / “proud" ), title(string), contents(string), photo(string)
* response : result(string - “succeed” / “failed"), error(string)

### 답글 달기 (POST-json)
* path : /api/comment
* paramater : id(int), comment(string)
* response : result(string - “succeed” / “failed"), error(string)

### 사용자 정보
* path : /api/userinfo
* parameter : (none) or nickname(string)
* response :
```
{
	nickname : “라파엘”,
	level : 3,
	point : 180,
	need : 200
}
```