Zabbix có hai template: MongoDB cluster by Zabbix agent 2 và MongoDB node by Zabbix agent 2:
- Zabbix có hai template: MongoDB cluster by Zabbix agent 2 và MongoDB node by Zabbix agent 2
- Replica set đơn thuần hoặc standalone: dùng template node trên từng member.

Bước 1: Tạo user giám sát trong MongoDB
```
use admin
db.auth("admin", "<ADMIN_PASSWORD>")
db.createUser({
  "user": "zabbix",
  "pwd": "<PASSWORD>",
  "roles": [
    { role: "readAnyDatabase", db: "admin" },
    { role: "clusterMonitor", db: "admin" }
  ]
})
```

Bước 2: Cấu hình kết nối

Dùng named session để không phải đưa mật khẩu vào host macro hay item key.
```
# /etc/zabbix/zabbix_agent2.d/plugins.d/mongodb.conf
Plugins.MongoDB.Sessions.Prod.Uri=tcp://192.168.1.1:27017
Plugins.MongoDB.Sessions.Prod.User=zabbix
Plugins.MongoDB.Sessions.Prod.Password=<PASSWORD>

systemctl restart zabbix-agent2
```
Ghi chú: File sẽ chứa mật khẩu, nên hạn chế quyền đọc
```
chown root:zabbix /etc/zabbix/zabbix_agent2.d/plugins.d/mongodb.conf
chmod 640 /etc/zabbix/zabbix_agent2.d/plugins.d/mongodb.conf
```

Bước 3: Kiểm tra trước khi gắn template
```
zabbix_agent2 -t 'mongodb.ping[Prod]'
zabbix_get -s <mongos_host> -k 'mongodb.ping["Prod","",""]'
```

Tài liệu Zabbix kiểm tra bằng đúng dạng key này, với ba tham số lấy từ {$MONGODB.CONNSTRING}, {$MONGODB.USER} và {$MONGODB.PASSWORD}. 

Khi dùng named session thì User và Password để rỗng.

Bước 4: Gắn template trên Zabbix
- Tạo host với Agent interface trỏ vào máy chạy agent2.
- Gắn MongoDB cluster by Zabbix agent 2 (hoặc node).
- Đặt macro {$MONGODB.CONNSTRING} = tên session (ví dụ Prod). Giá trị mặc định của macro này là tcp://localhost:27017, và password không được dùng trong connection string. 
zabbix

