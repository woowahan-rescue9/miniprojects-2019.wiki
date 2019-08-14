## 코드 리뷰 
### Article, Comment
- [ ] Exception naming ex) NotFound.. or ..NotFound
- [ ] User isPresent 할지 말지
- [x] User 생성자 private
- [ ] LocalDateTime front에서 formatting
- [ ] id table, article table, comment table, like table 사용하는 방식
- [x] user dto 반영 (실제 만들 것으로)
- [x] user에 사용자 체크 로직
- [x] !보다 Not이 좋다
- [ ] article, comment validation (?)
- [ ] timeline show 어떤 식으로 뿌려줄지 (시간순, ...?)
- [ ] Interceptor 추가 구현 
- [ ] Article, Comment Interceptor test
- [ ] service test 통일 x

### User
- [ ] entity type 
- [ ] 기본 생성자 private
- [ ] toString : 로그 찍기
- [ ] assembler encryptor 인스턴스 떄문에 non-static => 통일 x
- [x] isMatch할지 객체에 메세지 던질지, naming
     => User에 checkEncryptedPassword 추가하는 것으로 변경
- [x] Transactional class or update
     => Class에 transactional
- [x] find transactional(readOnly)
     => find : readyOnly
- [ ] user delete isPresent로 변경
- [ ] interceptor config * or ** 
- [ ] uri에 api붙일지 안붙일지
- [ ] uri 상수 처리
- [ ] 수정 됐을 때 Session
- [ ] sessionuser의 위치 
- [ ] redirect view 대신 string 
- [ ] SessionUser -> DTO
- [ ] SessionUser naming
- [ ] test code method naming
-----------------------------------------------
추가 이슈
- [ ] UserAssembler static 메서드 통일 (?)
- [ ] Session 값에 대한 테스트