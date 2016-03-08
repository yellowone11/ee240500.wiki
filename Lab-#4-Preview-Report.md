# Lab 4 NFS root for embedded development
## Topic
* Network file systems (do not limited to NFS only)

## introduce the network file system

###  introduction
**1.NFS (Network File system)**

  NFS最大的功能就是可以透過網路，讓不同的機器、不同的作業系統、可以彼此分享個別的檔案 (share files)。所以，你也可以簡單的將他看做是一個檔案伺服器 (file server) 呢！這個 NFS 伺服器可以讓你的 PC 來將網路遠端的 NFS 伺服器分享的目錄，掛載到本地端的機器當中， 在本地端的機器看起來，那個遠端主機的目錄就好像是自己的一個磁碟分割槽一樣 (partition)！使用上面相當的便利！
  但NFS最大的問題在於『權限』方面， 因為在用戶端與伺服器端可能必須要具備相同的帳號才能夠存取某些目錄或檔案。  NFS 的啟動需要透過所謂的遠端程序呼叫 (RPC)來解決此問題。

**2.RPC (Remote Procedure Call)**

  因為NFS 的功能所對應的埠口才沒有固定住， 而是隨機取用一些未被使用的小於 1024 的埠口來作為傳輸之用。但如此一來又造成用戶端想要連上伺服器時的困擾，因此需要啟用 RPC  的服務。
  RPC 最主要的功能就是在指定每個 NFS 功能所對應的 port number ，並且回報給用戶端，讓用戶端可以連結到正確的埠口上去。 那 RPC 又是如何知道每個 NFS 的埠口呢？這是因為當伺服器在啟動 NFS 時會隨機取用數個埠口，並主動的向 RPC 註冊，因此 RPC 可以幫助使用者知道每個埠口對應的 NFS 功能。

### related parts of our lab

  使用 NFS 伺服器可以讓你的 PC 將網路遠端的 NFS 伺服器分享的目錄，掛載到本地端的機器當中， 在本地端的機器看起來，那個遠端主機的目錄就好像是自己的一個磁碟分割槽一樣 (partition) 使用上會便利很多。在我們的實驗中可以使用NFS將Nitrogen6X board 上的目錄掛載到PC上，使得在溝通以及操作上更加便利。



### questions about the topic or our lab
為什麼在開發NFS的時候不直接固定住每個功能所對應的埠口，這樣在使用時就無需搭配RPC功能啊？