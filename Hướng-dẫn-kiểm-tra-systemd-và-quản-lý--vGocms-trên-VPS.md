# Hướng dẫn kiểm tra systemd và quản lý vGocms

Nếu ở bước setup bạn chọn tạo **systemd service**, vGocms sẽ được đăng ký với tên dịch vụ:

```bash
vgocms
```

Dịch vụ này giúp ứng dụng chạy nền, tự khởi động lại khi lỗi và có thể bật cùng hệ thống.

---

## 1. Kiểm tra trạng thái dịch vụ

Dùng lệnh sau để xem dịch vụ `vgocms` có đang chạy hay không:

```bash
systemctl status vgocms
```

Nếu hoạt động bình thường, bạn sẽ thấy trạng thái như:

- `active (running)` → dịch vụ đang chạy
- `inactive` → dịch vụ đang dừng
- `failed` → dịch vụ bị lỗi

---

## 2. Các lệnh quản lý dịch vụ cơ bản

**Khởi động dịch vụ:**
```bash
systemctl start vgocms
```

**Dừng dịch vụ:**
```bash
systemctl stop vgocms
```

**Khởi động lại dịch vụ:**
```bash
systemctl restart vgocms
```

**Tải lại cấu hình service nếu bạn vừa chỉnh sửa file service:**
```bash
systemctl daemon-reload
systemctl restart vgocms
```

---

## 3. Bật / tắt tự khởi động cùng hệ thống

**Bật tự khởi động khi reboot VPS:**
```bash
systemctl enable vgocms
```

**Tắt tự khởi động cùng hệ thống:**
```bash
systemctl disable vgocms
```

**Kiểm tra dịch vụ có đang bật tự khởi động hay không:**
```bash
systemctl is-enabled vgocms
```

---

## 4. Xem log của vGocms

Để xem log realtime của dịch vụ:

```bash
journalctl -u vgocms -f
```

Để xem toàn bộ log đã ghi trước đó:

```bash
journalctl -u vgocms
```

Để xem 100 dòng log gần nhất:

```bash
journalctl -u vgocms -n 100
```

---

## 5. Kiểm tra file service của vGocms

File service thường nằm tại:

```bash
/etc/systemd/system/vgocms.service
```

Bạn có thể xem nhanh nội dung bằng:

```bash
cat /etc/systemd/system/vgocms.service
```

Hoặc chỉnh sửa bằng:

```bash
nano /etc/systemd/system/vgocms.service
```

> Sau khi chỉnh sửa file service, hãy nhớ chạy:
>
> ```bash
> systemctl daemon-reload
> systemctl restart vgocms
> ```

---

## 6. Kiểm tra ứng dụng có mở đúng port hay không

Ví dụ nếu bạn cấu hình `APP_PORT=8000`, có thể kiểm tra bằng:

```bash
ss -tuln | grep 8000
```

Hoặc:

```bash
netstat -tulnp | grep 8000
```

Nếu có kết quả trả về, nghĩa là ứng dụng đang lắng nghe trên port đó.

---

## 7. Kiểm tra nhanh ứng dụng có phản hồi hay không

Nếu vGocms đang chạy trên port `8000`, bạn có thể test local bằng:

```bash
curl http://127.0.0.1:8000
```

Nếu ứng dụng có phản hồi, nghĩa là service đang hoạt động.

---

## 8. Khi vGocms không chạy được, nên kiểm tra gì?

Nếu dịch vụ bị lỗi, hãy kiểm tra theo thứ tự sau:

1. Xem trạng thái:
```bash
systemctl status vgocms
```

2. Xem log chi tiết:
```bash
journalctl -u vgocms -n 100 --no-pager
```

3. Kiểm tra file `.env` có đúng thông tin chưa:
```bash
cat .env
```

4. Kiểm tra MySQL / Redis có đang chạy không:
```bash
systemctl status mysqld
systemctl status mariadb
systemctl status redis
systemctl status redis-server
```

> Tên service MySQL/MariaDB/Redis có thể khác nhau tùy hệ điều hành.

---

## 9. Quy trình khởi động lại vGocms an toàn sau khi sửa cấu hình

Sau khi bạn sửa `.env`, đổi port, đổi database hoặc cập nhật service, hãy chạy:

```bash
systemctl daemon-reload
systemctl restart vgocms
systemctl status vgocms
```

---

## 10. Gỡ dịch vụ vGocms khỏi systemd

Nếu bạn muốn xóa service khỏi hệ thống:

```bash
systemctl stop vgocms
systemctl disable vgocms
rm -f /etc/systemd/system/vgocms.service
systemctl daemon-reload
```

---

## 11. Một số lệnh nhanh hữu ích

```bash
# Xem trạng thái dịch vụ
systemctl status vgocms

# Khởi động lại dịch vụ
systemctl restart vgocms

# Xem log realtime
journalctl -u vgocms -f

# Xem 100 dòng log gần nhất
journalctl -u vgocms -n 100

# Kiểm tra service có tự khởi động không
systemctl is-enabled vgocms

# Kiểm tra port ứng dụng
ss -tuln | grep 8000
```
