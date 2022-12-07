# 第一周

![image](https://user-images.githubusercontent.com/79733353/188368171-d8f4d316-f636-4232-a768-0f25fe233294.png)

由於nas ftp server被攻擊,所以user的密碼更改為user1234@#

1.Linux installation

2.network setting {networkManager,networking

3.ssh server{ no passwd, scp, sftp

4.ftp server

5.sambc

6.nfs

7.www{apache,nginx,open resty,

8.php

9.mysgl

10.DNS basic

11.ipv6

12.NAT

13.DHCP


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

# 第二周

[[CentOS 7 下 yum 安装和配置 NFS](https://qizhanming.com/blog/2018/08/08/how-to-install-nfs-on-centos-7)](https://qizhanming.com/blog/2018/08/08/how-to-install-nfs-on-centos-7)

stat b.txt  (b.txt詳細資訊

[GNU / Linux 各種壓縮與解壓縮指令](http://note.drx.tw/2008/04/command.html)

tzr -czvf teat.tar.gz test (壓縮檔案為test.tar.gz

![image](https://user-images.githubusercontent.com/79733353/189595115-b0757289-d310-46ab-9f65-045656adaac3.png)

伺服器

![image](https://user-images.githubusercontent.com/79733353/189595625-dca3ed6f-6c2c-4507-acf8-58e2324df38e.png)

主機名稱

![image](https://user-images.githubusercontent.com/79733353/189595767-077ca9e9-a71d-49fa-84d5-ffd4d91b1056.png)

手動網路資料夾配置

![image](https://user-images.githubusercontent.com/79733353/189595835-f400850e-df86-4de2-86ad-f3022ca2d5ee.png)


![image](https://user-images.githubusercontent.com/79733353/189597601-961a69a6-9cec-4c5d-a1fa-84f8622c5b2f.png)

備份指令

![image](https://user-images.githubusercontent.com/79733353/189597754-596e71ec-1791-4550-bf97-5e77457062db.png)

timedatectl set-timezone Asia/Taiwan (時間設定

呈現時間

![image](https://user-images.githubusercontent.com/79733353/189600824-b5ae8d22-24df-4b7a-921c-af4f9d3eee86.png)

更新系統時間

ntpdate clock.stdtime.gov.tw

寫入到Liuxz

hwclock -w

[Linux 設定 crontab 例行性工作排程教學與範例](https://blog.gtwang.org/linux/linux-crontab-cron-job-tutorial-and-examples/)

### 必考題

例如每小時以 gtwang 帳號權限執行一次，則可以這樣寫：
```
# 每小時以 gtwang 帳號權限執行一次
0 * * * * gtwang /home/gtwang/script.sh --your --parameter
```
在系統的 crontab 設定檔中，只是多了一個使用者的欄位，其餘的設定方式都跟一般使用者的 crontab 相同。

# 第三周

[透過SAMBA讓CentOS與Windows共享目錄](https://josephjsf2.github.io/linux/2019/11/01/share_centos_folder_with_windows.html)

![image](https://user-images.githubusercontent.com/79733353/190968687-716bd51a-67b1-4b21-9ac6-1d7e7c1da3b9.png)

創建資料夾

![image](https://user-images.githubusercontent.com/79733353/190970983-0ea05848-0876-4063-92e8-77e958bde7b4.png)


# 第四周

![image](https://user-images.githubusercontent.com/79733353/192209485-2c367a2a-d708-4828-939c-5f7d290b9b2a.png)

reboot your computer

![image](https://user-images.githubusercontent.com/79733353/192209566-8992ec3d-9f6a-48ba-bd1d-a0413cc6066d.png)

![image](https://user-images.githubusercontent.com/79733353/192209616-0b932742-0b46-4aa6-a1b2-cd1705b333c7.png)

![image](https://user-images.githubusercontent.com/79733353/192209657-61098b89-367d-4a3d-9ea1-2aa0a2d495a1.png)

![image](https://user-images.githubusercontent.com/79733353/192209708-1f4a4b62-7e81-4fdd-8bf3-18ec07d6fe59.png)

![image](https://user-images.githubusercontent.com/79733353/192209744-8d2fad8f-ab8e-46b8-a8d8-ece692bc8209.png)

![image](https://user-images.githubusercontent.com/79733353/192209792-a0134021-64fa-409f-aa9b-564bafc814f0.png)

### rmp 考試必考



![image](https://user-images.githubusercontent.com/79733353/192215438-18631b40-dcbf-4aab-9bdc-7fcc8b412412.png)


```
wget https://src.fedoraproject.org/lookaside/extras/htop/htop-2.2.0.tar.gz/sha512/ec1335bf0e3e0387e5e50acbc508d0effad19c4bc1ac312419dc97b82901f4819600d6f87a91668f39d429536d17304d4b14634426a06bec2ecd09df24adc62e/htop-2.2.0.tar.gz  # compile tool

yum groupinstall "Development Tools"  # include compile tool
yum install ncurses-devel  # install libarary
tar xvfz htop-2.2.0.tar.gz # 解壓縮

cd htop-2.2.0  # 進入資料夾
./configure
make  # compile file
make install  # 把執行檔放到執行檔的位置，配置檔放到配置檔的位置。
htop  # 如果成功就可以執行，按下q可以離開

```

# 第五週

```
rpm -qa | grep httpd
systemctl start httpd
systemctl status httpd
netstat -tunlp | grep 21
netstat -tunlp | grep 80
```


[安裝ngrok](https://snapcraft.io/install/ngrok/centos)

```
sudo yum install epel-release

sudo yum install snapd

sudo systemctl enable --now snapd.socket

sudo ln -s /var/lib/snapd/snap /snap

sudo snap install ngrok
```

下載
```
wget https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-amd64.tgz --no-check-certificate
```
解壓縮
```
tar xvfz ngrok-v3-stable-linux-amd64.tgz
```
```
ps -ef |grep ngrok
curl 127.0.0.1
vim /etc/httpd/conf/httpd.conf
(systemctl restart httpd)
netstat -tunlp |grep 80
./ngrok config add-authtoken 2Fc71mwwejYlHjhjDOcuDX0X9sQ_7kiqgVzR3A7MW3tFUYrmL

./ngrok http 80
```
讀取檔案並輸出-dd

統計檔案與字數-wc

-l:顯示行數
-c:顯示字元數
-w:顯示英文字節

![image](https://user-images.githubusercontent.com/79733353/193529243-de251858-f5d7-4835-b626-7b8b0f8e3bb4.png)

![image](https://user-images.githubusercontent.com/79733353/193530061-381906ea-150e-49cb-87f6-d820d9b02db0.png)

![image](https://user-images.githubusercontent.com/79733353/193530093-d8b7fa54-08ab-4cea-8957-803256cd6455.png)

![image](https://user-images.githubusercontent.com/79733353/193530120-93906be8-1e85-4913-be0a-7b7170f5b65a.png)

![image](https://user-images.githubusercontent.com/79733353/193530151-6d3c6b8a-830b-4d9a-a4ed-135159a1a758.png)

![image](https://user-images.githubusercontent.com/79733353/193530181-bc894964-2e63-4b5f-aa62-cd6e717100db.png)

# 第七周

[https://help.aliyun.com/document_detail/41345.html](https://help.aliyun.com/document_detail/41345.html)

安装软件
执行如下命令，安装软件。
```
yum install -y ppp pptpd
```
执行vi /etc/pptpd.conf命令， 编辑配置文件，删除下列两行命令符前面的“#”，保存后退出。
```
#localip 192.168.0.1
#remoteip 192.168.0.234-238,192.168.0.245
```
执行vi /etc/ppp/options.pptpd命令，将ms-dns修改为223.5.5.5和223.6.6.6。保存后退出。
```
#ms-dns 10.0.0.1
#ms-dns 10.0.0.2
ms-dns 223.5.5.5
ms-dns 223.6.6.6
```
执行vi /etc/ppp/chap-secrets命令，设置pptpd的用户名和密码。根据需要添加账号，一行只添加一个用户账号。按照“用户名 pptpd 密码 IP地址”格式输入，每一项用空格隔开。保存后退出。
示例：test pptpd 123456 ，其中“*”表示所有IP。
```
# Secrets for authentication using CHAP
# client server secret IP addresses
test pptpd 123456 *
```
执行vi /etc/ppp/ip-up命令，设置最大传输单元MTU。在命令符[ -x /etc/ppp/ip-up.local ] && /etc/ppp/ip-up.local “$@”下方添加 ifconfig ppp0 mtu 1472。
```
/etc/ppp/ip-up. ipv6to4 ${LOGDEVICE}
[ -x /etc/ppp/ip-up.local ] && /etc/ppp/ip-up.local “$@”
ifconfig ppp0 mtu 1472
```
执行vi /etc/sysctl.conf命令，编辑配置文件，添加net.ipv4.ip_forward = 1配置，保存后退出。
```
net.ipv4.ip_forward = 1
```
执行sysctl -p命令，使修改后的参数生效。

再用systemctl status httpd 確認


ssh 遠端登入

spc 跨遠端複製

![image](https://user-images.githubusercontent.com/79733353/196118077-55c29e01-e630-4fc8-9c23-6063b19c01ee.png)

# 第八周

期中考 第九章~11


![image](https://user-images.githubusercontent.com/79733353/197455944-3d342968-c8f0-4c0f-a95d-4e5b47f9ab71.png)

![image](https://user-images.githubusercontent.com/79733353/197456643-05a0d130-bbde-4db3-a50f-51a3b4ced996.png)

![image](https://user-images.githubusercontent.com/79733353/197456768-d477898c-3206-4c7a-bd02-fcb7c701ed92.png)

![image](https://user-images.githubusercontent.com/79733353/197457330-0ff8d598-d571-4ccc-8297-411ac793125e.png)

ping幾次
```
ping -c 

```

![image](https://user-images.githubusercontent.com/79733353/197463760-2fb47513-1872-45b6-9105-001d3579ca20.png)

![image](https://user-images.githubusercontent.com/79733353/197463817-3056d64e-c71a-4a4b-90e6-ad9692879bf7.png)

![image](https://user-images.githubusercontent.com/79733353/197463846-0060067e-2261-45e0-87ce-d74a825988d1.png)

![image](https://user-images.githubusercontent.com/79733353/197465231-0504ee3a-782c-4c1f-bf9a-fb44d7187d95.png)

![image](https://user-images.githubusercontent.com/79733353/197465501-6fbb33b5-67df-4ea7-a11d-cdf8f8d79963.png)

![image](https://user-images.githubusercontent.com/79733353/197465893-a8f0e346-9b40-43d0-87b1-cb1bbde2ef3b.png)

產生5為大小固定亂數

![image](https://user-images.githubusercontent.com/79733353/197473691-9524c3ea-87db-4692-8d70-dddd388a420c.png)

![image](https://user-images.githubusercontent.com/79733353/197474187-939ac522-9fd8-4512-8232-c75ac4429682.png)

![image](https://user-images.githubusercontent.com/79733353/197474986-f081336e-797b-4a97-82c8-cfae7c0a94c7.png)

![image](https://user-images.githubusercontent.com/79733353/197476828-4b246e81-d86f-44ae-8a2b-8d90b563f6f6.png)

![image](https://user-images.githubusercontent.com/79733353/197476857-f928385b-bd76-4ead-8496-43c6dc2febfb.png)

![image](https://user-images.githubusercontent.com/79733353/197477907-6090960e-19ed-4af6-b1df-4d1b106d337b.png)

![image](https://user-images.githubusercontent.com/79733353/197479525-74c2f00c-d15a-4a50-b86c-c8a1d24e40b1.png)

# 第10周

三台虛擬機
分別是7-1 7-2 7-3
```
centos7 (ip addr add 192.168.1.1/24 brd + dev ens33)
```

7-1
![image](https://user-images.githubusercontent.com/79733353/200243957-4a94a3cf-e8e5-4531-bf18-740181a1130a.png)

7-2

![image](https://user-images.githubusercontent.com/79733353/200244564-435f851c-42a4-448d-83f4-c04824434792.png)

7-3

![image](https://user-images.githubusercontent.com/79733353/200244681-5083a78f-d3ed-46a6-abdb-28f7f7c175c8.png)

7-2

![image](https://user-images.githubusercontent.com/79733353/200244815-71684632-ea0f-448e-a8f6-078633d4a40d.png)

![image](https://user-images.githubusercontent.com/79733353/200245079-3d444cc5-540a-45be-a050-7dc8691d02aa.png)

![image](https://user-images.githubusercontent.com/79733353/200245158-feea74c9-5124-41ea-9b8c-44e5c639e243.png)


# 第11周

systemctl status network


![image](https://user-images.githubusercontent.com/79733353/201595615-9e7e9e84-c335-47f8-aac3-88af3de64efd.png)

![image](https://user-images.githubusercontent.com/79733353/201595640-149ad6ca-9ab4-41b4-80ae-d5f48bc9c319.png)

![image](https://user-images.githubusercontent.com/79733353/201595691-e1ca2870-cb9c-459a-863e-990e09728b02.png)

![image](https://user-images.githubusercontent.com/79733353/201595723-e658e896-a326-409a-8d2c-aa1dd0fa8391.png)

![image](https://user-images.githubusercontent.com/79733353/201595760-00de7071-f229-469f-a68f-d3898f34ae5d.png)

![image](https://user-images.githubusercontent.com/79733353/201606516-7c2bfdd0-d131-457c-a4e7-f7376f6980dd.png)

[https://www.lijyyh.com/2011/11/0-balance-rr-l-round-robin-salve-salve.html](https://www.lijyyh.com/2011/11/0-balance-rr-l-round-robin-salve-salve.html)

### 第11周

![image](https://user-images.githubusercontent.com/79733353/202985821-9a6f6701-030b-4cb2-bb5d-c5d7da320636.png)

![image](https://user-images.githubusercontent.com/79733353/202985862-4c026edd-226e-4b1a-9055-88a40bb815d4.png)

![image](https://user-images.githubusercontent.com/79733353/202985944-6de43a7b-5a72-45bf-adc7-d23844b605e3.png)

![image](https://user-images.githubusercontent.com/79733353/202986388-c8e5d932-071c-4b1b-83f3-f672da8f2bdf.png)

[https://blog.gtwang.org/linux/linux-create-systemd-service-unit-for-python-echo-server-tutorial-examples/](https://blog.gtwang.org/linux/linux-create-systemd-service-unit-for-python-echo-server-tutorial-examples/)


第12周

[https://lab.twidc.net/lamplinuxapachemysql-php-centos7/](https://lab.twidc.net/lamplinuxapachemysql-php-centos7/)

![image](https://user-images.githubusercontent.com/79733353/204687747-d42b74ef-491a-4f46-9d4e-9c8e5f5d7209.png)

![image](https://user-images.githubusercontent.com/79733353/204687760-65469f84-e7d5-47ff-8fe3-089a4b38c4b8.png)

![image](https://user-images.githubusercontent.com/79733353/204687784-c36f29cf-6ccb-4761-abc5-918c1bb91465.png)

![image](https://user-images.githubusercontent.com/79733353/204688011-1319ea2c-fbe5-43dc-8d38-da62e1ad8a52.png)

[https://clay-atlas.com/blog/2019/11/21/sql-table-create-insert-update-remove-delete/](https://clay-atlas.com/blog/2019/11/21/sql-table-create-insert-update-remove-delete/)


![image](https://user-images.githubusercontent.com/79733353/204688400-0373b7a0-a40d-498c-bb07-e4b49b786177.png)

## 第13周

![image](https://user-images.githubusercontent.com/79733353/206062410-2040d990-750c-4e9a-af45-a03995e6f954.png)

![image](https://user-images.githubusercontent.com/79733353/206062773-d7611ec4-3bdc-46a7-b2d4-372a44893133.png)

![image](https://user-images.githubusercontent.com/79733353/206062856-3bbc2b58-d596-4cbf-a9a1-ab813e473811.png)

![image](https://user-images.githubusercontent.com/79733353/206062904-b63d043c-320e-4c1b-9a13-89d8cbb31cf9.png)

![image](https://user-images.githubusercontent.com/79733353/206063446-8ccab42f-2d20-4178-8e8f-465aef82bea7.png)

![image](https://user-images.githubusercontent.com/79733353/206063495-a0a45126-3bff-4efd-a6ba-8c94f2448d24.png)

![image](https://user-images.githubusercontent.com/79733353/206063535-c97163da-44d6-46d8-a965-2737f4f92d71.png)

![image](https://user-images.githubusercontent.com/79733353/206063561-3ed0624d-2e9d-4a39-b60f-355662d6efcb.png)














