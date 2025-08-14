You can start the MySQL server on Fedora using the `systemctl` command, which is the standard tool for managing services.

---

### Start the MySQL Server ⚙️

Open your terminal and run the following command. You'll need administrative privileges, so use `sudo`.

Bash

```
sudo systemctl start mysqld
```

The service name is `mysqld` (the 'd' stands for daemon).

---

### Enable MySQL on Boot (Optional)

If you want MySQL to start automatically every time you boot your system, you should **enable** the service.

Bash

```
sudo systemctl enable mysqld
```

---

### Check the Status

To verify that the server is running correctly, use the `status` command.

Bash

```
systemctl status mysqld
```

Look for the line that says **`Active: active (running)`** in the output, which confirms the server is up and running.

Example:

To connect as the root user, you would type this and press Enter. It will then ask for your password.

Bash

```
mysql -u root -p
```