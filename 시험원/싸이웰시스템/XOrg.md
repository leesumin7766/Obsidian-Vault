
GNOME Classic

222 서버에 GNOME 데스크탑 + Xorg + RDP 서비스(3389) 3개를 깔아야 MobaXterm에서 3391로 RDP가 붙는다는 뜻입니다.

```
# 1. 가상화 호스트 패키지 설치 - 시험서 1장 virt-install 쓰려면 이게 필수
dnf groupinstall -y "Virtualization Host"
```
```
# 2. 데몬 켜기 - RHEL9는 virtqemud, RHEL8은 libvirtdsystemctl enable --now libvirtdsystemctl enable --now virtqemud.socketsystemctl enable --now virtnetworkd.socketsystemctl enable --now virtstoraged.socketsystemctl enable --now virtnodedevd.socket
```
```
# 3. 상태 확인systemctl status virtqemud.socketlsmod | grep kvm
```
```
# 4. 다시 확인virsh --connect qemu:///system list --allvirsh list --all
```

virt-viewer demo-guest1

### 만약 원격 화면이 검은화면이라면(서버 정상)

```
rm -f /home/test1/.Xauthority
```
```
# 2. Wayland 다시 꺼졌는지 확인 (재부팅하면 원복되는 경우 있음)
cat /etc/gdm/custom.conf | grep Wayland
```

```
# 3. xrdp 완전 재시작sudo systemctl restart xrdploginctl terminate-user test1ss -tlnp | grep 3389
```
하고 다시 원격 데스크톱 연결

