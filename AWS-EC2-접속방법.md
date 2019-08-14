- 주의 사항 : 공인ip가 매일 변경되니, 매일 확인 필요

## MAC 기준
 - 다음과 같은 sh 파일을 생성하여 실행시켜 주면 자동 접속 됩니다 :)

```bash
serverip= ***.***.***.*** (매일 변경되는 ip 넣어주시면 됩니다.)
keyname=KEY-TRAINING-Rescue9.pem (슬랙을 통해 공유)
findpath=$(find . -name $keyname | head -n 1)
echo $findpath
chmod 400 $findpath
ssh -i $findpath ubuntu@$serverip -y
```

## Windows 기준
 - 슬랙에 공유된 pem으로 putty를 접속!(해당 방법은 자세히는 몰라서 죄송합니다ㅠㅠ 업데이트 해주시면 감사하겠습니다!)