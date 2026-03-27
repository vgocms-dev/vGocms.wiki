# vGocms systemd Guide and Service Management

If you chose to create a **systemd service** during setup, vGocms will be registered with the following service name:

```bash
vgocms
```

This service allows the application to run in the background, automatically restart after failures, and start automatically when the server boots.

---

## 1. Check service status

Use the following command to see whether the `vgocms` service is running:

```bash
systemctl status vgocms
```

If everything is working correctly, you will usually see one of these states:

- `active (running)` → the service is running
- `inactive` → the service is stopped
- `failed` → the service encountered an error

---

## 2. Basic service management commands

**Start the service:**
```bash
systemctl start vgocms
```

**Stop the service:**
```bash
systemctl stop vgocms
```

**Restart the service:**
```bash
systemctl restart vgocms
```

**Reload systemd after editing the service file:**
```bash
systemctl daemon-reload
systemctl restart vgocms
```

---

## 3. Enable / disable auto-start on boot

**Enable auto-start when the VPS reboots:**
```bash
systemctl enable vgocms
```

**Disable auto-start on boot:**
```bash
systemctl disable vgocms
```

**Check whether the service is enabled on boot:**
```bash
systemctl is-enabled vgocms
```

---

## 4. View vGocms logs

To view the live log output of the service:

```bash
journalctl -u vgocms -f
```

To view all previously recorded logs:

```bash
journalctl -u vgocms
```

To view the latest 100 log lines:

```bash
journalctl -u vgocms -n 100
```

---

## 5. Check the vGocms service file

The service file is usually located at:

```bash
/etc/systemd/system/vgocms.service
```

You can quickly view it with:

```bash
cat /etc/systemd/system/vgocms.service
```

Or edit it with:

```bash
nano /etc/systemd/system/vgocms.service
```

> After editing the service file, remember to run:
>
> ```bash
> systemctl daemon-reload
> systemctl restart vgocms
> ```

---

## 6. Check whether the application is listening on the correct port

For example, if you configured `APP_PORT=8000`, you can verify it with:

```bash
ss -tuln | grep 8000
```

Or:

```bash
netstat -tulnp | grep 8000
```

If you see output, the application is listening on that port.

---

## 7. Quick local response check

If vGocms is running on port `8000`, you can test it locally with:

```bash
curl http://127.0.0.1:8000
```

If the application returns a response, the service is working.

---

## 8. What should you check if vGocms is not running?

If the service fails, check the following in order:

1. Check the current status:
```bash
systemctl status vgocms
```

2. View detailed logs:
```bash
journalctl -u vgocms -n 100 --no-pager
```

3. Verify the `.env` file:
```bash
cat .env
```

4. Check whether MySQL / Redis are running:
```bash
systemctl status mysqld
systemctl status mariadb
systemctl status redis
systemctl status redis-server
```

> Service names for MySQL, MariaDB, and Redis may vary depending on the operating system.

---

## 9. Safe restart procedure after changing configuration

After editing `.env`, changing the port, updating database settings, or modifying the service file, run:

```bash
systemctl daemon-reload
systemctl restart vgocms
systemctl status vgocms
```

---

## 10. Remove the vGocms service from systemd

If you want to remove the service from the system:

```bash
systemctl stop vgocms
systemctl disable vgocms
rm -f /etc/systemd/system/vgocms.service
systemctl daemon-reload
```

---

## 11. Useful quick commands

```bash
# Check service status
systemctl status vgocms

# Restart the service
systemctl restart vgocms

# View live logs
journalctl -u vgocms -f

# View the latest 100 log lines
journalctl -u vgocms -n 100

# Check whether the service is enabled on boot
systemctl is-enabled vgocms

# Check the application port
ss -tuln | grep 8000
```
