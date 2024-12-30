# Installation and Setup Guide for Nightingale

Welcome to the **Installation and Setup Guide** for **Nightingale**! This guide walks you through building and running the Nightingale Docker image. It also provides additional Docker tips and tricks to help you maximize the potential of this powerful open-source tool.

---

## Prerequisites

Before you begin, ensure the following tools are installed on your system:

- [**Docker**](https://www.docker.com/)
- [**Git**](https://git-scm.com/)

---

## Steps to Build the Docker Image

### **For AMD Architecture**

1. **Clone the Repository**
    
    Clone the Nightingale repository using the following command:
    
    ```bash
    git clone --depth 1 https://github.com/RAJANAGORI/Nightingale.git
    ```
    
    The `--depth 1` option ensures only the latest commit is cloned, speeding up the process and saving space.
    
2. **Navigate to the Repository**
    
    Change your current directory to the Nightingale folder:
    
    ```bash
    cd Nightingale
    ```
    
3. **Build the Docker Image**
    
    Build the Docker image with the following command:
    
    ```bash
    docker build -t rajanagori/nightingale:stable .
    ```
    
    This command creates an image tagged as `rajanagori/nightingale:stable`. The `.` at the end specifies the current directory containing the `Dockerfile`.
    

---

### **For ARM Architecture**

1. **Clone the Repository**
    
    Follow the same cloning step as described above.
    
2. **Navigate to the ARM64 Directory**
    
    Change to the directory for ARM architecture:
    
    ```bash
    cd Nightingale/architecture/arm64/v8
    ```
    
3. **Build the ARM64 Image**
    
    Use the following command to build the Docker image for ARM architecture:
    
    ```bash
    docker buildx build --platform linux/arm64 -t rajanagori/nightingale:arm64 .
    ```
    
    This command uses `buildx` to build an image compatible with ARM64 systems.
    

---

## Using Pre-Built Docker Images

If you prefer not to build the image yourself, pre-built images are available for both AMD and ARM64 architectures.

### **For AMD Architecture**

1. **Pull the Stable Release**
    
    Use the following command to pull the pre-built image:
    
    ```bash
    docker pull ghcr.io/rajanagori/nightingale:stable
    ```
    
2. **Run the Container**
    
    Start the container interactively:
    
    ```bash
    docker run -ti --hostname nightingale ghcr.io/rajanagori/nightingale:stable /bin/bash
    ```
    
    This command gives you terminal access to the container. The `--hostname` flag sets the container’s hostname to `nightingale`.
    
3. **Access the Container via Browser**
    
    To access the terminal in a browser, run:
    
    ```bash
    docker run -it -p 8080:7681 -d ghcr.io/rajanagori/nightingale:stable ttyd -p 7681 bash
    ```
    
    Open [http://localhost:8080](http://localhost:8080/) in your browser.
    
    After logging in, activate Python and Go modules:
    
    ```bash
    activate python
    activate go
    ```
    
4. **Run MobSF**
    
    To use MobSF alongside Nightingale:
    
    ```bash
    docker run -it -p 8080:7681 -p 8081:8081 -d ghcr.io/rajanagori/nightingale:stable ttyd -p 7681 bash
    cd /home/tools_mobile_vapt/Mobile-Security-Framework-MobSF/
    source venv/bin/activate
    ./run 0.0.0.0:8081 &
    ```
    
    Ports 8080 and 8081 on the host map to 7681 and 8081 in the container.
    
5. **Bind Host Directories to the Container**
    
    Use the following command to mount a host directory into the container:
    
    ```bash
    docker run -it -p 8080:7681 -p 8081:8081 -v /<your_host_directory>:/<your_container_directory> -d ghcr.io/rajanagori/nightingale:stable ttyd -p 7681 bash
    ```
    

### **For ARM64 Architecture (Including Mac)**

Follow the same steps as above, replacing the `stable` tag with `arm64`.

---

## Additional Tips and Tricks

1. **List Running Containers**
    
    ```bash
    docker ps
    ```
    
2. **Stop a Running Container**
    
    ```bash
    docker stop <container_id>
    ```
    
3. **Remove a Container**
    
    ```bash
    docker rm <container_id>
    ```
    
4. **View Logs**
    
    ```bash
    docker logs <container_id>
    ```
    
5. **Access a Running Container’s Shell**
    
    ```bash
    docker exec -it <container_id> /bin/bash
    ```
    
6. **Stop and Remove All Containers**
    
    ```bash
    docker stop $(docker ps -q)docker rm $(docker ps -a -q)
    ```
    
7. **Persistent Data Using Volumes**
    
    ```bash
    docker run -ti -v <host_dir>:<container_dir> ghcr.io/rajanagori/nightingale:stable /bin/bash
    ```
    
8. **Run Containers in Detached Mode**
    
    ```bash
    docker run -d -p <host_port>:<container_port> ghcr.io/rajanagori/nightingale:stable /bin/bash
    ```
    
9. **Set Environment Variables**
    
    ```bash
    docker run -e <ENV_VAR>=<value> -p <host_port>:<container_port> ghcr.io/rajanagori/nightingale:stable /bin/bash
    ```
    
10. **Access Host Network**
    
    ```bash
    docker run --network host -p <host_port>:<container_port> ghcr.io/rajanagori/nightingale:stable /bin/bash
    ```
    
11. **Auto-Remove Containers**
    
    ```bash
    docker run --rm -p <host_port>:<container_port> ghcr.io/rajanagori/nightingale:stable /bin/bash
    ```
    
12. **Assign a Name to Containers**
    
    ```docker
    docker run --name <container_name> -p <host_port>:<container_port> ghcr.io/rajanagori/nightingale:stable /bin/bash
    ```
    

---

## **Optional Tool Activation**

Once you have accessed the terminal via [`localhost:8080`](http://localhost:8080/), you can use the `activate` command to enable additional tools.

### **Check Available Options**

To view the available options, type the following command:

```bash
activate --help
Usage: /usr/local/bin/activate [option]
Options:
  zsh        Activate Zsh
  metasploit Activate Metasploit
  python     Activate Python modules
  go         Activate Go modules
  --help     Display this help message
  --list     List available tools
```

### **Activating Tools**

- **To activate Zsh:**

Run the following command:

```bash
activate zsh
```

This will install and activate Zsh for your container.

- **To activate Metasploit:**

Run the following command:

```bash
activate metasploit
```

---

This guide should make it easier to install, configure, and get started with Nightingale. Feel free to contribute or raise issues on the [GitHub repository](https://github.com/RAJANAGORI/Nightingale).

Happy testing!