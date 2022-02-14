# 마이그레이션 시작


## 개발 디비 적용 먼저 확인

`yarn migration:cdev -n 단수형클래스명`

`./migrations/development/ 하위에 {timestamp}-{클래스명}.ts` 로 파일이 생성된다

파일 내부 쿼리문 확인

`yarn migrations:rundev`

데이터베이스 적용 확인
`yarn migrations:revertdev` 데이터베이스 적용 되돌리기



## 프로덕션 디비 마이그레이션
`yarn migration:cprod -n 단수형클래스명`

`./mgrations/production/ 하위 {timestamp}-{클래스명}.ts` 로 파일 생성됨.

파일 내부 쿼리문 확인

`yarn migrations:rundev`

데이터베이스 적용 확인

`yarn migrations:revertprod` 데이터베이스 적용 되돌리기


