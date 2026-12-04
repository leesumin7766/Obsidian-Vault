GNOME(Standard) Wayland

1. Session > SSH > `210.96.71.222:22`
2. New SSH tunnel 클릭해서 설정
	- Tools > MobaSSHTunnel > 왼쪽 아래 `New SSH tunnel` 클릭
	- Forwarded port: `3391`
	- Remote server: `127.0.0.1`
	- Remote port: `3389`
	- SSH server: `210.96.71.222`
	- SSH port: `22`
	- SSH login: `root`  
	    Save하면 목록에 3391 생김. VNC는 5901 -> 127.0.0.1:5900 으로 하나 더.
3. 서버 랜카드 확인 ip -br link
4. 없으면 설치
	- ```
dnf install -y clang llvm gcc-toolset-15 atdnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpmdnf install -y xrdpsystemctl enable --now xrdp
	``` 
5. 필수 패키지 설치
```
dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
```
```
dnf install -y clang llvm gcc-toolset-15
dnf groupinstall -y "Server with GUI"
dnf install -y xrdp xorgxrdp xorg-x11-drv-dummy tigervnc-server gnome-session gnome-classic-session
```
```
systemctl enable --now xrdp
```
6. RHEL9 EPEL 버그 패치 - xorg.conf 경로 꼬임
```
rm -f /etc/X11/xrdp/xorg.conf /etc/xrdp/xorg.conf
dnf reinstall -y xorgxrdp
ls -l /etc/X11/xrdp/xorg.conf  # 파일로 떠야 정상
ln -sf /etc/X11/xrdp/xorg.conf /etc/xrdp/xorg.conf
```
7. 일반 유저 생성 
```
adduser test1
echo 'test1:비밀번호' | chpasswd
usermod -aG wheel test1
```
8. startwm.sh GNOME 고정 - 안하면 Window manager exited quickly 에러
```
cat > /etc/xrdp/startwm.sh <<'EOF'
#!/bin/sh
export GNOME_SHELL_SESSION_MODE=classic
export XDG_CURRENT_DESKTOP=GNOME-Classic:GNOME
exec gnome-session
EOF
chmod +x /etc/xrdp/startwm.sh
setsebool -P xrdp_can_connect_all 1
```
9. XDP 확인/해제 xdp-loader unload enp4s0 --all
10. 청소 + 재시작
```
    pkill -9 Xorg; rm -rf /tmp/.X11-unix/*; mkdir -p /tmp/.X11-unix; chmod 1777 /tmp/.X11-unix
    rm -f /home/test1/.Xauthority
    systemctl restart xrdp
```
9. 포트 열기 확인 ss -tlnp | grep 3389 # LISTEN *:3389 xrdp 떠야 함
10. 터널 재생 버튼 클릭 (3391)
11. 원격데스크톱에서 IP 연결 127.0.0.1:3391