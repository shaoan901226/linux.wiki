# 第十五周
## 上課截圖
![image](https://user-images.githubusercontent.com/79679538/173232802-4f56a138-d54e-4eed-9098-005c0341c160.png)

![image](https://user-images.githubusercontent.com/79679538/173232802-4f56a138-d54e-4eed-9098-005c0341c160.png)

![image](https://user-images.githubusercontent.com/79679538/173232811-a64eb46c-210f-425b-841c-31bc61c23148.png)

![image](https://user-images.githubusercontent.com/79679538/173232819-97ccaad1-a56e-4cb2-a7ee-d278f3d071bd.png)

![image](https://user-images.githubusercontent.com/79679538/173232826-e5ae6dea-b3a2-446a-97b4-cc3297b1a85c.png)

![image](https://user-images.githubusercontent.com/79679538/173233020-a2c9e6ec-dfe3-4ab9-98f8-e5c472810d8b.png)
## zombie process ; orphan process
```
殭屍行程:沒有做任何事, 只是佔著並耗用系統資源 就是 僵屍程序 (Zombie Process)
Zombie Process 會占用 行程ID ， 造成系統不能把ID 讓給其他行程 。

孤兒行程:在作業系統領域中，孤兒行程(Orphan Process)指的是在其[父行程]執行完成或被[終止]後仍繼續執行的一類[行程]。
```
參考網站:https://ithelp.ithome.com.tw/articles/10251514

## 網站分享
https://blog.gtwang.org/linux/centos-7-firewalld-command-setup-tutorial/

## 筆記
set可以用來顯示系統的環境變亮還有自己定義的變量

env：顯示系統環境變量

重新加載(reload)不等於重新啟動(restart)
如果可以用 "reload", 先用 "reload" 
restart = stop + start

