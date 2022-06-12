# 第一周
## 使用教科書
https://www.books.com.tw/products/00107安裝VirtuaBoxirtuaBox
## 安裝VirtualBox
![photo_2022-05-31_12-23-24](https://user-images.githubusercontent.com/79679538/171092489-8f1ca13c-ca15-4726-85aa-108497420165.jpg)

![photo_2022-05-31_12-27-40](https://user-images.githubusercontent.com/79679538/171092826-1334d36a-43c3-40ef-8cb3-75a20eb098f4.jpg)
## CentOS 7 Linux系統安裝

```網站教學```

https://blog.gtwang.org/linux/centos-7-installation-tutorial/

CentOS Linux 是源自於 Red Hat Enterprise Linux（RHEL）的 Linux 發行版，它與 RHEL 有相同的原始碼來源，對於要求高度穩定性的伺服器而言，可以使用 CentOS 來替代商業版的 Red Hat Enterprise Linux。

CentOS 與 RHEL 的主要差異在於 CentOS 不包含封閉原始碼的軟體，並且將不能自由使用的商標移除，除此之外兩者非常接近，都可以使用 Fedora EPEL 來補足本身沒有收的軟體。

```安裝步驟```

```STEP1```
首先從 [CentOS 的官方網站](https://www.centos.org/)下載最新的 CentOS 7 ISO 影像檔，並燒錄成安裝光碟。


```STEP2```
使用安裝光碟開機，選擇第一個「Install CentOS 7」，如果想要先檢查光碟有無損壞，可以選擇第二個「Test this media & install CentOS 7」。

![image](https://user-images.githubusercontent.com/79679538/173212659-0a88c2e6-0abc-4e36-9a87-1d1aaedac4f3.png)

```STEP3```
選擇安裝用的語言。

![image](https://user-images.githubusercontent.com/79679538/173212651-ca5e3d4e-f2c6-4841-8293-d44eaa9915a9.png)

```STEP4```
接著調整各種設定，使用滑鼠點選即可進入調整。

![image](https://user-images.githubusercontent.com/79679538/173212636-f19bf162-c807-4a05-be80-8176f3889210.png)

```STEP5```
日期與時間的設定。

![image](https://user-images.githubusercontent.com/79679538/173212632-34ba51b0-265e-45f8-9dcb-e4daf3a30b48.png)

```STEP6```
鍵盤配置的設定，右方可以進行測試。

![image](https://user-images.githubusercontent.com/79679538/173212629-9b181f0a-173c-4bda-9f33-ab83986f00a0.png)

```STEP7```
安全性的相關設定。

![image](https://user-images.githubusercontent.com/79679538/173212625-6f896426-7b6b-49c4-aaca-1d3e6bf9da61.png)

```STEP8```
安裝來源的設定。

![image](https://user-images.githubusercontent.com/79679538/173212622-adbb8d3c-c9ce-4bee-83f6-e85d8d13afda.png)

```STEP9```
軟體選擇的設定，左邊的選單可以選擇安裝類型，右方則是細部的選項。

![image](https://user-images.githubusercontent.com/79679538/173212620-5391e571-fd1b-48e1-9da1-016715907c31.png)

```STEP10```
安裝目的地的設定，設定要安裝的硬碟。

![image](https://user-images.githubusercontent.com/79679538/173212616-16f027a8-c12a-4fbc-925d-676fb1c85c48.png)

```STEP11```
Kdump 的設定。

![image](https://user-images.githubusercontent.com/79679538/173212614-a4d8b8b3-5e98-4f8f-a391-e7e7f7566e87.png)

```STEP12```
網路與主機名稱的設定。

![image](https://user-images.githubusercontent.com/79679538/173212611-8544194a-1761-451c-929b-dd2331258b98.png)

```STEP13```
所有的設定都調整好之後，就可以點選「開始安裝」。
```STEP14```
進行安裝的同時，要設定 root 密碼，並建立帳戶。
```STEP15```
這是設定 root 密碼的畫面。

![image](https://user-images.githubusercontent.com/79679538/173212605-b78e81a4-5cfa-4651-a457-907093bf8a79.png)

```STEP16```
這是建立使用者的畫面。

![image](https://user-images.githubusercontent.com/79679538/173212602-ff834e93-ec28-4240-b543-4149cd9b44bd.png)

```STEP17```
root 密碼與使用者帳號都建立好之後，就等待至安裝過程結束。

![image](https://user-images.githubusercontent.com/79679538/173212600-831218b7-f53b-4411-9a1a-b99c2fc61398.png)

```STEP18```
安裝完成後，點選「重新開機」。
```STEP19```
進入開機選單，選擇第一個 CentOS Linux 選項。

![image](https://user-images.githubusercontent.com/79679538/173212586-8a7fb14f-f681-49aa-874a-89898a08ee40.png)

```STEP20```
CentOS 安裝完成第一次開機的時候，會出現 License information (License not accepted) 這樣的訊息：

![image](https://user-images.githubusercontent.com/79679538/173212572-bcade864-99cb-46ee-b1d5-cbdcdba9bfb3.png)


首先請輸入 1，按下 Enter 鍵。

STEP 21
```STEP21```
接著會出現 License information，接著輸入 2（I accept the license agreement），然後按下 Enter 鍵。

![image](https://user-images.githubusercontent.com/79679538/173212561-dda77df2-4a24-4f0e-ab43-2ad49be5b477.png)

```STEP22```
接著輸入 c，然後按下 Enter 鍵。

![image](https://user-images.githubusercontent.com/79679538/173212566-84ab25f7-f0dc-48a0-868b-fc4c24678424.png)

```STEP23```
再輸入一次 c，然後按下 Enter 鍵，這樣就會繼續開機的程序了。

![image](https://user-images.githubusercontent.com/79679538/173212553-1c565b29-f84e-456e-b5e4-c356ae00152e.png)

```STEP24```
開機完成後，進入登入畫面，輸入剛剛設定的帳號與密碼登入系統。

![image](https://user-images.githubusercontent.com/79679538/173212549-e54e598d-b5df-4fdc-88fa-760751c34221.png)

```STEP25```
登入之後，就可以看到 CentOS 7 的桌面環境。

![image](https://user-images.githubusercontent.com/79679538/173212546-88b05021-ab59-4d45-b514-9bd1793d64a6.png)

```STEP26```
剛裝好的 Linux 系統記得要先更新一下，確保所有的系統套件保持最新的狀態。

![image](https://user-images.githubusercontent.com/79679538/173212538-64e550ba-f946-48aa-afac-0cdf896e706b.png)



```linux介面```

![photo_2022-05-31_12-30-53](https://user-images.githubusercontent.com/79679538/171093190-05cbabaa-6ff6-4474-9a8c-cbe9ad44e078.jpg)

