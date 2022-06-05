## isten(2) — Linux manual page

NAME         [頂部](https://man7.org/linux/man-pages/man2/listen.2.html#top_of_page)
       監聽 - 監聽套接字上的連接
概要         [頂部](https://man7.org/linux/man-pages/man2/listen.2.html#top_of_page)
       #include <sys/socket.h> 

       int listen(int sockfd , int backlog );
描述         [頂部](https://man7.org/linux/man-pages/man2/listen.2.html#top_of_page)
       listen () 將sockfd引用的套接字標記為被動
       套接字，即將使用[accept(2)](https://man7.org/linux/man-pages/man2/accept.2.html)接受傳入
       連接請求的套接字。
       sockfd參數是一個文件描述符，它引用SOCK_STREAM或SOCK_SEQPACKET類型
       的套接字。backlog參數定義了sockfd
       的掛起連接隊列可以增長到
       的最大長度。如果
       隊列已滿時連接請求到達，客戶端可能會
       收到錯誤指示

ECONNREFUSED或者，如果
       底層協議支持重新傳輸，則可以
       忽略該請求，以便稍後重新嘗試連接成功。
返回值         [頂部](https://man7.org/linux/man-pages/man2/listen.2.html#top_of_page)
       成功時，返回零。出錯時返回 -1，並
       [設置 errno](https://man7.org/linux/man-pages/man3/errno.3.html)以指示錯誤。
錯誤         [頂部](https://man7.org/linux/man-pages/man2/listen.2.html#top_of_page)
       EADDRINUSE
              另一個套接字已經在監聽同一個端口。EADDRINUSE 
              （Internet 域套接字）sockfd引用的套接字
              以前沒有綁定到地址，並且在
              嘗試將其綁定到臨時端口時，
              確定臨時端口
              範圍內的所有端口號當前都在使用中。請參閱[ip(7)中](https://man7.org/linux/man-pages/man7/ip.7.html)/proc/sys/net/ipv4/ip_local_port_range的討論。EBADF  參數sockfd不是有效的文件描述符。ENOTSOCK
              文件描述符sockfd

       
              

       

       不是指套接字。EOPNOTSUPP
              套接字不是支持listen ()
              操作的類型。

       
符合         [頂部](https://man7.org/linux/man-pages/man2/listen.2.html#top_of_page)
       POSIX.1-2001、POSIX.1-2008、4.4BSD（listen ()最早出現在
       4.2BSD）。
註釋         [頂部](https://man7.org/linux/man-pages/man2/listen.2.html#top_of_page)
       要接受連接，執行以下步驟：

           1. 使用[socket(2)](https://man7.org/linux/man-pages/man2/socket.2.html)創建一個套接字。

           2. 使用[bind(2)](https://man7.org/linux/man-pages/man2/bind.2.html)將套接字綁定到本地地址，以便
               其他套接字可以被[connect(2)](https://man7.org/linux/man-pages/man2/connect.2.html)編輯到它。

           3. 接受傳入連接的意願和傳入連接的隊列
               限制由listen () 指定。[4. 使用accept(2) 接受](https://man7.org/linux/man-pages/man2/accept.2.html)
           連接。TCP 套接字上backlog參數
       的行為在
       Linux 2.2 中發生了變化。現在它指定隊列長度
               

完全
       建立的等待被接受的套接字，而不是
       不完整的連接請求的數量。
       可以使用/proc/sys/net/ipv4/tcp_max_syn_backlog設置不完整套接字隊列的最大長度。當 syncookies 被
       啟用時，沒有邏輯上的最大長度並且這個設置被
       忽略。有關詳細信息，請參閱[tcp(7)](https://man7.org/linux/man-pages/man7/tcp.7.html)。
       如果backlog參數大於
       /proc/sys/net/core/somaxconn中的值，那麼它會默默地限制為該
       值。從 Linux 5.4 開始，此文件中的默認值為 4096；在
       

       較早的內核，默認值為 128。在
       2.4.25 之前的內核中，此限制是硬編碼值SOMAXCONN，
       值為 128。
示例         [頂部](https://man7.org/linux/man-pages/man2/listen.2.html#top_of_page)
       見[綁定（2）](https://man7.org/linux/man-pages/man2/bind.2.html)。
參見         [頂部](https://man7.org/linux/man-pages/man2/listen.2.html#top_of_page)
       [接受（2）](https://man7.org/linux/man-pages/man2/accept.2.html)，[綁定（2）](https://man7.org/linux/man-pages/man2/bind.2.html)，[連接（2）](https://man7.org/linux/man-pages/man2/connect.2.html)，[套接字（2）](https://man7.org/linux/man-pages/man2/socket.2.html)，[套接字（7）](https://man7.org/linux/man-pages/man7/socket.7.html)
COLOPHON         [上衣](https://man7.org/linux/man-pages/man2/listen.2.html#top_of_page)
       此頁面是 Linux手冊頁項目 5.13 版的一部分。
       可以在https://www.kernel.org/doc/man-pages/找到
       項目的描述、有關報告錯誤的信息以及此頁面的最新版本。Linux 2021-03-22 聽聽(2)

## epoll
epoll是[Linux](https://zh.wikipedia.org/wiki/Linux)核心的可擴展I/O事件通知機制[[1]](https://zh.wikipedia.org/zh-tw/Epoll#cite_note-1)。於Linux 2.5.44首度登場，它設計目的旨在取代既有[POSIX](https://zh.wikipedia.org/wiki/POSIX) [select(2)](https://zh.wikipedia.org/wiki/Select_(Unix))與poll(2)[系統函式](https://zh.wikipedia.org/wiki/%E7%B3%BB%E7%BB%9F%E8%B0%83%E7%94%A8)，讓需要大量操作[檔案描述子](https://zh.wikipedia.org/wiki/%E6%AA%94%E6%A1%88%E6%8F%8F%E8%BF%B0%E5%AD%90)的程式得以發揮更優異的效能（舉例來說：舊有的系統函式所花費的時間複雜度為O(n)，epoll的時間複雜度O(log n)）。epoll 實現的功能與 poll 類似，都是監聽多個檔案描述子上的事件。

epoll與[FreeBSD](https://zh.wikipedia.org/wiki/FreeBSD)的[kqueue](https://zh.wikipedia.org/wiki/Kqueue)類似，底層都是由可組態的作業系統核心物件建構而成，並以檔案描述子(file descriptor)的形式呈現於[使用者空間](https://zh.wikipedia.org/wiki/%E4%BD%BF%E7%94%A8%E8%80%85%E7%A9%BA%E9%96%93)。epoll 通過使用[紅黑樹](https://zh.wikipedia.org/wiki/%E7%BA%A2%E9%BB%91%E6%A0%91)(RB-tree)搜尋被監視的檔案描述子(file descriptor)。

在 epoll 實例上註冊事件時，epoll 會將該事件添加到 epoll 實例的紅黑樹上並註冊一個回呼函式，當事件發生時會將事件添加到就緒連結串列中。
```html
int epoll_create(int size);
```
在核心中建立epoll實例並返回一個epoll檔案描述子。 在最初的實現中，呼叫者通過 size 參數告知核心需要監聽的檔案描述子數量。如果監聽的檔案描述子數量超過 size, 則核心會自動擴容。而現在 size 已經沒有這種語意了，但是呼叫者呼叫時 size 依然必須大於 0，以保證後向相容性。
```html
int epoll_ctl(int epfd, int op, int fd, struct epoll_event *event);
```
向 epfd 對應的核心epoll 實例添加、修改或刪除對 fd 上事件 event 的監聽。op 可以為 EPOLL_CTL_ADD, EPOLL_CTL_MOD, EPOLL_CTL_DEL 分別對應的是添加新的事件，修改檔案描述子上監聽的事件類型，從實例上刪除一個事件。如果 event 的 events 屬性設定了 EPOLLET flag，那麼監聽該事件的方式是邊緣觸發。
```html
int epoll_wait(int epfd, struct epoll_event *events, int maxevents, int timeout);
```
當 timeout 為 0 時，epoll_wait 永遠會立即返回。而 timeout 為 -1 時，epoll_wait 會一直阻塞直到任一已註冊的事件變為就緒。當 timeout 為一正整數時，epoll 會阻塞直到計時 timeout 毫秒終了或已註冊的事件變為就緒。因為核心排程延遲，阻塞的時間可能會略微超過 timeout 毫秒。

## 高效 Web 伺服器開發

TCP 伺服器的實作挑戰
一般來說，TCP 伺服器的流程是先 [listen](http://man7.org/linux/man-pages/man2/listen.2.html) 於某個 port，呼叫 [accept](http://man7.org/linux/man-pages/man2/accept.2.html) 等待客戶端的連線，等客戶端連線後會返回一個 fd (file descriptor)，自指定 fd 進行 [read](http://man7.org/linux/man-pages/man2/read.2.html)，以 TCP echo 來說，對應的處置方式即 [write](http://man7.org/linux/man-pages/man2/read.2.html) 同樣的資料到該 fd，然後重新 [accept](http://man7.org/linux/man-pages/man2/accept.2.html)，關鍵程式碼如下:
```html
    /* Enter an infinite loop to respond to client requests */
    while (1) {
        /* Wait for a connection, then accept() it */
        if ((conn_s = accept(list_s, NULL, NULL)) < 0) exit(EXIT_FAILURE);

        /* Retrieve an input line from the connected socket */
        for (size_t n = 1; n < MAX_LINE - 1; n++) {
            ssize_t rc;
            char c;
            if ((rc = read(conn_s, &c, 1)) == 1) {
                *buffer++ = c;
                if (c == '\n') break;
            } else if (rc == 0) break;
            else {
                if (errno == EINTR) continue;
                break;
            }
        }
        *buffer = 0;

        /* simply write it back to the same socket */
        size_t nleft = strlen(buffer);
        while (nleft > 0) {
            ssize_t nwritten;
            if ((nwritten = write(conn_s, buffer, nleft)) <= 0) {
                if (errno == EINTR) nwritten = 0;
                break;
            }
            nleft -= nwritten;
            buffer += nwritten;
        }

        /*  Close the connected socket  */
        if (close(conn_s) < 0) exit(EXIT_FAILURE);
    }
```
完整程式碼可見 [echoserv](http://www.paulgriffiths.net/program/c/srcs/echoservsrc.html)

理解這個 echo 伺服器後，即可在其上擴展為 web 伺服器 —— HTTP 建構於 TCP 之上，會有通訊協定的解析和處理。[CS:APP](https://hackmd.io/@sysprog/CSAPP) 提供 [tiny.c](http://csapp.cs.cmu.edu/public/ics2/code/netp/tiny/tiny.c) 來服務靜態和動態內容，儘管效益不彰，但已達到教學的目的。雖然這個程式能正常工作，但它無法勝任廣泛的應用，原因是伺服器在處理一個客戶端請求時，無法受理別的客戶端請求，也就是說，這個程式無法同時滿足兩個想獲得 echo 服務的使用者，這自然是極大的限制。

其中一項改進的解決方案：[accept](http://man7.org/linux/man-pages/man2/accept.2.html) 之後再進行 [fork](http://man7.org/linux/man-pages/man2/fork.2.html)，父行程 (parent process) 繼續 [accept](http://man7.org/linux/man-pages/man2/accept.2.html)，子行程 (child process) 則處理該 fd，對應的程式碼如下:
```html
int guard(int n, char *err) {
    if (n == -1) { perror(err); exit(1); }
    return n;
}

int main(void) {
    int listen_fd = guard(socket(PF_INET, SOCK_STREAM, 0),
                          "Could not create TCP socket");
    guard(listen(listen_fd, 100), "Could not listen on TCP socket");

    struct sockaddr_in listen_addr;
    socklen_t addr_len = sizeof(listen_addr);
    guard(getsockname(listen_fd, (struct sockaddr *) &listen_addr, &addr_len),
          "Could not get socket name");

    for (;;) {
        int conn_fd = accept(listen_fd, NULL, NULL);
        if (guard(fork(), "Could not fork") == 0) {
            char buf[100];

            for (;;) {
                ssize_t nreceived = guard(recv(conn_fd, buf, sizeof(buf), 0),
                                          "Could not recv on TCP connection");
                if (nreceived == 0) {
                    guard(shutdown(conn_fd, SHUT_WR),
                          "Could not shutdown TCP connection");
                    guard(close(conn_fd),
                          "Could not close TCP connection");
                    exit(0);
                }
                guard(send(conn_fd, buf, nreceived, 0),
                      "Could not send to TCP connection");
            }
        } else {
            /* Child takes over connection; close it in parent */
            close(conn_fd);
        }
    }
    return 0;
}
```
[完整程式碼](https://jameshfisher.com/2017/02/25/tcp-server-fork/)

乍看這個程式解決上述只能服務單一客戶端請求的問題，但基於以下幾個因素，仍無法滿足效能需求:

每個網路連線都涉及 [fork](http://man7.org/linux/man-pages/man2/fork.2.html)，開銷大：定址空間是 copy-on-write (CoW)，因此初期開銷不大，但仍有複製父行程 page table 的操作，而執行緒卻可分享同一個 page table。
行程間的排程器承受的壓力大：考慮到系統因大量連線而有成千上萬個行程，排程器勢必要耗費時間於挑選出下一個欲執行的行程，及進行 context switch，整體開銷可觀，可參見《[A Design Framework for Highly Concurrent Systems](https://people.eecs.berkeley.edu/~culler/papers/events.pdf)》的分析。
在負載沈重的狀況下，行程易於消耗大量的記憶體資源：每個網路連線對應一個獨立的定址空間，即使在執行緒的狀況下，每個連線也會佔用資源。此外，[fork](http://man7.org/linux/man-pages/man2/fork.2.html) 後 parent-child 行程之間需要 IPC，這也是成本。
改用執行緒雖可克服 [fork](http://man7.org/linux/man-pages/man2/fork.2.html) 開銷的問題，但排程器和記憶體開銷仍無法解決。單純行程和執行緒的模型在本質相似，被歸類於 process-per-connection model，無法滿足高並行 (concurrency) 需求。

可引入 [thread pool](https://en.wikipedia.org/wiki/Thread_pool)：事先建立數量固定的執行緒，依據需求分配任務到這些執行緒，免去 TCP 伺服器在服務客戶端請求時，需要重新建立執行緒的疑慮。引入 [thread pool](https://en.wikipedia.org/wiki/Thread_pool) 後，TCP 伺服器的基本架構是，主要的循環 (main loop) 用 [accept](http://man7.org/linux/man-pages/man2/accept.2.html) 網路連線，之後將該連線分配給 [thread pool](https://en.wikipedia.org/wiki/Thread_pool) 的某個執行緒，處理後這個執行緒又可處理別的網路連線。

輪詢 poll 浪費時間

为了避免CPU空转，可以引进了一个代理（一开始有一位叫做select的代理，后来又有一位叫做poll的代理，不过两者的本质是一样的）。这个代理比较厉害，可以同时观察许多流的I/O事件，在空闲的时候，会把当前线程阻塞掉，当有一个或多个流有I/O事件时，就从阻塞态中醒来，于是我们的程序就会轮询一遍所有的流（于是我们可以把“忙”字去掉了）。

epoll可以理解为event poll，不同于忙轮询和无差别轮询，epoll之会把哪个流发生了怎样的I/O事件通知我们。此时我们对这些流的操作都是有意义的。（复杂度降低到了O(k)，k为产生I/O事件的流的个数，也有认为O(1)的[更新 1]）

epoll_ctl(epollfd, EPOLL_CTL_ADD, socket, EPOLLIN);//有缓冲区内有数据时epoll_wait返回

epoll_ctl(epollfd, EPOLL_CTL_DEL, socket, EPOLLOUT);//缓冲区可写入时epoll_wait返回

* https://suchprogramming.com/epoll-in-3-easy-steps/
* https://github.com/onestraw/epoll-example
* https://copyconstruct.medium.com/the-method-to-epolls-madness-d9d2d6378642 (讚)




### 參考資料

[https://man7.org/linux/man-pages/man2/listen.2.html](https://man7.org/linux/man-pages/man2/listen.2.html)
 
[https://zh.wikipedia.org/zh-tw/Epoll](https://zh.wikipedia.org/zh-tw/Epoll)

[https://hackmd.io/@sysprog/fast-web-server](https://hackmd.io/@sysprog/fast-web-server)

[https://fengmuzi2003.gitbook.io/csapp3e/](https://fengmuzi2003.gitbook.io/csapp3e/)