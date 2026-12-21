Đối với MySQL, tôi đề xuất tạo tài khoản riêng me_monitor dành cho ManageEngine Applications Manager, chỉ phục vụ monitoring, không có quyền thay đổi dữ liệu.

1. Tạo user monitoring
```
mysql -u root -p

CREATE USER 'me_monitor'@'10.10.10.50' IDENTIFIED BY 'REPLACE_WITH_STRONG_PASSWORD';

ALTER USER 'me_monitor'@'%'
IDENTIFIED WITH mysql_native_password BY 'YourStrongPassword@123';
```

2. Cấp quyền monitoring
```
GRANT PROCESS ON *.* TO 'me_monitor'@'10.10.10.50';
GRANT REPLICATION CLIENT ON *.* TO 'me_monitor'@'10.10.10.50';
GRANT REPLICATION SLAVE ON *.* TO 'me_monitor'@'10.10.10.50';
GRANT SELECT ON performance_schema.* TO 'me_monitor'@'10.10.10.50'; => bỏ không chạy
GRANT SELECT ON information_schema.* TO 'me_monitor'@'10.10.10.50';
GRANT SHOW DATABASES ON *.* TO 'me_monitor'@'10.10.10.50';


GRANT SELECT,SHOW DATABASES,REPLICATION CLIENT,REPLICATION SLAVE ON *.* TO '<user>'@'<host>';
FLUSH PRIVILEGES;
```

Các quyền này hỗ trợ:
- Theo dõi process list và connection.
- Theo dõi replication status.
- Đọc Performance Schema.
- Kiểm tra database, table và index metadata.
- Theo dõi các hoạt động và hiệu năng MySQL.

3. Kiểm tra quyền
```
SHOW GRANTS FOR 'me_monitor'@'10.10.10.50';
```

Kiểm tra tài khoản
```
SELECT
    user,
    host,
    account_locked
FROM mysql.user
WHERE user = 'me_monitor';
```


