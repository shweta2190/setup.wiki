# ---------- Base ----------
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive
SHELL ["/bin/bash", "-l", "-c"]

# ---------- OS deps ----------
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl wget unzip git gnupg lsb-release \
    build-essential software-properties-common \
    python3 python3-pip python3-venv \
    openjdk-21-jdk maven \
    chromium-browser chromium-chromedriver \
 && rm -rf /var/lib/apt/lists/*

# ---------- Java & Maven env ----------
ENV JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
ENV MAVEN_OPTS="-Xms256m -Xmx1024m"

# ---------- JMeter ----------
ARG JMETER_VERSION=5.6.3
WORKDIR /opt
RUN wget -q https://archive.apache.org/dist/jmeter/binaries/apache-jmeter-${JMETER_VERSION}.tgz \
 && tar -xzf apache-jmeter-${JMETER_VERSION}.tgz \
 && rm apache-jmeter-${JMETER_VERSION}.tgz \
 && ln -s /opt/apache-jmeter-${JMETER_VERSION}/bin/jmeter /usr/local/bin/jmeter

# ---------- Python libs (lightweight data/ML set) ----------
RUN pip3 install --no-cache-dir --upgrade pip \
 && pip3 install --no-cache-dir numpy pandas scikit-learn matplotlib requests

# (Optional) TensorFlow / PyTorch can make the image very large; install only if needed:
# RUN pip3 install --no-cache-dir tensorflow

# ---------- Non-root user ----------
RUN useradd -m -u 1000 dev
USER dev
WORKDIR /workspace

# ---------- Convenience checks ----------
#   java -version
#   mvn -version
#   git --version
#   jmeter --version
#   python3 --version
#   chromium-browser --version && chromedriver --version

# Default command (interactive shell)
CMD ["/bin/bash"]
