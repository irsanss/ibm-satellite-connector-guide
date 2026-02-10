# IBM Cloud Satellite Connector: Complete Deployment Guide

## 🎯 Overview

IBM Cloud Satellite Connector is a secure, lightweight agent that creates an encrypted tunnel between your on-premises environment and IBM Cloud. It enables IBM Cloud services to securely access resources in your private network without requiring inbound firewall rules or VPN configurations.

**Use Cases:**
- Connect on-premises databases to IBM Cloud services
- Expose internal APIs to IBM Cloud applications
- Access file shares and storage from cloud workloads
- Integrate legacy systems with cloud-native applications
- Enable hybrid cloud architectures

---

## 📋 Prerequisites (Your Ingredients)

### Infrastructure Requirements
- ✅ **Compute Resources**: Linux server (RHEL 8+, Ubuntu 20.04+, or SLES 15+)
  - Minimum: 2 vCPU, 4GB RAM, 20GB disk
  - Recommended: 4 vCPU, 8GB RAM, 50GB disk
- ✅ **Network Access**: Outbound HTTPS (443) to IBM Cloud endpoints
- ✅ **Operating System**: 64-bit Linux with systemd
- ✅ **Root/Sudo Access**: Required for installation

### IBM Cloud Requirements
- ✅ **IBM Cloud Account**: Pay-as-you-go or subscription
- ✅ **IAM Permissions**: 
  - Satellite Link Administrator
  - Viewer access on Resource Group
- ✅ **IBM Cloud CLI**: Version 2.0+ installed
- ✅ **Resource Group**: Existing or create new

### Tools & Credentials
```bash
# Required CLI tools
- IBM Cloud CLI (ibmcloud)
- kubectl (if managing via Kubernetes)
- curl or wget
- openssl (for certificate validation)
```

### Network Connectivity
- ✅ **Outbound Connectivity**: Your on-prem server must reach:
  ```
  *.satellite.cloud.ibm.com:443
  *.cloud.ibm.com:443
  ```
- ✅ **No Inbound Rules**: Connector initiates all connections (outbound only)
- ✅ **Proxy Support**: HTTP/HTTPS proxy configuration supported

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      IBM Cloud                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Cloud Services (App Connect, Databases, etc.)      │    │
│  └──────────────────┬─────────────────────────────────┘    │
│                     │                                       │
│  ┌──────────────────▼──────────────────────────────────┐   │
│  │     Satellite Link (Control Plane)                   │   │
│  │     - Manages tunnels                                │   │
│  │     - Routes traffic                                 │   │
│  └──────────────────┬──────────────────────────────────┘   │
└────────────────────┼────────────────────────────────────────┘
                     │ Encrypted Tunnel (TLS 1.3)
                     │ Outbound Connection
┌────────────────────▼────────────────────────────────────────┐
│              Your On-Premises / Private Network             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Satellite Connector Agent                           │  │
│  │  - Docker Container / Systemd Service                │  │
│  │  - Maintains tunnel                                  │  │
│  └──────────────────┬───────────────────────────────────┘  │
│                     │                                       │
│       ┌─────────────┼─────────────┐                        │
│       │             │             │                        │
│  ┌────▼────┐  ┌─────▼─────┐  ┌───▼────┐                  │
│  │Database │  │  API      │  │  File  │                   │
│  │PostgreSQL│  │  Service  │  │  Share │                   │
│  └─────────┘  └───────────┘  └────────┘                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 🚀 Recipe: Deploying Satellite Connector

### Step 1: Prepare Your IBM Cloud Environment

**What we're doing**: Creating a Satellite Connector instance in IBM Cloud

**Steps**:

```bash
# 1. Login to IBM Cloud
ibmcloud login --sso
# Expected output: "Targeted account <your-account-name>"

# 2. Target your resource group
ibmcloud target -g Default
# Expected output: "Targeted resource group Default"

# 3. Install the Satellite plugin (if not already installed)
ibmcloud plugin install sat
# Expected output: "Plugin 'satellite' version X.X.X installed"

# 4. List available regions for Satellite
ibmcloud sat location ls
# Expected output: List of available regions
```

**Expected Result**: ✅ IBM Cloud CLI configured and Satellite plugin ready

**Verification**:
```bash
ibmcloud sat --help
# Should display Satellite commands
```

---

### Step 2: Create a Satellite Connector

**What we're doing**: Provisioning the Satellite Connector resource in IBM Cloud

**Steps**:

```bash
# 1. Create the Connector
ibmcloud sat connector create \
  --name my-onprem-connector \
  --location us-east \
  --resource-group Default
  
# Expected output:
# Creating Satellite Connector 'my-onprem-connector'...
# OK
# Connector ID: abc123-connector-xyz789

# 2. Get connector details
ibmcloud sat connector get --connector my-onprem-connector

# 3. Generate the connector agent configuration
ibmcloud sat connector agent-config --connector my-onprem-connector \
  --output-file connector-config.json
```

**Expected Result**: ✅ Connector created in IBM Cloud with configuration file generated

**What you'll receive**:
- Connector ID
- Authentication token
- Configuration file (`connector-config.json`)

**Verification**:
```bash
# Check the configuration file exists
ls -lh connector-config.json
# Should show a JSON file with connector credentials
```

---

### Step 3: Install Connector Agent on Your On-Premises Server

**What we're doing**: Deploying the lightweight agent that maintains the tunnel

#### Option A: Docker Deployment (Recommended)

**Prerequisites**: Docker 20.10+ installed

```bash
# 1. SSH into your on-premises server
ssh user@your-onprem-server

# 2. Transfer the configuration file
scp connector-config.json user@your-onprem-server:/tmp/

# 3. Pull the Satellite Connector image
docker pull icr.io/ibm/satellite-connector:latest

# Expected output:
# latest: Pulling from ibm/satellite-connector
# Status: Downloaded newer image for icr.io/ibm/satellite-connector:latest

# 4. Run the connector agent
docker run -d \
  --name satellite-connector \
  --restart always \
  -v /tmp/connector-config.json:/config/connector-config.json:ro \
  -p 127.0.0.1:8080:8080 \
  icr.io/ibm/satellite-connector:latest

# Expected output:
# <container-id>

# 5. Verify the container is running
docker ps | grep satellite-connector

# Expected output:
# <container-id>  icr.io/ibm/satellite-connector:latest  Up X minutes  satellite-connector
```

**Expected Result**: ✅ Container running and maintaining connection to IBM Cloud

#### Option B: Systemd Service Deployment

```bash
# 1. Download the connector binary
wget https://satellite-connector.cloud.ibm.com/downloads/latest/linux/amd64/satellite-connector

# 2. Make it executable
chmod +x satellite-connector
sudo mv satellite-connector /usr/local/bin/

# 3. Create systemd service file
sudo tee /etc/systemd/system/satellite-connector.service > /dev/null <<EOF
[Unit]
Description=IBM Cloud Satellite Connector
After=network.target

[Service]
Type=simple
User=root
ExecStart=/usr/local/bin/satellite-connector --config /etc/satellite/connector-config.json
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

# 4. Create config directory and copy config
sudo mkdir -p /etc/satellite
sudo cp /tmp/connector-config.json /etc/satellite/

# 5. Start the service
sudo systemctl daemon-reload
sudo systemctl enable satellite-connector
sudo systemctl start satellite-connector

# Expected output:
# Created symlink /etc/systemd/system/multi-user.target.wants/satellite-connector.service

# 6. Check service status
sudo systemctl status satellite-connector

# Expected output:
# ● satellite-connector.service - IBM Cloud Satellite Connector
#    Active: active (running) since...
```

**Expected Result**: ✅ Systemd service running and enabled on boot

---

### Step 4: Verify Connector Connection

**What we're doing**: Confirming the tunnel is established

**Steps**:

```bash
# From your workstation (where IBM Cloud CLI is configured)

# 1. Check connector status
ibmcloud sat connector get --connector my-onprem-connector

# Expected output:
# Name:            my-onprem-connector
# ID:              abc123-connector-xyz789
# Status:          Connected  ✅
# Last Heartbeat:  2026-02-10T10:30:00Z
# Agent Version:   1.2.3

# 2. View connector logs (on-premises server)
docker logs satellite-connector --tail 50

# Expected output:
# [INFO] Connector started successfully
# [INFO] Establishing secure tunnel to IBM Cloud...
# [INFO] Tunnel established successfully
# [INFO] Heartbeat sent - Status: OK
```

**Expected Result**: ✅ Status shows "Connected" with recent heartbeat

**Troubleshooting if not connected**:
```bash
# Check network connectivity
curl -I https://satellite.cloud.ibm.com
# Should return: HTTP/2 200

# Check agent logs for errors
docker logs satellite-connector | grep ERROR

# Verify configuration
docker exec satellite-connector cat /config/connector-config.json | jq .
```

---

## 🎯 Use Case 1: Exposing a PostgreSQL Database

**Scenario**: You have a PostgreSQL database on-premises that you want to access from IBM Cloud App Connect or Code Engine.

### Step 1: Create an Endpoint for PostgreSQL

**What we're doing**: Creating a "link" that allows IBM Cloud services to reach your database

```bash
# 1. Create endpoint for PostgreSQL
ibmcloud sat endpoint create \
  --connector my-onprem-connector \
  --name postgres-db-endpoint \
  --dest-type location \
  --dest-hostname 192.168.1.50 \
  --dest-port 5432 \
  --source-protocol TCP

# Expected output:
# Creating endpoint 'postgres-db-endpoint'...
# OK
# Endpoint ID: endpoint-abc123
# Cloud Hostname: c-01.us-east.satellite.cloud.ibm.com
# Cloud Port: 31234

# 2. Get endpoint details
ibmcloud sat endpoint get --endpoint postgres-db-endpoint
```

**What just happened**:
- IBM Cloud created a hostname `c-01.us-east.satellite.cloud.ibm.com:31234`
- Traffic to this hostname routes through the connector to `192.168.1.50:5432`

**Expected Result**: ✅ Endpoint created with cloud-accessible hostname and port

---

### Step 2: Test Database Connectivity

**What we're doing**: Verifying we can reach the database through the connector

```bash
# Test from IBM Cloud Shell or a Cloud Code Engine app

# 1. Test TCP connectivity
nc -zv c-01.us-east.satellite.cloud.ibm.com 31234

# Expected output:
# Connection to c-01.us-east.satellite.cloud.ibm.com 31234 port [tcp/*] succeeded!

# 2. Test PostgreSQL connection
psql "host=c-01.us-east.satellite.cloud.ibm.com port=31234 \
      dbname=mydb user=dbuser password=yourpassword sslmode=require"

# Expected output:
# psql (14.5)
# SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, bits: 256)
# Type "help" for help.
# mydb=>
```

**Expected Result**: ✅ Successful connection to on-premises database from IBM Cloud

---

### Step 3: Configure Application to Use Endpoint

**Example: Connecting from IBM Code Engine**

```python
# app.py - Sample Python application
import psycopg2
import os

# Use the Satellite Connector endpoint
db_config = {
    'host': 'c-01.us-east.satellite.cloud.ibm.com',
    'port': 31234,
    'database': 'mydb',
    'user': os.getenv('DB_USER'),
    'password': os.getenv('DB_PASSWORD'),
    'sslmode': 'require'
}

try:
    conn = psycopg2.connect(**db_config)
    cur = conn.cursor()
    cur.execute('SELECT version();')
    version = cur.fetchone()
    print(f"Connected to: {version[0]}")
    cur.close()
    conn.close()
except Exception as e:
    print(f"Connection failed: {e}")
```

**Deploy to Code Engine**:
```bash
# 1. Build and push image
docker build -t us.icr.io/mynamespace/db-app:v1 .
docker push us.icr.io/mynamespace/db-app:v1

# 2. Create Code Engine application
ibmcloud ce application create \
  --name db-connector-app \
  --image us.icr.io/mynamespace/db-app:v1 \
  --env DB_USER=dbuser \
  --env DB_PASSWORD=yourpassword

# 3. Test the application
ibmcloud ce app get --name db-connector-app
# Get the application URL and curl it
curl https://db-connector-app.xyz.us-south.codeengine.appdomain.cloud
```

**Expected Result**: ✅ Application successfully queries on-premises database

---

## 🎯 Use Case 2: Exposing an Internal REST API

**Scenario**: You have an internal API at `http://api.internal.corp:8080` that needs to be consumed by IBM App Connect flows.

### Step 1: Create HTTP/HTTPS Endpoint

```bash
# Create endpoint for REST API
ibmcloud sat endpoint create \
  --connector my-onprem-connector \
  --name internal-api-endpoint \
  --dest-type location \
  --dest-hostname api.internal.corp \
  --dest-port 8080 \
  --source-protocol TCP

# Expected output:
# Cloud Hostname: c-02.us-east.satellite.cloud.ibm.com
# Cloud Port: 30456
```

**Expected Result**: ✅ API endpoint created and accessible from cloud

---

### Step 2: Test API Access

```bash
# Test from IBM Cloud Shell

# 1. Basic connectivity test
curl http://c-02.us-east.satellite.cloud.ibm.com:30456/health

# Expected output:
# {"status": "healthy"}

# 2. Test with authentication
curl -H "Authorization: Bearer your-token" \
     http://c-02.us-east.satellite.cloud.ibm.com:30456/api/v1/users

# Expected output:
# [{"id": 1, "name": "John Doe"}, ...]
```

**Expected Result**: ✅ API returns data successfully through connector

---

### Step 3: Configure App Connect Flow

**Steps in App Connect**:

1. **Create HTTP Connector**:
   - Base URL: `http://c-02.us-east.satellite.cloud.ibm.com:30456`
   - Authentication: Configure as per your API

2. **Create Flow**:
   ```
   Scheduler → HTTP Request → Transform → Log
   ```

3. **Configure HTTP Request Node**:
   - Method: GET
   - Path: `/api/v1/users`
   - Headers: Add authentication

4. **Test Flow**:
   - Save and run flow
   - Check logs for successful data retrieval

**Expected Result**: ✅ App Connect flow successfully calls on-premises API

---

## 🎯 Use Case 3: Exposing File Share (SMB/NFS)

**Scenario**: You need to access files from an on-premises NFS server in your cloud applications.

### Step 1: Create Endpoint for File Server

```bash
# For NFS (port 2049)
ibmcloud sat endpoint create \
  --connector my-onprem-connector \
  --name nfs-share-endpoint \
  --dest-type location \
  --dest-hostname fileserver.internal.corp \
  --dest-port 2049 \
  --source-protocol TCP

# Expected output:
# Cloud Hostname: c-03.us-east.satellite.cloud.ibm.com
# Cloud Port: 32345
```

---

### Step 2: Mount in Cloud Application

**Example: Mounting in Code Engine Job**

```bash
# Create a Code Engine job with NFS mount
ibmcloud ce job create \
  --name file-processor \
  --image us.icr.io/mynamespace/processor:v1 \
  --mount-volume type=nfs,source=c-03.us-east.satellite.cloud.ibm.com:/exports/data,destination=/mnt/data \
  --env NFS_HOST=c-03.us-east.satellite.cloud.ibm.com
```

**Application code**:
```python
# process_files.py
import os

def list_files():
    files_dir = '/mnt/data'
    if os.path.exists(files_dir):
        files = os.listdir(files_dir)
        print(f"Found {len(files)} files:")
        for file in files:
            print(f"  - {file}")
    else:
        print("Mount point not accessible")

if __name__ == "__main__":
    list_files()
```

**Expected Result**: ✅ Cloud application can read/write to on-premises file share

---

## 🎯 Use Case 4: Exposing MongoDB Database

**Scenario**: Connect IBM Cloud applications to on-premises MongoDB.

### Step 1: Create MongoDB Endpoint

```bash
# Create endpoint
ibmcloud sat endpoint create \
  --connector my-onprem-connector \
  --name mongodb-endpoint \
  --dest-type location \
  --dest-hostname mongodb.internal.corp \
  --dest-port 27017 \
  --source-protocol TCP

# Expected output:
# Cloud Hostname: c-04.us-east.satellite.cloud.ibm.com
# Cloud Port: 30789
```

---

### Step 2: Test MongoDB Connection

```bash
# Test from IBM Cloud Shell using mongosh
mongosh "mongodb://c-04.us-east.satellite.cloud.ibm.com:30789/mydb" \
  --username dbuser \
  --password yourpassword

# Expected output:
# Current Mongosh Log ID: 65f1234567890abc
# Connecting to: mongodb://c-04.us-east.satellite.cloud.ibm.com:30789/mydb
# Using MongoDB: 6.0.3
# mydb>
```

---

### Step 3: Application Integration

**Node.js Example**:

```javascript
// app.js
const { MongoClient } = require('mongodb');

const uri = `mongodb://c-04.us-east.satellite.cloud.ibm.com:30789/mydb`;
const client = new MongoClient(uri, {
  auth: {
    username: process.env.MONGO_USER,
    password: process.env.MONGO_PASSWORD
  }
});

async function run() {
  try {
    await client.connect();
    console.log("Connected to MongoDB through Satellite Connector!");
    
    const database = client.db('mydb');
    const collection = database.collection('users');
    
    const users = await collection.find({}).toArray();
    console.log(`Found ${users.length} users`);
    
  } finally {
    await client.close();
  }
}

run().catch(console.error);
```

**Expected Result**: ✅ Application successfully connects to on-premises MongoDB

---

## 🧪 Testing & Verification Checklist

### 1. Connector Health Check

```bash
# Check connector status
ibmcloud sat connector get --connector my-onprem-connector

# ✅ Verify:
# - Status: Connected
# - Last Heartbeat: Within last 5 minutes
# - Agent Version: Latest

# Check agent logs
docker logs satellite-connector --tail 100 | grep -E "ERROR|WARN"

# ✅ Should have no recent errors
```

---

### 2. Network Connectivity Test

```bash
# Test outbound connectivity from on-prem server
curl -I https://satellite.cloud.ibm.com

# ✅ Expected: HTTP/2 200

# Test endpoint reachability
nc -zv <cloud-hostname> <cloud-port>

# ✅ Expected: Connection succeeded
```

---

### 3. Endpoint Performance Test

```bash
# Test latency
time curl http://<cloud-hostname>:<cloud-port>/health

# ✅ Expected: Response time < 500ms (depends on network)

# Test throughput (for file transfers)
dd if=/dev/zero bs=1M count=100 | nc <cloud-hostname> <cloud-port>

# ✅ Monitor transfer rate
```

---

### 4. Security Verification

```bash
# Verify TLS encryption
openssl s_client -connect c-01.us-east.satellite.cloud.ibm.com:31234 \
  -showcerts

# ✅ Verify:
# - TLS 1.3 protocol
# - Valid IBM certificate
# - Strong cipher suite

# Check for exposed ports on on-prem server
netstat -tuln | grep LISTEN

# ✅ Verify: No unnecessary ports listening externally
```

---

### 5. Failover & Recovery Test

```bash
# Test connector restart
docker restart satellite-connector

# Wait 30 seconds, then check status
ibmcloud sat connector get --connector my-onprem-connector

# ✅ Expected: Status returns to "Connected" within 60 seconds

# Test endpoint during restart
while true; do curl -s http://<endpoint>/health && echo " - OK" || echo " - FAILED"; sleep 2; done

# ✅ Expected: Brief interruption (< 30s), then resumes
```

---

## 📊 Monitoring & Operations

### View Connector Metrics

```bash
# Get connector statistics
ibmcloud sat connector metrics --connector my-onprem-connector

# Expected output:
# Total Connections: 1,234
# Data Transferred: 45.6 GB
# Average Latency: 125ms
# Uptime: 99.98%
```

---

### View Endpoint Activity

```bash
# List all endpoints
ibmcloud sat endpoint ls --connector my-onprem-connector

# Get endpoint statistics
ibmcloud sat endpoint metrics --endpoint postgres-db-endpoint

# Expected output:
# Active Connections: 12
# Requests (24h): 45,678
# Avg Response Time: 23ms
# Error Rate: 0.01%
```

---

### Configure Logging

**Send logs to IBM Log Analysis**:

```bash
# Update connector configuration
cat > /tmp/connector-config-updated.json <<EOF
{
  "connector_id": "abc123-connector-xyz789",
  "auth_token": "your-token",
  "logging": {
    "level": "info",
    "destination": "logdna",
    "logdna_ingestion_key": "your-ingestion-key"
  }
}
EOF

# Update the connector
docker stop satellite-connector
docker rm satellite-connector
docker run -d \
  --name satellite-connector \
  --restart always \
  -v /tmp/connector-config-updated.json:/config/connector-config.json:ro \
  icr.io/ibm/satellite-connector:latest
```

---

## 🔒 Security Best Practices

### 1. Credential Management

```bash
# Use IBM Secrets Manager for credentials
ibmcloud secrets-manager secret-create \
  --secret-type=imported_cert \
  --name=connector-cert \
  --file=@/path/to/cert.pem

# Reference in connector config
# "auth": {
#   "type": "secrets_manager",
#   "secret_id": "abc123"
# }
```

---

### 2. Network Segmentation

```bash
# Run connector in isolated network segment
# Configure firewall rules:

# Allow outbound HTTPS to IBM Cloud
iptables -A OUTPUT -p tcp --dport 443 -d satellite.cloud.ibm.com -j ACCEPT

# Allow connector to reach internal resources
iptables -A OUTPUT -p tcp -d 192.168.1.0/24 -j ACCEPT

# Deny all other outbound
iptables -A OUTPUT -j DROP
```

---

### 3. Enable Audit Logging

```bash
# Configure audit logs
ibmcloud sat connector update \
  --connector my-onprem-connector \
  --audit-logging enabled

# View audit logs
ibmcloud sat connector audit-logs --connector my-onprem-connector

# Expected output:
# 2026-02-10T10:15:32Z - Endpoint accessed: postgres-db-endpoint
# 2026-02-10T10:16:45Z - Connection established from: 169.47.123.45
```

---

### 4. Rotation of Credentials

```bash
# Rotate connector authentication token (recommended every 90 days)
ibmcloud sat connector regenerate-token \
  --connector my-onprem-connector

# Expected output:
# New token generated. Update your connector configuration.
# Token: new-token-value-xyz789

# Update connector with new token
# Edit /etc/satellite/connector-config.json
# Restart connector
sudo systemctl restart satellite-connector
```

---

## ⚠️ Troubleshooting Guide

### Issue 1: Connector Shows "Disconnected"

**Symptoms**: Status shows disconnected, no recent heartbeat

**Diagnosis**:
```bash
# Check agent is running
docker ps | grep satellite-connector
# OR
sudo systemctl status satellite-connector

# Check logs
docker logs satellite-connector --tail 100 | grep ERROR

# Common errors and solutions:
# - "Connection refused" → Check network connectivity
# - "Authentication failed" → Verify token in config
# - "Certificate error" → Update CA certificates
```

**Solutions**:
```bash
# Solution 1: Check network connectivity
curl -v https://satellite.cloud.ibm.com
ping -c 3 satellite.cloud.ibm.com

# Solution 2: Update CA certificates (Ubuntu/Debian)
sudo apt-get update && sudo apt-get install ca-certificates
sudo update-ca-certificates

# Solution 3: Restart connector
docker restart satellite-connector
# OR
sudo systemctl restart satellite-connector

# Solution 4: Regenerate configuration
ibmcloud sat connector agent-config \
  --connector my-onprem-connector \
  --output-file connector-config-new.json
# Replace old config and restart
```

---

### Issue 2: Endpoint Not Reachable

**Symptoms**: Connection timeouts when accessing endpoint

**Diagnosis**:
```bash
# Test from on-prem server directly
nc -zv 192.168.1.50 5432

# If this works, test endpoint from IBM Cloud
nc -zv c-01.us-east.satellite.cloud.ibm.com 31234

# Check endpoint status
ibmcloud sat endpoint get --endpoint postgres-db-endpoint
```

**Solutions**:
```bash
# Solution 1: Verify endpoint configuration
ibmcloud sat endpoint get --endpoint postgres-db-endpoint
# Check dest-hostname and dest-port are correct

# Solution 2: Check firewall rules on destination
# On destination server:
sudo iptables -L -n | grep 5432
# Ensure connector server IP is allowed

# Solution 3: Update endpoint
ibmcloud sat endpoint update \
  --endpoint postgres-db-endpoint \
  --dest-hostname 192.168.1.50 \
  --dest-port 5432

# Solution 4: Recreate endpoint
ibmcloud sat endpoint rm --endpoint postgres-db-endpoint
ibmcloud sat endpoint create \
  --connector my-onprem-connector \
  --name postgres-db-endpoint \
  --dest-hostname 192.168.1.50 \
  --dest-port 5432 \
  --source-protocol TCP
```

---

### Issue 3: Slow Performance

**Symptoms**: High latency, slow data transfer

**Diagnosis**:
```bash
# Check connector resource usage
docker stats satellite-connector

# Expected:
# - CPU: < 50%
# - Memory: < 2GB

# Test network latency
ping -c 10 satellite.cloud.ibm.com

# Check endpoint metrics
ibmcloud sat endpoint metrics --endpoint postgres-db-endpoint
```

**Solutions**:
```bash
# Solution 1: Increase connector resources
docker stop satellite-connector
docker rm satellite-connector
docker run -d \
  --name satellite-connector \
  --restart always \
  --cpus="4" \
  --memory="8g" \
  -v /tmp/connector-config.json:/config/connector-config.json:ro \
  icr.io/ibm/satellite-connector:latest

# Solution 2: Enable compression (for high-bandwidth transfers)
ibmcloud sat endpoint update \
  --endpoint postgres-db-endpoint \
  --compression enabled

# Solution 3: Optimize destination service
# - Add indexes to database
# - Enable connection pooling
# - Optimize queries

# Solution 4: Deploy multiple connectors for load balancing
ibmcloud sat connector create --name my-onprem-connector-2 ...
```

---

### Issue 4: Authentication Failures

**Symptoms**: "Authentication failed" errors in logs

**Solutions**:
```bash
# Solution 1: Verify token hasn't expired
ibmcloud sat connector get --connector my-onprem-connector

# Solution 2: Regenerate token
ibmcloud sat connector regenerate-token \
  --connector my-onprem-connector

# Solution 3: Check IAM permissions
ibmcloud iam user-policies <your-email>
# Verify "Satellite Link Administrator" role

# Solution 4: Update connector config
# Download new config and restart connector
```

---

## 📈 Production Deployment Recommendations

### High Availability Setup

**Deploy Multiple Connectors**:

```bash
# Deploy 2-3 connectors for redundancy
for i in {1..3}; do
  ibmcloud sat connector create \
    --name "onprem-connector-$i" \
    --location us-east \
    --resource-group Default
done

# Deploy agents on different servers
# Server 1: connector-1
# Server 2: connector-2  
# Server 3: connector-3

# Create endpoint with multiple connectors
ibmcloud sat endpoint create \
  --connector onprem-connector-1,onprem-connector-2,onprem-connector-3 \
  --name ha-postgres-endpoint \
  --dest-hostname 192.168.1.50 \
  --dest-port 5432 \
  --source-protocol TCP
```

**Load Balancing**: IBM Cloud automatically load balances traffic across healthy connectors.

---

### Monitoring & Alerting

```bash
# Set up IBM Cloud Monitoring
ibmcloud ob monitoring config-create \
  --name connector-monitoring \
  --instance monitoring-instance

# Create alert for connector downtime
ibmcloud ob monitoring alert-create \
  --name connector-down-alert \
  --condition "satellite.connector.status = 0" \
  --duration 5m \
  --notify email:ops@company.com
```

---

### Backup & Disaster Recovery

```bash
# Backup connector configuration
ibmcloud sat connector agent-config \
  --connector my-onprem-connector \
  --output-file /backup/connector-config-$(date +%Y%m%d).json

# Backup endpoint configurations
ibmcloud sat endpoint ls --connector my-onprem-connector --output json \
  > /backup/endpoints-$(date +%Y%m%d).json

# Automate backups with cron
crontab -e
# Add:
# 0 2 * * * /scripts/backup-connector-config.sh
```

---

### Capacity Planning

**Connector Resource Requirements by Scale**:

| Endpoints | Concurrent Connections | vCPU | RAM | Network |
|-----------|------------------------|------|-----|---------|
| 1-10 | < 100 | 2 | 4GB | 100Mbps |
| 11-50 | 100-500 | 4 | 8GB | 1Gbps |
| 51-100 | 500-2000 | 8 | 16GB | 1Gbps |
| 100+ | 2000+ | 16 | 32GB | 10Gbps |

---

## 💰 Cost Optimization Tips

1. **Endpoint Consolidation**: Use wildcard endpoints for multiple services
   ```bash
   # Instead of separate endpoints, use one with wildcard
   --dest-hostname *.internal.corp
   ```

2. **Compression**: Enable for large data transfers
   ```bash
   --compression enabled
   ```

3. **Right-size Connectors**: Monitor usage and adjust resources

4. **Use Reserved Capacity**: For production workloads, commit to reserved pricing

---

## 📚 Additional Resources

### Documentation
- [IBM Cloud Satellite Documentation](https://cloud.ibm.com/docs/satellite)
- [Satellite Connector API Reference](https://cloud.ibm.com/apidocs/satellite)
- [IBM Cloud CLI Reference](https://cloud.ibm.com/docs/cli)

### Support
- **IBM Cloud Support**: Open a case in IBM Cloud Console
- **Community**: [IBM Cloud Community Forums](https://community.ibm.com)
- **Stack Overflow**: Tag with `ibm-cloud` and `satellite`

### Training
- IBM Cloud Satellite Learning Path
- IBM Cloud Hybrid Architecture Course

---

## ✅ Final Checklist

Before going to production, verify:

- [ ] Connector status: Connected with regular heartbeats
- [ ] All endpoints tested and accessible
- [ ] Security: TLS encryption verified
- [ ] Credentials: Stored in Secrets Manager
- [ ] Monitoring: Alerts configured
- [ ] High Availability: Multiple connectors deployed
- [ ] Backup: Configuration backed up
- [ ] Documentation: Endpoints documented for team
- [ ] Firewall Rules: Only required rules in place
- [ ] Performance Testing: Load tests completed
- [ ] Disaster Recovery: Recovery procedure tested
- [ ] Team Training: Operations team trained

---

## 🎉 Conclusion

You now have a fully functional IBM Cloud Satellite Connector deployment! Your on-premises resources are securely accessible from IBM Cloud without exposing them to the internet.

**What you achieved**:
- ✅ Secure tunnel from on-premises to IBM Cloud
- ✅ Exposed databases, APIs, and file shares
- ✅ No inbound firewall rules required
- ✅ Production-ready monitoring and alerting
- ✅ High availability setup

**Next Steps**:
1. Add more endpoints as needed
2. Integrate with CI/CD pipelines
3. Expand to other data centers
4. Implement advanced security policies

---

**Need Help?** 
- GitHub Issues: [Report an Issue](https://github.com/yourorg/satellite-guides)
- Email: cloud-support@company.com
- Slack: #ibm-cloud-satellite

**Made with ❤️ by the IBM Cloud Team**

---

*Last Updated: February 10, 2026*
*Version: 1.0*
