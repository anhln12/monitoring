Bạn nên tạo một tài khoản PostgreSQL riêng dành cho ManageEngine Applications Manager, chỉ có quyền giám sát (Monitoring), không có quyền INSERT, UPDATE, DELETE hoặc CREATE dữ liệu.

Tôi đề xuất tạo user me_monitor với các quyền:
- Đọc thông tin hệ thống PostgreSQL.
- Kiểm tra database, schema, table, index.
- Đọc thống kê hoạt động và hiệu năng.
- Theo dõi session, connection, locks, replication.
- Không có quyền thay đổi dữ liệu.

1. Tạo tài khoản monitor
```
CREATE ROLE me_monitor
WITH
    LOGIN
    PASSWORD '3KHE8hIbpHnPpr!'
    NOSUPERUSER
    NOCREATEDB
    NOCREATEROLE
    NOREPLICATION
    NOBYPASSRLS;
```

Cấp quyền kết nối:
```
GRANT CONNECT ON DATABASE postgres TO me_monitor;
```

2. Cấp quyền Monitoring của PostgreSQL
```
GRANT pg_monitor TO me_monitor;
```

3. Cấp quyền cho các database cần giám sát
```
SELECT
    'GRANT CONNECT ON DATABASE '
    || quote_ident(datname)
    || ' TO me_monitor;'
FROM pg_database
WHERE datallowconn = true
  AND NOT datistemplate
\gexec
```

4. Kiểm tra quyền tài khoản
```
\du me_monitor
```

Kiểm tra role:
```
SELECT
    r.rolname,
    r.rolsuper,
    r.rolcreatedb,
    r.rolcreaterole,
    r.rolreplication,
    pg_has_role(r.rolname, 'pg_monitor', 'MEMBER') AS is_monitor
FROM pg_roles r
WHERE r.rolname = 'me_monitor';
```

5. Kiểm tra đăng nhập

```
psql -h 127.0.0.1 -p 5432 -U me_monitor -d postgres

SELECT current_user, current_database(), version();

SELECT datname, numbackends, xact_commit, xact_rollback
FROM pg_stat_database;

SELECT pid, usename, datname, state, wait_event_type
FROM pg_stat_activity;
```

6. Cấu hình kết nối từ ManageEngine

Nếu ManageEngine chạy trên server khác, cần cho phép IP của ManageEngine trong pg_hba.conf.
```
host    all    me_monitor    10.10.10.50/32    scram-sha-256
```

Reload cấu hình:
```
sudo -u postgres psql -c "SELECT pg_reload_conf();"
```

