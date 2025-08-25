#!/bin/bash
set -euxo pipefail

# ---------- Update ----------
dnf -y update

# ---------- Core tools ----------
dnf -y install \
  java-21-amazon-corretto \
  maven \
  git \
  python3 \
  python3-pip \
  tar \
  curl \
  wget

# ---------- JMeter ----------
JMETER_VERSION=5.6.3
cd /opt
wget -q https://archive.apache.org/dist/jmeter/binaries/apache-jmeter-${JMETER_VERSION}.tgz
tar -xzf apache-jmeter-${JMETER_VERSION}.tgz
rm -f apache-jmeter-${JMETER_VERSION}.tgz
ln -sf /opt/apache-jmeter-${JMETER_VERSION}/bin/jmeter /usr/local/bin/jmeter

# ---------- Python libs ----------
pip3 install --upgrade pip
pip3 install numpy pandas scikit-learn matplotlib requests

# ---------- Docker & Compose ----------
dnf -y install docker docker-compose-plugin
systemctl enable docker
systemctl start docker
usermod -aG docker ec2-user || true

# ---------- InfluxDB + Grafana via docker compose ----------
mkdir -p /opt/perf-stack
cat >/opt/perf-stack/docker-compose.yml <<'YAML'
services:
  influxdb:
    image: influxdb:2.7
    container_name: influxdb
    restart: unless-stopped
    ports:
      - "8086:8086"
    volumes:
      - influxdb-data:/var/lib/influxdb2
    environment:
      DOCKER_INFLUXDB_INIT_MODE: setup
      DOCKER_INFLUXDB_INIT_USERNAME: admin
      DOCKER_INFLUXDB_INIT_PASSWORD: admin12345
      DOCKER_INFLUXDB_INIT_ORG: qa-org
      DOCKER_INFLUXDB_INIT_BUCKET: jmeter

  grafana:
    image: grafana/grafana:10.4.2
    container_name: grafana
    restart: unless-stopped
    depends_on:
      - influxdb
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin12345
    volumes:
      - grafana-data:/var/lib/grafana

volumes:
  influxdb-data:
  grafana-data:
YAML

# Start the stack
cd /opt/perf-stack
docker compose up -d

# ---------- Helpful symlinks and PATH ----------
echo 'export JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto' >> /etc/profile.d/qa-env.sh
echo 'export PATH=$PATH:/usr/local/bin' >> /etc/profile.d/qa-env.sh

# ---------- MOTD ----------
cat >/etc/motd <<'EOM'
QA AMI Base:
- Java 21 (Corretto), Maven, Git
- Python3 + pip (numpy/pandas/scikit-learn/matplotlib)
- JMeter 5.6.3 -> /usr/local/bin/jmeter
- Docker + Compose plugin
- InfluxDB 2 (port 8086), Grafana (port 3000)
NOTE: Open ports 3000 and 8086 in the Security Group if you need remote access.
EOM
