On **Fedora**, Docker isn’t installed or enabled by default (since Fedora uses **Podman** by default), so here’s how to **install and start Docker** step-by-step:

---

## **1️⃣ Install Docker**

```bash
sudo dnf install docker
```

Or if you want the latest version from the official repo:

```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
sudo dnf install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

---

## **2️⃣ Enable and Start Docker Service**

```
sudo systemctl enable docker
```

```
sudo systemctl start docker
```

---

## **3️⃣ Check if Docker is Running**

```bash
sudo systemctl status docker
```

You should see `active (running)` in green.

---

## **4️⃣ Run a Test Container**

```bash
sudo docker run hello-world
```

If it prints a welcome message, Docker is working.

---

## **5️⃣ (Optional) Run Docker Without `sudo`**

1. Add your user to the `docker` group:
    
    ```bash
    sudo usermod -aG docker $USER
    ```
    
2. Log out and log back in (or run `newgrp docker`) for changes to take effect.
    
3. Now you can run:
    
    ```bash
    docker ps
    ```
    
    without `sudo`.
    

---

⚠ **Note:**  
Fedora defaults to **Podman**, which is a Docker-compatible tool. If you run into  
`Emulate Docker CLI using podman` messages, it means Podman is intercepting Docker commands — I can show you how to **switch fully to Docker** if you want.

Do you want me to give you the steps to **disable Podman’s Docker emulation** so only Docker runs?