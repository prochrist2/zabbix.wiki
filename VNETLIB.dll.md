컴퓨터에 VNETLIB.dll이 없어 프로그램을 시작할 수 없습니다. 프로그램을 다시 설치하여 이 문제를 해결하십시오

1. C:\Windows\System32\VNETLIB.dll  파일 copy

2. GNS3
edit - preferences - VMware - Advanced local settings 
a) vmnet2 to vmnet3 Configure (zabbix 서버 NIC 2개 사용)
b) "Block network traffic originating from the host OS" 체크

3. VMWARE WORKSTATION
Network Adaptor - Custom (VMnet2)/Custom (VMnet3)