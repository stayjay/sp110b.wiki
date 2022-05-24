## apt install sqlite dev

如何在 Ubuntu 上安裝“libsqlite3-dev”包
Ubuntu 服務器上libsqlite3-dev 的快速安裝說明。超級簡單！只需單擊“複製”按鈕即可使用內置的 APT 包管理器複製命令並粘貼到命令行終端。

請參閱下面的 SSH 命令的快速分步說明，複製/粘貼以避免拼寫錯誤或意外安裝不同的包。

第1步
```
sudo apt-get update -y
```
第2步
```
sudo apt-get install -y libsqlite3-dev
```
第 3 步
檢查系統日誌以確認沒有相關錯誤。您可以使用 ZoomAdmin 檢查日誌、管理服務器、在您的服務器上託管多個網站和應用程序等等。這些應用程序在 docker 容器中運行，要了解更多信息，
請參閱ZoomAdmin 功能以獲取功能列表和演示視頻。您可以從免費計劃開始。
逐步執行上面的命令。您只需點擊複製按鈕即可複制命令並粘貼到命令行界面。
注意： -y 標誌意味著假設是並靜默安裝，在大多數情況下不問您問題。

詳細說明：
第1步
運行 update 命令以更新軟件包存儲庫並獲取最新的軟件包信息。
```
sudo apt-get update -y
```
第2步
運行帶有 -y 標誌的 install 命令以快速安裝包和依賴項。
```
sudo apt-get install -y libsqlite3-dev
```
第 3 步
檢查系統日誌以確認沒有相關錯誤。您可以使用 ZoomAdmin 檢查日誌、管理服務器、在您的服務器上託管多個網站和應用程序等等。

專案建置工具 Make

當程式越來越多時，編譯、連結與測試的動作會變得相當繁瑣，此時就必須使用專案建置工具。GNU 的 make 是專案編譯上相當著名的典型工具，在此，我們將用 make 來學習大型專案開發所需的專案管理技巧。並且透過 make 觀察大型專案的開發過程，讓讀者得以學習到專業的系統程式開發流程。

專案編譯工具 make 是用來編譯專案的強有力工具，使用 make 工具可以有效的整合許多程式，並且進行快速的大型專案編譯動作。像是著名的 Linux 作業系統就是以 gcc 與 make 等 GNU 工具所建構出來的。因此，學習 GNU 工具更是進入 Linux 系統程式設計的捷徑。

對於初學者而言，可能會覺得 make 的語法相當怪異，然而，對於有經驗的程式設計人員而言，卻會覺得 make 專案管理工具相當方便。

## Makefile 特殊符號

```
$@ : 該規則的目標文件 (Target file)
$* : 代表 targets 所指定的檔案，但不包含副檔名
$< : 依賴文件列表中的第一個依賴文件 (Dependencies file)
$^ : 依賴文件列表中的所有依賴文件
$? : 依賴文件列表中新於目標文件的文件列表

?= 語法 : 若變數未定義，則替它指定新的值。
:= 語法 : make 會將整個 Makefile 展開後，再決定變數的值。
```
```
wsl> mkdir build
wsl> cd build
wsl> cmake ..
```

[https://github.com/ttroy50/cmake-examples](https://github.com/ttroy50/cmake-examples)


[window系統還原](https://helpcenter.trendmicro.com/zh-tw/article/tmka-06944/)

參考資料

[https://zoomadmin.com/HowToInstall/UbuntuPackage/libsqlite3-dev](https://zoomadmin.com/HowToInstall/UbuntuPackage/libsqlite3-dev)

[https://gitlab.com/ccc110/sp/-/tree/master](https://gitlab.com/ccc110/sp/-/tree/master)

[https://github.com/ttroy50/cmake-examples](https://github.com/ttroy50/cmake-examples)