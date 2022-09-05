# 第一周

![image](https://user-images.githubusercontent.com/79733353/188368171-d8f4d316-f636-4232-a768-0f25fe233294.png)

1.Linux installation

2.network setting {networkManager,networking

3.ssh server{ no passwd, scp, sftp

4.ftp server

5.sambc

6.nfs

7.www{apache,nginx,open resty,

8.php

9.mysgl

為最基本

hostnamectl set-hostname 帳號名稱

gedit /etc/hosts

![image](https://user-images.githubusercontent.com/79733353/188452468-c654fda1-9caa-48ce-95d6-34a4c05a69cd.png)

ping 192.168.56.**(ip位置

![image](https://user-images.githubusercontent.com/79733353/188447953-8b07d5cc-2a73-431c-ac39-03136287ec3e.png)

![image](https://user-images.githubusercontent.com/79733353/188451211-114c8d7e-6d13-4bbe-84a3-a2129cc773cd.png)

![image](https://user-images.githubusercontent.com/79733353/188452667-37e6388a-2627-4944-9687-4ab2b2e33710.png)

關掉防火牆 兩台虛擬機都要

![image](https://user-images.githubusercontent.com/79733353/188452928-d8203a30-46f6-4bf6-90c5-f2b88c7a721e.png)

systemctl start sshd

![image](https://user-images.githubusercontent.com/79733353/188453508-98a40faa-efb5-4400-9187-5bc23cd95809.png)

ssh-keygen   公鑰

![image](https://user-images.githubusercontent.com/79733353/188453728-9a8b9d52-e0f3-45f6-8051-29dc25ce3e60.png)

傳送公要到另一個虛擬機

ssh-copy-id root@centos

![image](https://user-images.githubusercontent.com/79733353/188461620-5c99eb1c-52cd-476d-987e-a559dfdda149.png)

結果

![image](https://user-images.githubusercontent.com/79733353/188461806-48853b48-1bac-45fb-a15d-7993545cf9b5.png)


