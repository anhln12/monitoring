1. Cài đặt
```
cd /home/postgres
chmod +x ManageEngine_ApplicationsManager_64bit.bin
./ManageEngine_ApplicationsManager_64bit.bin -i console
```

Lệnh -i console giúp cài đặt trên Linux không có giao diện đồ họa

2. Các bước lựa chọn trong quá trình cài đặt

|Bước|Lựa chọn|
|---|---|
|1|Accept License Agreement|
|2|Chọn Free or Professiol Edition|
|3|Chọn ngôn ngữ|
|4|Chọn Trial or Registered License|
|5|WebServer port 9090|
|6|SSL Port| 8443|
|7|Database Backend: PostgresSQL hoăc MS SQL|
|8|Installtion Directory|/opt/ManageEngine/AppManager|
|9|Xác nhận thông tin và bắt đầu cài đặt|

3. Khởi động Applications Manager

```
cd /opt/ManageEngine/AppManager16
chmod +x startApplicationsManager.sh
nohup sh startApplicationsManager.sh > /var/log/appmanager-start.log 2>&1 &
```

4. Truy cập Web Console
```
http://SERVER_IP:9090
```

5. Reset password admin
```
/opt/ManageEngine/AppManager16/working/bin# ./ResetAdminPassword.sh EhyOI6VWzxuVFk!
```
