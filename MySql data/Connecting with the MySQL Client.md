
---

### ## 1. Starting the MySQL Server ⚙️

This is the background process that must be running before you can connect.1 The command varies by operating system.

- **Linux (Fedora, Ubuntu, etc.):**    
    ```
    sudo systemctl start mysqld

    ```
---

###  2. Connecting with the MySQL Client 🧑‍💻

Once the server is running, you use the `mysql` command-line client to connect to it and run SQL queries.2

Open your terminal or command prompt and use the following command:

Bash

```
mysql -u <username> -p
```

- **`-u <username>`**: Specifies the database username (e.g., `root`).
    
- **`-p`**: Prompts you to enter your password securely.
    

Example:

To connect as the root user, you would type this and press Enter. It will then ask for your password.

Bash

```
mysql -u root -p
```