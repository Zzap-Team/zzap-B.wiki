# Zzap Log Backend
허접하게 만든 블로그

## 스택
1. nestjs: typescript를 활용할 수 있어서?
2. mariadb: RDBMS 써보고 싶어서
3. graphQL: API를 활용해 프래임워크에 자유롭고 싶어서, 원하는 정보만 Req, Res할 수 있음

## commit message
0. 한 번에 한 기능씩 commit하기
1. Nest 모듈 생성, 수정 : "[모듈]"
2. 환경설정, npm 패키지 추가 : "[환경]"
4. to be continue...

## Branch 관리
1. dev: 개발 관리
2. feature: 기능 업데이트
3. feature -> dev merge하려면 PR 있어야함



## 그래프QL CRUD API
```
mutation{
  createArticle(createArticleDTO: {title: "new article", content: "hello world!"}){
    articleID
    title
    content
    createdAt
    updatedAt
  }
}


query{
  getArticle(articleID: "ID값 넣기"){
		articleID
    title
    content
  }
}

query{
  getArticles{
		articleID
    title
    content
  }
}

mutation{
	deleteArticle(articleID: "ID값 넣기")
}

mutation{
	updateArticle(articleID: "ID값 넣기", updateArticleDTO: {title: "title", content: "content"})
}
```