## Yesterday
1. 반, 코니
    - Comment, Article 구현 완료

2. 쿠기, 코
    - User 구현 거의 완료

-------------------------------------------
## Today
1. 도넛
   - 메인 페이지 (로그인, 회원가입)

2. all
    - User Entity 코드 리뷰
    - Article Entity, Comment Entity 코드 리뷰
    - 코드 합치기

3. 쿠기, 코
    - User : argument resolver
    - entity validator
-------------------------------------------
## 코드 리뷰 
### Article, Comment
1. Exception naming ex) NotFound.. or ..NotFound
2. User isPresent 할지 말지
3. User 생성자 private
4. LocalDateTime front에서 formatting
5. id table, article table, comment table, like table 사용하는 방식
6. user dto 반영 (실제 만들 것으로)
7. user에 사용자 체크 로직
8. !보다 Not이 좋다
9. article, comment validation (?)
10. timeline show 어떤 식으로 뿌려줄지 (시간순, ...?)
11. Interceptor 추가 구현 
12. Article, Comment Interceptor test
13. service test 통일 x

### User
14. entity type 
15. 기본 생성자 private
16. toString : 로그 찍기
17. assembler encryptor 인스턴스 떄문에 non-static => 통일 x
18. isMatch할지 객체에 메세지 던질지, naming
19. Transactional class or update
20. find transactional(readOnly)
21. user delete isPresent로 변경
22. interceptor config * or ** 
23. uri에 api붙일지 안붙일지
24. uri 상수 처리
25. 수정 됐을 때 Session
26. sessionuser의 위치 
27. redirect view 대신 string 


###                                                                                                    작성자 : 쿠기