1. 패키지 설치 및 서비스 활성화
	- sudo dnf install gnome-remote-desktop -y
		sudo loginctl enable-linger test1
2. 공유 설정 - iLO 콘솔 GUI에서
	- `설정 > 공유 > 공유 켜기`
	- `화면 공유 > 화면 공유 켜기`
	- `연결 방식 > 암호 필요` 체크, 암호 `0110` 입력
	- `새로 연결하면 승인 요청` 체크 해제 - 켜면 승인 안하면 TigerVNC 창 바로 사라짐
3. 키링 문제 해결
```
mv ~/.local/share/keyrings ~/.local/share/keyrings.bak
mkdir -p ~/.local/share/keyrings
loginctl terminate-user test1
```
4. VNC 암호 재등록(GUI터미널)
```
printf "0110" | secret-tool store --label="GNOME Remote Desktop VNC Password" xdg:schema org.gnome.RemoteDesktop.VncPassword
secret-tool lookup xdg:schema org.gnome.RemoteDesktop.VncPassword
gsettings set org.gnome.desktop.remote-desktop.vnc encryption "['none']"
gsettings set org.gnome.desktop.remote-desktop.vnc auth-method 'password'
gsettings set org.gnome.desktop.remote-desktop.vnc view-only false
pkill -f gnome-remote-desktop

systemctl --user start gnome-remote-desktop.service # VNC 시작
ss -tlnp | grep 5900  # *:5900 떠야 정상
```
5. 화면 잠금 해제
	- GUI: `설정 > 개인 정보 보호 > 화면 잠금 > 자동 잠금 끄기`
6. 세션 확인 및 정리
	- loginctl list-sessions
	- sudo systemctl reboot -i # 강제 재부팅
7.  MobaXterm SSH 터널 - Windows

8. 클라이언트 접속
	- TigerVNC Viewer: `127.0.0.1:5901`, 암호 `0110`
		- 에러별 원인:
		    - `10061 거부` = Moba 터널 꺼짐 or iLO 그래픽 로그인 안됨
		    - 창 바로 사라짐 = 승인 요청 체크 or `encryption != none` or 키링 잠김