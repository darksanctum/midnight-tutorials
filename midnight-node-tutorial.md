# Running a Midnight Network Node: A Comprehensive Guide

The Midnight Network represents a paradigm shift in decentralized data protection and confidential smart contracts. As a data protection-based blockchain that operates alongside Cardano, Midnight empowers developers to build decentralized applications (DApps) that safeguard sensitive commercial and personal data. By operating a Midnight Network node, you contribute to the network's decentralization, security, and resilience while gaining direct, trustless access to the blockchain.

Whether you are a developer building privacy-first applications, an infrastructure provider, or an enthusiast supporting the ecosystem, running a node is a critical step. This comprehensive guide will walk you through the entire process of deploying, configuring, monitoring, and maintaining a Midnight Network node. We will cover both Docker-based deployments and native Linux installations using `systemd`.

---

## 1. Hardware and Software Requirements

Running a node requires dedicated resources to ensure stable synchronization, block validation, and peer-to-peer communication. Failing to meet these requirements can lead to node instability, missed blocks, and network penalties (if operating as a block producer).

### Recommended Hardware Specifications

For a reliable production-grade node on the mainnet or a heavily utilized testnet, we recommend the following specifications:

*   **CPU:** 8 Cores (Modern AMD EPYC, Ryzen, or Intel Xeon/Core i7/i9 processors). A high clock speed is beneficial for rapid cryptographic verification.
*   **RAM:** 32 GB of ECC Memory. While 16 GB might suffice for a passive relay node, 32 GB provides the necessary headroom for memory spikes during network congestion or intensive state queries.
*   **Storage:** 1 TB NVMe SSD. The Midnight ledger and state data will grow over time. High IOPS and low latency are non-negotiable; traditional HDDs or slow SATA SSDs will cause the node to fall out of sync.
*   **Network:** 1 Gbps symmetric internet connection with unmetered bandwidth. High uptime (99.9%+) is strongly recommended.

### Minimum Hardware Specifications

If you are running a node for development, testing, or educational purposes on a testnet, you can get by with lower specifications:

*   **CPU:** 4 Cores
*   **RAM:** 16 GB
*   **Storage:** 500 GB NVMe or enterprise-grade SATA SSD
*   **Network:** 100 Mbps symmetric connection

### Software Prerequisites

Regardless of the installation method you choose, ensure your operating system is up to date and secured.

*   **Operating System:** Ubuntu 22.04 LTS or Ubuntu 24.04 LTS (Debian 12 is also highly compatible).
*   **Time Synchronization:** NTP (Network Time Protocol) must be configured correctly. Blockchain protocols rely heavily on accurate timestamps.
*   **Firewall:** `ufw` (Uncomplicated Firewall) or `iptables` to restrict incoming connections.

Update your system packages before proceeding:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl wget jq git chrony build-essential -y
```

Ensure `chrony` is running for time synchronization:

```bash
sudo systemctl enable chrony
sudo systemctl start chrony
chronyc tracking
```

---

## 2. Installation Method 1: Docker (Recommended)

Using Docker is the most straightforward and reproducible way to deploy a Midnight node. It encapsulates the node software and its dependencies, ensuring that environment variations do not cause runtime errors.

### Step 2.1: Install Docker and Docker Compose

If you haven't installed Docker yet, execute the following commands to install Docker Engine and Docker Compose plugins on Ubuntu:

```bash
# Add Docker's official GPG key
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

# Install Docker components
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

# Add your user to the docker group
sudo usermod -aG docker $USER
newgrp docker
```

### Step 2.2: Prepare the Node Directory

Create a dedicated directory for your Midnight node configuration and data:

```bash
mkdir -p ~/midnight-node/data
cd ~/midnight-node
```

### Step 2.3: Create the Docker Compose File

Create a `docker-compose.yml` file. This configuration sets up the Midnight node and exposes the necessary ports for peer-to-peer communication and Prometheus metrics.

```yaml
# docker-compose.yml
version: '3.8'

services:
  midnight-node:
    image: ghcr.io/midnight-network/midnight-node:latest
    container_name: midnight-node
    restart: unless-stopped
    ports:
      # Peer-to-peer port (must be open to the internet)
      - "9999:9999"
      # Prometheus metrics port (keep internal or behind a firewall)
      - "127.0.0.1:9091:9091"
    volumes:
      # Mount the local data directory to the container
      - ./data:/var/lib/midnight/data
      # Mount configuration files
      - ./config:/etc/midnight/config:ro
    environment:
      - MIDNIGHT_NETWORK=mainnet
      - MIDNIGHT_PORT=9999
      - MIDNIGHT_METRICS_PORT=9091
      - RUST_LOG=info
    command: [
      "--config", "/etc/midnight/config/node.toml",
      "--base-path", "/var/lib/midnight/data",
      "--port", "9999",
      "--prometheus-port", "9091",
      "--prometheus-external"
    ]
    logging:
      driver: "json-file"
      options:
        max-size: "100m"
        max-file: "3"

volumes:
  midnight-data:
```

*Note: Ensure you fetch the actual latest Docker image tag from the official Midnight Network documentation or GitHub repository.*

### Step 2.4: Fetch Configuration Files

The node requires specific configuration files (e.g., genesis state, topology). Download these from the official Midnight repository into your `config` directory.

```bash
mkdir -p ~/midnight-node/config
cd ~/midnight-node/config

# Example URLs - replace with official links
wget https://raw.githubusercontent.com/midnight-network/node-configs/main/mainnet/node.toml
wget https://raw.githubusercontent.com/midnight-network/node-configs/main/mainnet/genesis.json
wget https://raw.githubusercontent.com/midnight-network/node-configs/main/mainnet/topology.json

cd ~/midnight-node
```

### Step 2.5: Start the Node

With the configuration in place, start the node in detached mode:

```bash
docker compose up -d
```

Check the logs to ensure the node is initializing correctly:

```bash
docker compose logs -f midnight-node
```

You should see log entries indicating that the node is connecting to peers and beginning the synchronization process.

---

## 3. Installation Method 2: Native Linux with Systemd

For users who prefer avoiding virtualization overhead and want maximum performance, a native installation managed by `systemd` is the best approach. This method requires downloading the pre-compiled binary or building from source.

### Step 3.1: Download and Extract the Binary

Create the necessary directories and download the latest release.

```bash
sudo mkdir -p /opt/midnight/bin
sudo mkdir -p /var/lib/midnight/data
sudo mkdir -p /etc/midnight/config

# Change ownership to your user (or create a dedicated 'midnight' user)
sudo chown -R $USER:$USER /opt/midnight /var/lib/midnight /etc/midnight

cd /opt/midnight/bin

# Download the binary (replace URL with the actual release link)
wget https://github.com/midnight-network/midnight-node/releases/latest/download/midnight-node-linux-amd64.tar.gz
tar -xzf midnight-node-linux-amd64.tar.gz
chmod +x midnight-node

# Create a symlink in /usr/local/bin for easy access
sudo ln -s /opt/midnight/bin/midnight-node /usr/local/bin/midnight-node
```

### Step 3.2: Configure the Node

Just as with the Docker setup, download the genesis and configuration files to `/etc/midnight/config`.

```bash
cd /etc/midnight/config
wget https://raw.githubusercontent.com/midnight-network/node-configs/main/mainnet/node.toml
wget https://raw.githubusercontent.com/midnight-network/node-configs/main/mainnet/genesis.json
wget https://raw.githubusercontent.com/midnight-network/node-configs/main/mainnet/topology.json
```

Edit the `node.toml` file to adjust your public IP address, port settings, and desired node name.

### Step 3.3: Create the Systemd Service File

Creating a `systemd` service file ensures that your node starts automatically on boot and restarts if it crashes.

Create the file using your preferred text editor:

```bash
sudo nano /etc/systemd/system/midnight-node.service
```

Paste the following configuration:

```ini
[Unit]
Description=Midnight Network Node
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
# We recommend replacing 'root' with a dedicated non-root user for security

Environment="RUST_LOG=info"
ExecStart=/opt/midnight/bin/midnight-node \
    --config /etc/midnight/config/node.toml \
    --base-path /var/lib/midnight/data \
    --port 9999 \
    --prometheus-port 9091 \
    --prometheus-external

Restart=always
RestartSec=10
LimitNOFILE=65535

# Security hardening options
ProtectSystem=full
PrivateTmp=true
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

### Step 3.4: Enable and Start the Service

Reload the systemd daemon to register the new service, enable it, and start the node.

```bash
sudo systemctl daemon-reload
sudo systemctl enable midnight-node.service
sudo systemctl start midnight-node.service
```

Monitor the startup process:

```bash
sudo journalctl -fu midnight-node.service
```

---

## 4. Configuration Details and Best Practices

Whether using Docker or native systemd, properly configuring your node is essential. The `node.toml` file is the central configuration hub.

### Firewall Configuration

Your node must be able to communicate with other peers. Open the P2P port (default `9999`) on your firewall. Do **not** expose the Prometheus metrics port or the RPC interface to the public internet unless secured behind a reverse proxy with authentication.

```bash
sudo ufw allow 9999/tcp
sudo ufw deny 9091/tcp
sudo ufw reload
```

### Topology and Bootnodes

The `topology.json` file dictates which peers your node connects to initially. Ensure this file contains the official seed nodes provided by the Midnight development team. If your node struggles to find peers, you may need to update this file or pass the `--bootnodes` flag with active multiaddresses.

### Memory Management

Blockchain nodes can be memory-intensive during initial sync. If you are running close to the minimum RAM requirements, configure a swap file to prevent Out Of Memory (OOM) crashes.

```bash
sudo fallocate -l 16G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

---

## 5. Syncing the Node

When you first start your node, it must download and verify the entire history of the Midnight blockchain. This process is known as syncing.

### Sync Modes

Depending on the node implementation, there may be different sync modes available:

*   **Full Sync:** Downloads and verifies every block and state transition from the genesis block. This is the most secure but slowest method.
*   **Fast/Snap Sync:** Downloads block headers and a recent snapshot of the state, drastically reducing sync time while maintaining security for relay nodes.

Check the logs to monitor the sync progress. You will typically see messages displaying the target block height and your current imported block height.

```text
2026-04-13 14:02:15 INFO Syncing: Target #1542000, Current #8500
2026-04-13 14:02:20 INFO Imported 50 blocks (8500..8550)
```

**Patience is key.** A full sync on a fast SSD can take several hours to a few days, depending on network conditions and chain size. Do not interrupt the process forcefully, as this can corrupt the local database.

---

## 6. Monitoring with Prometheus and Grafana

Running a node blindly is a recipe for disaster. Monitoring allows you to preemptively address resource exhaustion, peer connectivity drops, or sync stalls. Midnight nodes expose rich metrics via a Prometheus endpoint (typically on port `9091`).

We will deploy Prometheus to scrape these metrics and Grafana to visualize them. We'll use Docker Compose for this stack.

### Step 6.1: Setup Monitoring Directory

```bash
mkdir -p ~/monitoring/prometheus
cd ~/monitoring
```

### Step 6.2: Configure Prometheus

Create a `prometheus.yml` configuration file to tell Prometheus where to find your Midnight node.

```bash
nano ~/monitoring/prometheus/prometheus.yml
```

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'midnight-node'
    static_configs:
      - targets: ['172.17.0.1:9091'] # Replace with your host IP or docker network gateway
```

### Step 6.3: Create Monitoring Docker Compose File

Create `docker-compose.yml` in the `~/monitoring` directory:

```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    ports:
      - "127.0.0.1:9090:9090"
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=strong_secure_password_here
    depends_on:
      - prometheus
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
```

Start the monitoring stack:

```bash
docker compose up -d
```

### Step 6.4: Configure Grafana Dashboard

1.  Navigate to `http://<your-server-ip>:3000` in your web browser.
2.  Log in using the username `admin` and the password you set in the docker-compose file.
3.  Go to **Connections > Data Sources** and add Prometheus.
4.  Set the Prometheus URL to `http://prometheus:9090` and click "Save & Test".
5.  Navigate to **Dashboards > Import**. You can import an official Midnight Node Grafana Dashboard JSON file (usually provided in the project repository) or build custom panels querying metrics like:
    *   `midnight_connected_peers`
    *   `midnight_block_height`
    *   `process_resident_memory_bytes`
    *   `process_cpu_seconds_total`

Visualizing these metrics will give you a clear picture of your node's health at a glance.

---

## 7. Troubleshooting Common Issues

Even with a perfect setup, you may encounter issues. Here are the most common problems and how to resolve them.

### Issue 1: Node Fails to Connect to Peers (0 Peers)

If your log consistently shows 0 connected peers:
*   **Check Firewall:** Ensure port `9999/tcp` is open and not blocked by a cloud provider's security group (e.g., AWS Security Groups, DigitalOcean Firewalls).
*   **Check Topology:** Verify that your `topology.json` file is populated with valid, active bootstrap nodes.
*   **Time Desync:** If your system clock is off by more than a few seconds, peers will reject your connection. Force an NTP sync: `sudo chronyc makestep`.

### Issue 2: Node Stops Syncing or Crashes (OOM)

If the node abruptly stops or the process is killed by the OS:
*   **Check RAM/Swap:** Look at `dmesg -T | grep -i oom`. If you see the Midnight process killed due to Out Of Memory, increase your system RAM or increase the swap file size.
*   **Database Corruption:** Hard crashes or power loss can corrupt the RocksDB/LevelDB state. If logs indicate database errors, you may need to wipe the data directory and resync from scratch.
    ```bash
    # For Docker:
    docker compose stop midnight-node
    rm -rf ~/midnight-node/data/*
    docker compose start midnight-node
    ```

### Issue 3: High CPU Usage / Lagging Behind Chain

*   **IOPS Bottleneck:** The CPU might be waiting on slow storage. Test your disk speed using `fio` or `hdparm`. If your SSD delivers less than 10,000 IOPS, you need to upgrade your hardware.
*   **Update Required:** The network might have undergone a hard fork or protocol upgrade. Running outdated software will cause your node to fork onto a dead chain.

---

## 8. Routine Maintenance and Updates

Maintaining a node is an ongoing responsibility. The Midnight development team frequently releases updates containing performance improvements, security patches, and consensus upgrades.

### Updating via Docker

Updating a Docker-based node is highly efficient and minimizes downtime:

```bash
cd ~/midnight-node
# Pull the latest image
docker compose pull
# Recreate and restart the container with the new image
docker compose up -d
# Monitor logs to ensure smooth startup
docker compose logs -f
```

### Updating via Systemd

Updating a native binary requires downloading the new executable and replacing the old one.

```bash
# Stop the service safely
sudo systemctl stop midnight-node

# Download the new binary
cd /tmp
wget <URL_TO_NEW_RELEASE_TAR_GZ>
tar -xzf <NEW_RELEASE_TAR_GZ>

# Replace the old binary
sudo cp new-midnight-node /opt/midnight/bin/midnight-node
sudo chmod +x /opt/midnight/bin/midnight-node

# Restart the service
sudo systemctl start midnight-node
sudo journalctl -fu midnight-node
```

### Backup Strategies

While a relay node can be rebuilt by simply resyncing from scratch, it costs time. If you are running a block-producing node, your node keys and operational certificates are mission-critical.

*   **Never back up the raw `/data` directory while the node is running.** This will result in a corrupted backup.
*   **Backup Keys Securely:** Store your node's cryptographic keys in a secure, encrypted offline location (like a hardware wallet or an air-gapped machine). Never leave copies of keys in the home directory or web-accessible folders.

---

## 9. Conclusion

Running a Midnight Network node requires a solid understanding of Linux administration, networking, and blockchain mechanics. By following this guide, you have established a secure, high-performance node equipped with robust monitoring and a reliable update strategy.

Your node is now participating in the Midnight Network, validating transactions, propagating blocks, and supporting the decentralized infrastructure necessary for privacy-preserving decentralized applications. Continuously monitor your Grafana dashboards, stay active in the Midnight developer community channels (such as Discord or Telegram) for network announcements, and ensure your software is always up to date.

Welcome to the Midnight ecosystem!
