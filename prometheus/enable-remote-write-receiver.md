1. Cập nhật override.conf
Ghi đè lại /etc/systemd/system/prometheus.service.d/override.conf để giữ retention và bật remote-write-receiver:
```
[Service]
ExecStart=
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --storage.tsdb.retention.time=15d \
  --storage.tsdb.retention.size=10GB \
  --web.console.templates=/etc/prometheus/consoles \
  --web.console.libraries=/etc/prometheus/console_libraries \
  --web.listen-address=0.0.0.0:9090 \
  --web.enable-remote-write-receiver
```

verification: Chạy systemctl cat prometheus.service và thấy --web.enable-remote-write-receiver xuất hiện ở phần override.conf

2. Reload và restart Prometheus
Áp dụng cấu hình systemd mới và khởi động lại dịch vụ:
```
systemctl daemon-reload && systemctl restart prometheus
```

3. Kiểm tra endpoint và logs K8s

Test endpoint trên local
```
curl -s -o /dev/null -w "%{http_code}\n" -X POST http://127.0.0.1:9090/api/v1/write
```

Sau đó kiểm tra logs Prometheus bên K8s
```
kubectl -n monitoring logs -l app.kubernetes.io/name=prometheus -c prometheus --tail=30 | grep -i "remote"
```
