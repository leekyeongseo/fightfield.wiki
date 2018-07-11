Welcome to the fightfield wiki!

## 1.ngrok 설치
* https://ngrok.com/download 들어가서 파일 다운로드
* 다운로드 받은 파일 압축 풀고, 작업 폴더(fightfield) 안으로 이동
![](https://imageshack.com/a/img921/7210/dc2exp.png)
* 터미널 한개로는 fightfield 폴더안에서 `rails s` 실행하여 localhost 띄어놓기
* 윗줄의 rails 실행중인 상태에서! 다른 터미널 한개로는, fightfield 폴더안으로 이동한 후에 `./ngrok http 3000` 입력 + 엔터!
![](https://imageshack.com/a/img921/6109/jVKvdr.png)
* 빨간색 부분으로 표시한 부분, http 말고 https로 시작하는 주소 **복사해놓기**.localhost대신 이걸로 접속.
* 두 개의 터미널에서 계속 서버 유지!

**Reference** https://www.youtube.com/watch?v=oy13mDsXC4s


## 2.url 승인받기
* https://developers.facebook.com/apps/189924545021222/settings/basic/  이 주소로 이동
![](https://imageshack.com/a/img924/2261/Ktd6GB.png)
* App Domains 에, 위에서 복사해두었던 주소 복붙 ex) `https://f548fe2d.ngrok.io` (요 주소는 ./ngrok http 3000 할때마다 바뀜)
* App Domains에 이미 입력되어 있는 주소는 걍 지워버려도 됨
* Save Changes 누르기
* localhost말고 ngrok으로 띄웠던, https://로 시작하는 주소로 접속하면 페북 로그인 & 공유 버튼 작동!!!!!!

## ngrok 으로 https:// 로 시작하는 주소 받고, 이것을 App Domains에 입력하고 Save Changes하는 작업은 매번 해야함 ㅠ-ㅠ AWS에 정식 도메인 등록하기전까지 일단은..