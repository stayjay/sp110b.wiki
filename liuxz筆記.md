資工二110910507王證傑

下載CentOS linux image[http://ftp.ksu.edu.tw/pub/CentOS/7.9.2009/isos/x86_64/CentOS-7-x86_64-DVD-2009.iso](http://ftp.ksu.edu.tw/pub/CentOS/7.9.2009/isos/x86_64/CentOS-7-x86_64-DVD-2009.iso)

書本訂購網址[https://www.books.com.tw/products/0010755095](https://www.books.com.tw/products/0010755095)

## 安裝虛擬機

安裝虛擬機[https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

再把CentOS 7套入VirtualBox

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-08-35.jpg)

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-07-50.jpg)



104.04.15 VirtualBox問題排除(一) FATAL：Could not read from the boot medium！System halted‧[https://aben20807.blogspot.com/2015/04/1040415-virtualbox-fatalcould-not-read.html?m=1%E5%8F%83%E8%80%83%E4%B8%80%E4%B8%8B](https://aben20807.blogspot.com/2015/04/1040415-virtualbox-fatalcould-not-read.html?m=1%E5%8F%83%E8%80%83%E4%B8%80%E4%B8%8B)


安裝步驟網址[https://blog.gtwang.org/linux/centos-7-installation-tutorial/](https://blog.gtwang.org/linux/centos-7-installation-tutorial/)

```
clear 清除螢幕

systemctl status firewalld查看防火牆

systemctl stop firewalld關閉防火牆

su超級使用者

systemctl disable firewalld下次開機不要啟動防火牆

getenforce 
如果不是Disabled

gedit /etc/selinux/config

切換成su

exit 登出

gedit test

ls

關掉防火牆

su

yum install httpd
下載

systemctl start httpd

systemctl  status httpd

成功繼續下去

su

ls

cat顯示檔案內容
```
## [虛擬機網絡模型詳解](https://segmentfault.com/a/1190000018641361)

* 橋接（Bridge Adapter）
* NAT
* 主機（Host-only Adapter）
* 內部網絡（Internal）

ifconfig 兩台虛擬機

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-18-11.jpg)

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-18-16.jpg)

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-18-21.jpg)

遠端桌面連線

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-18-30.jpg)

```
uname -r查看版本
uname -a更多核心資訊
ls vmlinuz*任意vmlinuz開頭的
＊任意的字
echo $SSHELL系統環境變量
echo $USER 使用者
echo $PWD路徑位置
cd ~ 切換為最原本的
cd -切換到上個路徑
yum install httpd 安裝軟體（額外

centos
passwd 重設密碼
```

安裝winSCP[https://winscp.net/eng/download.php](https://winscp.net/eng/download.php)

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-26-38.jpg)

測試您的 IPv6 連線[https://test-ipv6.com/index.html.zh_TW](https://test-ipv6.com/index.html.zh_TW)

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-26-27.jpg)

使用puTTy

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-26-31.jpg)

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-26-42.jpg)

```
ifconfig en0s3 0清除en0s3 所有網路設定

route －n查看路由表
route print 查看路由表（win


ifconfig enp0s3 hw ether ……改變網路卡卡號
history尋找以前的指令
！數字    執行


hostnamect1 set－hostname 名字 修改名字
```
【centos7】如何重置root密碼
[https://autumncher.pixnet.net/blog/post/462809249-%E3%80%90centos7%E3%80%91%E5%A6%82%E4%BD%95%E9%87%8D%E7%BD%AEroot%E5%AF%86%E7%A2%BC-(how-to-recover-root-pas](https://autumncher.pixnet.net/blog/post/462809249-%E3%80%90centos7%E3%80%91%E5%A6%82%E4%BD%95%E9%87%8D%E7%BD%AEroot%E5%AF%86%E7%A2%BC-(how-to-recover-root-pas)

鳥哥的首頁[https://linux.vbird.org/](https://linux.vbird.org/)

```
nmap -A  ip 掃描

host name 知道所在機器

pwd 知道路徑

echo $PWD知道系統路徑

超級使用者和一般的路徑不同

cd ~ :change to home directory 回到使用者

w 目前有誰在系統上
head -n1取上面第一筆資料
add user 名字   新增超級使用者

```

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-38-46.jpg)

### 密码学01[https://www.bilibili.com/video/BV1cS4y1P7Ry?p=1&share_medium=android_i&share_plat=android&share_source=COPY&share_tag=s_i&timestamp=1649317063&unique_k=KGFRe0Y](https://www.bilibili.com/video/BV1cS4y1P7Ry?p=1&share_medium=android_i&share_plat=android&share_source=COPY&share_tag=s_i&timestamp=1649317063&unique_k=KGFRe0Y)


### [Linux 中用戶切換：su 和 su- 的使用 環境變量詳解](https://registerboy.pixnet.net/blog/post/30355556)
```
常見的環境變量：
PATH 系統路徑
HOME 系統根目錄
HISTSIZE 保存歷史命令記錄的條數
LOGNAME 當前用戶的登陸名
HOSTNAME 主機的名稱，若應用程序要用到主機名的話，通常是從這個變量中獲取的
SHELL 當前用戶用的哪種shell
LANG/LANGUGE語言相關的環境變量，使用多種語言的用戶可以修改此環境變量
MAIL 當前用戶的郵件存放目錄
```
### [RHEL / CentOS 7 編譯核心](https://www.ltsplus.com/linux/rhel-centos-7-compile-kernel)

硬連結 符號連結

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-44-32.jpg)

### [Unix/Linux 的 find 指令使用教學、技巧與範例整理](https://blog.gtwang.org/linux/unix-linux-find-command-examples/)

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-46-18.jpg)

### access: 有讀取  modify:修改內容  change:修改內容或修改權限

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-47-44.jpg)

### [grep 指令用法教學及範例](https://dotblogs.com.tw/xerion30476/2021/05/21/Linux)

通配符(wildcard):是用來匹配檔案名稱的  正則表達室友來表達檔案內容的 (regular expression)

通配符规则：
```
 *   代表任意字符(0到多个)
？  代表一个字符
[ ]  中间为字符组合，仅匹配其中任一一个字符
```

### [通配符示例](https://support.microsoft.com/zh-cn/office/%E9%80%9A%E9%85%8D%E7%AC%A6%E7%A4%BA%E4%BE%8B-939e153f-bd30-47e4-a763-61897c87b3f4)

### [簡明 Vim 文字編輯器操作入門教學](https://blog.techbridge.cc/2020/04/06/how-to-use-vim-as-an-editor-tutorial/)

命令模式為一開始進入 vim 的預設模式，在任何模式下鍵盤輸入 Esc 會回到這個預設模式中。若要切換到其他模式則使用鍵盤輸入：

* i：切換到插入模式，可以輸入字串文字內容。
* :：切換到底線命令模式，可以在最底一行輸入操作指令。
* v：切換到視覺模式，可以使用滑鼠游標選擇文字，方便閱讀和強調。
* x：刪除游標所在字元

常用其他指令：

* Enter：換行
* Back Space：刪除游標前一個字元
* Del：刪除游標後一個字元
* 方向鍵：在文檔中移動游標
* Page Up/Page Down：上/下翻頁

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-52-54.jpg)

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-53-51.jpg)

[linux-mount-exfat-硬碟](https://helloworld.pixnet.net/blog/post/47458574-centos-linux-mount-exfat-%E6%A0%BC%E5%BC%8F%E7%A1%AC%E7%A2%9F)

![失敗](https://github.com/stayjay/sp110b/blob/master/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-06-13%20115705.png)

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-58-47.jpg)

![失敗](https://github.com/stayjay/sp110b/blob/master/photo_2022-06-13_11-58-51.jpg)

### Kali Linux實戰篇：使用John the Ripper破解密碼[https://kknews.cc/code/3vpeby3.html](https://kknews.cc/code/3vpeby3.html)

破解Linux用戶密碼需要使用到兩個文件（包含用戶的信息和密碼hash值）：
```html
/etc/passwd
/etc/shadow
```
創建一個測試用戶-我們就來破解這個用戶密碼

添加一個用戶test，並把密碼設置為password。

創建新用戶test：
```html
# useradd -m test -G sudo -s /bin/bash
```
設置test的密碼：
```html
# passwd test
```
使用unshadow命令組合/etc/passwd和/etc/shadow
```html
# cd 
# unshadow /etc/passwd /etc/shadow > test_passwd
```

### [Bourne shell 內建指令的清單](https://www.ibm.com/docs/zh-tw/aix/7.1?topic=shell-list-bourne-built-in-commands)


項目 | 說明
-- | --
: | 傳回零結束值。
. | 從檔案參數讀取和執行指令，然後再傳回。
break | 自含括的 for、while 或 until 指令迴圈跳出（如果有的話）。
cd | 將現行目錄變更至指定的目錄。
continue | 回復含括的 for、while 或 until 指令迴圈的下一個疊代。
echo | 將字元字串寫入標準輸出。
eval | 讀取引數作為 shell 的輸入，然後執行結果指令。
exec | 執行 Argument 參數所指定的指令，而非此 shell 所指定的指令，但不建立新的處理程序。
exit | 結束由 n 參數來指定結束狀態的 shell。
export | 標記名稱以便自動匯出至後續執行指令的環境。
hash | 尋找和記住指定的指令，其搜尋路徑中的位置。
pwd | 顯示現行目錄。
read | 從標準輸入讀取一行。
readonly | 將 Name 參數所指定的名稱標示為唯讀。
return | 使函數結束，並傳回指定的傳回值。
set | 控制各不同參數在標準輸出的顯示。
shift | 將指令行引數向左移位。
test | 評估條件表示式。
times | 顯示執行 shell 之處理程序的使用者和系統累計次數。
trap | 當 shell 收到指定的信號時，執行指定的指令。
type | 解譯 shell 會以何種方式將指定的名稱解譯為指令名稱。
ulimit | 顯示或調整配置的 shell 資源。
umask | 決定檔案的許可權。
unset | 移除指定的名稱所對應的變數或函數。
wait | 等待指定的子程序結束，或報告它的終止狀態。

### [Linux pstree 以樹狀圖顯示行程相關性指令教學](https://blog.gtwang.org/linux/linux-pstree-command-tutorial/)

pstree 指令基本用法
直接執行 pstree 不加任何參數的話，就會以樹狀圖顯示整個系統上每個行程之間的從屬關係

顯示指令參數
如果要顯示每個行程指令的完整參數，可以加上 -a 參數

顯示行程 ID（PID）
若要顯示每個行程的 ID（PID），可以加上 -p 參數

以 PID 排序
pstree 的輸出預設會以行程的名稱來排序，若要以 PID 來排序，可以加上 -n 參數，而通常在這種狀況下，我們也會同時加上 -p 參數，顯示行程的 PID

顯示特定使用者行程
若只想看某個特定使用者所執行的程式時，可以在 pstree 的參數中直接指定使用者的帳號名稱，這樣就會只顯示屬於該使用者的行程

### [CentOS Linux 7 以 firewalld 指令設定防火牆規則教學](https://blog.gtwang.org/linux/centos-7-firewalld-command-setup-tutorial/)

傳統的 iptables 在每次修改防火牆時都要清除舊規則，重新套用一次新規則，使用上不是很方便，而新的 firewalld 以區域（zone）的方式管理規則，並使用動態的方式執行，修改規則後可立即生效，也不需要重新啟動系統的服務（service 或 daemon），所以後來的 RHEL、CentOS 與 Fedora 都改用 firewalld 了。
iptables 與 firewalld 兩個防火牆管理系統只能選用其中一種，不可以同時開啟，否則會有問題。

