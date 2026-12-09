# DevSecOps Lab – All 10 Experiments: Commands

GitHub username: `<github-username>`
Email: `<your-email>`
OS assumed: Ubuntu (Linux terminal). Windows pe ho to WSL2 / Ubuntu VM use karo.

---

## 0. One-time setup (sabse pehle ye karo)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl wget unzip zip openjdk-17-jdk maven nodejs npm python3 python3-pip

# Git identity
git config --global user.name "<github-username>"
git config --global user.email "<your-email>"
git config --global init.defaultBranch main
git config --global --list
```

> GitHub pe password se push ab nahi chalta. **Personal Access Token (PAT)** banao:
> GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate → tick `repo` (+ `workflow`).
> Push karte waqt password ki jagah wo token paste karna.

---

## EXPERIMENT 1 – Git basics (Portfolio website scenario)

```bash
# Project folder + files
mkdir portfolio-website && cd portfolio-website
echo "<html><body><h1>My Portfolio</h1></body></html>" > index.html
echo "body { font-family: Arial; }" > style.css
echo "# Portfolio Website" > README.md

# Initialize repo
git init
git status

# Add and commit
git add index.html style.css README.md      # ya: git add .
git status
git commit -m "Initial commit: add website files"
git log --oneline

# Feature branch for Projects section
git branch                                   # branches list
git checkout -b feature/projects             # naya branch banake switch
echo "<h2>Projects</h2><ul><li>Project 1</li><li>Project 2</li></ul>" > projects.html
git add projects.html
git commit -m "Add Projects section"

# Main pe wapas aake merge
git checkout main
git merge feature/projects
git log --oneline --graph --all

# Extra useful
git diff
git show HEAD
git branch -d feature/projects               # branch delete (merge ke baad)
```

---

## EXPERIMENT 2 – GitHub operations (sync local ↔ remote, Git cheat-sheet)

Pehle GitHub pe naya empty repo banao: `portfolio-website` (README/gitignore mat add karo).

```bash
cd portfolio-website

# Remote connect + push
git remote add origin https://github.com/<github-username>/portfolio-website.git
git remote -v
git branch -M main
git push -u origin main          # username: <github-username>, password: PAT token

# Feature branch push
git checkout -b feature/contact
echo "<h2>Contact</h2>" > contact.html
git add . && git commit -m "Add contact page"
git push -u origin feature/contact

# Clone (kisi aur folder me)
cd ~ && git clone https://github.com/<github-username>/portfolio-website.git clone-test

# Fetch / Pull
git fetch origin
git pull origin main
git pull --rebase origin main

# Cheat-sheet commands
git stash                         # changes temporarily save
git stash list
git stash pop
git tag v1.0
git tag -a v1.1 -m "Release 1.1"
git push origin --tags
git revert HEAD                   # last commit ko undo (naya commit banata hai)
git reset --soft HEAD~1           # commit undo, changes staged rahenge
git reset --hard HEAD~1           # commit + changes dono delete (careful!)
git restore <file>                # file ke changes discard
git rm <file>                     # file delete + stage
git mv old.html new.html          # rename
git blame index.html
git log --author="<github-username>" --oneline
echo "node_modules/" > .gitignore

# Pull Request: GitHub website pe feature/contact → main ka PR banao, merge karo.
# Phir local pe:
git checkout main && git pull origin main
```

**Merge conflict demo (optional):**
```bash
git checkout -b b1 && echo "line from b1" > c.txt && git add . && git commit -m "b1"
git checkout main && echo "line from main" > c.txt && git add . && git commit -m "main"
git merge b1          # CONFLICT aayega
# c.txt manually edit karo (<<<<, ====, >>>> hatao)
git add c.txt && git commit -m "Resolve conflict"
```

---

## JENKINS INSTALL (Exp 3, 4, 5, 10 ke liye)

```bash
sudo apt install -y fontconfig openjdk-17-jre
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins

# Initial admin password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Browser: `http://localhost:8080` → password paste → "Install suggested plugins" → admin user banao.
Plugins (Manage Jenkins → Plugins): **Git, Pipeline, Maven Integration, JUnit, Docker Pipeline, GitHub**.
Tools (Manage Jenkins → Tools): JDK (`/usr/lib/jvm/java-17-openjdk-amd64`) aur Maven add karo.

Docker se Jenkins ko build chalane ke liye (Exp 10):
```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

---

## EXPERIMENT 3 – Jenkins Pipeline: Scripted + Declarative

Jenkins → New Item → name `declarative-demo` → **Pipeline** → OK → Pipeline script me paste karo → Build Now.

**Declarative:**
```groovy
pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/<github-username>/portfolio-website.git'
            }
        }
        stage('Build') {
            steps { echo 'Building project...' }
        }
        stage('Test') {
            steps { echo 'Running tests...' }
        }
        stage('Deploy') {
            steps { echo 'Deploying...' }
        }
    }
    post {
        success { echo 'Pipeline SUCCESS' }
        failure { echo 'Pipeline FAILED' }
    }
}
```

**Scripted** (alag item `scripted-demo`):
```groovy
node {
    stage('Checkout') {
        git branch: 'main', url: 'https://github.com/<github-username>/portfolio-website.git'
    }
    stage('Build') {
        echo 'Building project...'
        sh 'ls -la'
    }
    stage('Test') {
        echo 'Running tests...'
    }
    stage('Deploy') {
        echo 'Deploying...'
    }
}
```

> Tip: Jenkinsfile repo me daal ke "Pipeline script from SCM" bhi use kar sakte ho.

---

## EXPERIMENT 4 – Jenkins + Maven + Selenium tests

```bash
# Chrome install (headless tests ke liye)
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome-stable_current_amd64.deb

# Maven project
mkdir -p ~/selenium-maven && cd ~/selenium-maven
mvn archetype:generate -DgroupId=com.demo -DartifactId=selenium-test \
  -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
cd selenium-test
```

**pom.xml** (dependencies + plugin; purani file replace karo):
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.demo</groupId>
  <artifactId>selenium-test</artifactId>
  <version>1.0</version>
  <properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
  <dependencies>
    <dependency>
      <groupId>org.seleniumhq.selenium</groupId>
      <artifactId>selenium-java</artifactId>
      <version>4.21.0</version>
    </dependency>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>5.10.2</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.2.5</version>
      </plugin>
    </plugins>
  </build>
</project>
```

**src/test/java/com/demo/GoogleTest.java:**
```java
package com.demo;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertTrue;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;

public class GoogleTest {
    @Test
    void titleTest() {
        ChromeOptions o = new ChromeOptions();
        o.addArguments("--headless=new", "--no-sandbox", "--disable-dev-shm-usage");
        WebDriver driver = new ChromeDriver(o);   // Selenium Manager driver khud download karta hai
        try {
            driver.get("https://www.google.com");
            System.out.println("Title: " + driver.getTitle());
            assertTrue(driver.getTitle().contains("Google"));
        } finally {
            driver.quit();
        }
    }
}
```

```bash
# Default App.java / AppTest.java hata do agar error aaye
rm -f src/test/java/com/demo/AppTest.java
mvn clean test
```

**Jenkins me:** New Item → Freestyle project → Build step "Invoke top-level Maven targets" → Goals: `clean test`
(project ko GitHub pe push karke Source Code Management = Git me URL do, ya "Execute shell": `cd /home/<user>/selenium-maven/selenium-test && mvn clean test`).
Post-build Action: **Publish JUnit test result report** → `target/surefire-reports/*.xml`.

**Pipeline version:**
```groovy
pipeline {
    agent any
    tools { maven 'Maven3' }   // Tools me jo naam diya
    stages {
        stage('Checkout') { steps { git branch: 'main', url: 'https://github.com/<github-username>/selenium-test.git' } }
        stage('Test') { steps { sh 'mvn clean test' } }
    }
    post { always { junit 'target/surefire-reports/*.xml' } }
}
```

---

## EXPERIMENT 5 – Jenkins: automated test + deploy (Java/Web app, Selenium/JUnit)

```bash
mkdir -p ~/webapp-demo && cd ~/webapp-demo
mvn archetype:generate -DgroupId=com.demo -DartifactId=webapp \
  -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false
cd webapp
# pom.xml me junit-jupiter dependency + maven-surefire-plugin (Exp 4 jaisa) add karo
mvn clean package            # target/webapp.war banega

# Tomcat install (deploy target)
sudo apt install -y tomcat10
sudo systemctl enable --now tomcat10
# Tomcat default port 8080 = Jenkins se clash! Port badlo:
sudo sed -i 's/port="8080"/port="8081"/' /etc/tomcat10/server.xml
sudo systemctl restart tomcat10
```

**Jenkinsfile (test + deploy):**
```groovy
pipeline {
    agent any
    tools { maven 'Maven3' }
    stages {
        stage('Checkout') { steps { git branch: 'main', url: 'https://github.com/<github-username>/webapp.git' } }
        stage('Build')    { steps { sh 'mvn clean package -DskipTests' } }
        stage('Test')     { steps { sh 'mvn test' } post { always { junit 'target/surefire-reports/*.xml' } } }
        stage('Deploy')   {
            steps {
                sh 'sudo cp target/*.war /var/lib/tomcat10/webapps/webapp.war'
                sh 'sudo systemctl restart tomcat10'
            }
        }
    }
}
```
```bash
# Jenkins ko sudo (sirf lab ke liye) dena ho to:
echo "jenkins ALL=(ALL) NOPASSWD: /bin/cp, /bin/systemctl" | sudo tee /etc/sudoers.d/jenkins
```
Check: browser me `http://localhost:8081/webapp/`

---

## DOCKER INSTALL (Exp 6, 7, 8, 9, 10)

```bash
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker                    # ya logout/login
docker --version
docker run hello-world
```

---

## EXPERIMENT 6 – Docker architecture, lifecycle, custom image (Dockerfile)

```bash
docker version
docker info                       # client / daemon / registry info

# Images
docker pull nginx
docker images
docker image inspect nginx
docker rmi nginx                  # image delete

# Container lifecycle: create → start → pause → stop → remove
docker create --name web1 nginx
docker start web1
docker ps                         # running
docker ps -a                      # all
docker pause web1 && docker unpause web1
docker stop web1
docker restart web1
docker logs web1
docker exec -it web1 bash
docker inspect web1
docker stats --no-stream
docker rm -f web1

# Custom image
mkdir ~/docker-demo && cd ~/docker-demo
cat > app.py <<'EOF'
from http.server import SimpleHTTPRequestHandler, HTTPServer
print("Server running on 5000")
HTTPServer(("0.0.0.0", 5000), SimpleHTTPRequestHandler).serve_forever()
EOF
echo "<h1>Hello from Docker - <github-username></h1>" > index.html

cat > Dockerfile <<'EOF'
FROM python:3.12-slim
WORKDIR /app
COPY app.py index.html /app/
EXPOSE 5000
CMD ["python", "app.py"]
EOF

docker build -t myapp:1.0 .
docker run -d --name myapp -p 5000:5000 myapp:1.0
curl http://localhost:5000
docker history myapp:1.0
```

---

## EXPERIMENT 7 – Containers for different apps & OS + Docker Hub

```bash
# Web server
docker run -d --name nginx-app -p 8082:80 nginx
curl http://localhost:8082

# Database
docker run -d --name mysql-db -e MYSQL_ROOT_PASSWORD=root123 -p 3306:3306 mysql:8
docker exec -it mysql-db mysql -uroot -proot123 -e "show databases;"

# Different OS containers
docker run -it --rm ubuntu:22.04 bash        # andar: cat /etc/os-release ; exit
docker run -it --rm alpine sh                # cat /etc/os-release ; exit
docker run -it --rm debian bash
docker run -it --rm centos:7 bash            # agar available na ho to rockylinux:9 use karo

# Python / Node
docker run --rm python:3.12 python -c "print('Hello from Python container')"
docker run --rm node:20 node -e "console.log('Hello from Node container')"

# Volumes & networks
docker volume create mydata
docker run -d --name vol-test -v mydata:/data alpine sleep 3600
docker network create mynet
docker run -d --name n1 --network mynet nginx

# Docker Hub pe upload (hub.docker.com pe account banao)
docker login
docker tag myapp:1.0 <dockerhub-username>/myapp:1.0
docker push <dockerhub-username>/myapp:1.0
docker pull <dockerhub-username>/myapp:1.0

# Docker Compose (optional)
cat > docker-compose.yml <<'EOF'
services:
  web:
    image: nginx
    ports: ["8083:80"]
  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: root123
EOF
docker compose up -d && docker compose ps && docker compose down

# Cleanup
docker stop $(docker ps -q); docker system prune -a -f
```

---

## EXPERIMENT 8 – Snyk (SCA/code security) + SonarQube (SAST)

### 8A. Snyk
Account: https://snyk.io (GitHub se sign up).
```bash
sudo npm install -g snyk
snyk auth                                  # browser khulega, authorize karo
# ya token se: snyk auth <API_TOKEN>

# Vulnerable demo app
git clone https://github.com/snyk-labs/nodejs-goof.git
cd nodejs-goof
npm install
snyk test                                  # dependency vulnerabilities
snyk code test                             # source code (SAST) – Snyk Code settings me enable karna padta hai
snyk test --json > snyk-report.json
snyk monitor                               # dashboard pe report
snyk container test nginx                  # docker image scan
```

### 8B. SonarQube
```bash
sudo sysctl -w vm.max_map_count=524288
sudo sysctl -w fs.file-max=131072

docker run -d --name sonarqube -p 9000:9000 sonarqube:community
docker logs -f sonarqube          # "SonarQube is operational" aane tak ruko
```
Browser: `http://localhost:9000` → login `admin` / `admin` → new password set karo.
My Account → Security → **Generate Token** (copy karo).
Create Project → manually → key `demo-app`.

```bash
# Sonar Scanner CLI
cd ~ && wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-5.0.1.3006-linux.zip
unzip sonar-scanner-cli-5.0.1.3006-linux.zip
sudo mv sonar-scanner-5.0.1.3006-linux /opt/sonar-scanner
sudo ln -s /opt/sonar-scanner/bin/sonar-scanner /usr/local/bin/sonar-scanner

# Scan (nodejs-goof folder me)
cd ~/nodejs-goof
sonar-scanner \
  -Dsonar.projectKey=demo-app \
  -Dsonar.sources=. \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.token=<YOUR_TOKEN>
```
Result: SonarQube dashboard pe Bugs, Vulnerabilities, Code Smells, Security Hotspots dekho (screenshot lo).

**Maven project ke liye:**
```bash
mvn clean verify sonar:sonar -Dsonar.projectKey=demo-app \
  -Dsonar.host.url=http://localhost:9000 -Dsonar.token=<YOUR_TOKEN>
```

---

## EXPERIMENT 9 – Threat Modeling with OWASP Threat Dragon

**Option A (sabse easy): Desktop app**
```bash
# https://github.com/OWASP/threat-dragon/releases se latest .AppImage download karo
chmod +x ThreatDragon-*.AppImage
./ThreatDragon-*.AppImage --no-sandbox
```

**Option B: Docker (web version)**
```bash
docker pull owasp/threat-dragon:stable
docker run -d --name threatdragon -p 3000:3000 \
  -e ENCRYPTION_JWT_SIGNING_KEY=$(openssl rand -hex 16) \
  -e ENCRYPTION_JWT_REFRESH_SIGNING_KEY=$(openssl rand -hex 16) \
  -e ENCRYPTION_KEYS='[{"isPrimary":true,"id":0,"value":"'$(openssl rand -hex 16)'"}]' \
  owasp/threat-dragon:stable
# Browser: http://localhost:3000   (Local Session / GitHub login)
# Agar env error aaye to Option A ya https://www.threatdragon.com demo use karo
```

**Lab me karna hai (GUI steps):**
1. New model (title: `Online Shopping App`, STRIDE).
2. Diagram me add: External Actor (User), Process (Web Server), Process (API), Data Store (Database), Data Flows (HTTPS, SQL).
3. Trust Boundary draw karo (Internet | DMZ | Internal network).
4. Har element pe click → **Add Threat** (Spoofing, Tampering, Repudiation, Info Disclosure, DoS, Elevation of Privilege) + mitigation likho.
5. Model ko JSON me save/export + report print (PDF).

---

## EXPERIMENT 10 – Micro Project: End-to-end DevOps workflow

Flow: **Git/GitHub → Jenkins (CI/CD + test) → Docker → Ansible deploy → Prometheus monitoring → Terraform infra (AWS/GCP/Azure)**

### Step 1 – App + Git/GitHub
```bash
mkdir ~/devops-project && cd ~/devops-project
mkdir app tests

cat > app/app.py <<'EOF'
from flask import Flask
app = Flask(__name__)

@app.route("/")
def home():
    return "DevOps Project - <github-username>"

@app.route("/health")
def health():
    return "OK"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
EOF

echo "flask==3.0.3
pytest==8.2.0
prometheus-flask-exporter==0.23.1" > requirements.txt

cat > tests/test_app.py <<'EOF'
import sys, os
sys.path.insert(0, os.path.join(os.path.dirname(__file__), "..", "app"))
from app import app

def test_home():
    c = app.test_client()
    r = c.get("/")
    assert r.status_code == 200

def test_health():
    assert app.test_client().get("/health").data == b"OK"
EOF

cat > Dockerfile <<'EOF'
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ .
EXPOSE 5000
CMD ["python", "app.py"]
EOF

git init && git add . && git commit -m "Initial DevOps project"
git branch -M main
git remote add origin https://github.com/<github-username>/devops-project.git
git push -u origin main
```
(Pehle GitHub pe `devops-project` repo banao.)

### Step 2 – Local test
```bash
pip3 install -r requirements.txt --break-system-packages
pytest -v
docker build -t devops-app:1.0 .
docker run -d --name devops-app -p 5000:5000 devops-app:1.0
curl localhost:5000
```

### Step 3 – Jenkinsfile (CI/CD + testing + Docker)
Repo root me `Jenkinsfile` banao:
```groovy
pipeline {
    agent any
    environment {
        IMAGE = "<dockerhub-username>/devops-app"
        TAG   = "${BUILD_NUMBER}"
    }
    stages {
        stage('Checkout') { steps { git branch: 'main', url: 'https://github.com/<github-username>/devops-project.git' } }
        stage('Install & Test') {
            steps {
                sh 'python3 -m venv venv && . venv/bin/activate && pip install -r requirements.txt && pytest -v --junitxml=report.xml'
            }
            post { always { junit 'report.xml' } }
        }
        stage('Docker Build') { steps { sh 'docker build -t $IMAGE:$TAG -t $IMAGE:latest .' } }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'U', passwordVariable: 'P')]) {
                    sh 'echo $P | docker login -u $U --password-stdin'
                    sh 'docker push $IMAGE:$TAG && docker push $IMAGE:latest'
                }
            }
        }
        stage('Deploy with Ansible') {
            steps { sh 'ansible-playbook -i ansible/inventory.ini ansible/deploy.yml' }
        }
    }
}
```
Jenkins → Manage Credentials → Add → Username/Password → ID: `dockerhub` (Docker Hub login).
Pipeline job → "Pipeline script from SCM" → Git → repo URL → Script Path `Jenkinsfile`.
Auto-trigger: GitHub repo → Settings → Webhooks → `http://<public-ip>:8080/github-webhook/` (ya Poll SCM: `H/2 * * * *`).

### Step 4 – Ansible deployment
```bash
sudo apt install -y ansible
mkdir -p ~/devops-project/ansible && cd ~/devops-project/ansible

cat > inventory.ini <<'EOF'
[web]
localhost ansible_connection=local
# remote server ke liye:
# 192.168.1.10 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/key.pem
EOF

cat > deploy.yml <<'EOF'
---
- name: Deploy DevOps app
  hosts: web
  become: yes
  tasks:
    - name: Install Docker
      apt:
        name: docker.io
        state: present
        update_cache: yes

    - name: Start Docker
      service:
        name: docker
        state: started
        enabled: yes

    - name: Remove old container
      shell: docker rm -f devops-app || true

    - name: Pull latest image
      shell: docker pull <dockerhub-username>/devops-app:latest

    - name: Run container
      shell: docker run -d --name devops-app -p 5000:5000 <dockerhub-username>/devops-app:latest
EOF

ansible all -i inventory.ini -m ping
ansible-playbook -i inventory.ini deploy.yml --check     # dry-run
ansible-playbook -i inventory.ini deploy.yml
```
> Jenkins ko `sudo` password-less chahiye: `echo "jenkins ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/jenkins-all` (sirf lab).

### Step 5 – Prometheus monitoring
```bash
mkdir -p ~/devops-project/monitoring && cd ~/devops-project/monitoring

cat > prometheus.yml <<'EOF'
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ['localhost:9090']
  - job_name: node
    static_configs:
      - targets: ['localhost:9100']
  - job_name: devops-app
    static_configs:
      - targets: ['localhost:5000']
EOF

# Node exporter (system metrics)
docker run -d --name node-exporter --net=host prom/node-exporter

# Prometheus
docker run -d --name prometheus --net=host \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml prom/prometheus

# Grafana (optional dashboard)
docker run -d --name grafana -p 3000:3000 grafana/grafana
```
App me metrics expose karne ke liye `app.py` me ye 2 line add karo (import ke baad, `app = Flask...` ke niche):
```python
from prometheus_flask_exporter import PrometheusMetrics
metrics = PrometheusMetrics(app)       # /metrics endpoint ban jata hai
```
Browser: Prometheus `http://localhost:9090` → Status → Targets (sab UP hone chahiye). Query try karo: `up`, `node_cpu_seconds_total`, `flask_http_request_total`.
Alert rule (optional) `alerts.yml`:
```yaml
groups:
- name: basic
  rules:
  - alert: AppDown
    expr: up{job="devops-app"} == 0
    for: 1m
    labels: { severity: critical }
    annotations: { summary: "App is down" }
```

### Step 6 – Terraform (cloud infra)
```bash
# Install
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform
terraform -version
```

**AWS example** – `~/devops-project/terraform/main.tf`:
```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}

provider "aws" {
  region = "ap-south-1"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags = { Name = "devops-vpc" }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true
}

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route_table" "rt" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }
}

resource "aws_route_table_association" "a" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.rt.id
}

resource "aws_security_group" "web" {
  vpc_id = aws_vpc.main.id
  ingress { from_port = 22   to_port = 22   protocol = "tcp" cidr_blocks = ["0.0.0.0/0"] }
  ingress { from_port = 5000 to_port = 5000 protocol = "tcp" cidr_blocks = ["0.0.0.0/0"] }
  egress  { from_port = 0    to_port = 0    protocol = "-1"  cidr_blocks = ["0.0.0.0/0"] }
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

resource "aws_instance" "app" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = "t2.micro"
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web.id]
  tags = { Name = "devops-app-server" }
}

resource "aws_s3_bucket" "storage" {
  bucket = "devops-project-<unique-name>-bucket-001"   # unique naam rakho
}

output "public_ip" {
  value = aws_instance.app.public_ip
}
```
```bash
# AWS CLI credentials
sudo apt install -y awscli      # ya: sudo snap install aws-cli --classic
aws configure                   # Access Key, Secret, region: ap-south-1

cd ~/devops-project/terraform
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply -auto-approve
terraform output
terraform show
terraform destroy -auto-approve   # lab ke baad zaroor destroy (billing se bachne ke liye)
```

**GCP chahiye to** (provider block + VM):
```hcl
provider "google" {
  project = "<PROJECT_ID>"
  region  = "asia-south1"
  zone    = "asia-south1-a"
}

resource "google_compute_instance" "vm" {
  name         = "devops-vm"
  machine_type = "e2-micro"
  boot_disk { initialize_params { image = "ubuntu-os-cloud/ubuntu-2204-lts" } }
  network_interface {
    network = "default"
    access_config {}
  }
}
```
```bash
gcloud auth application-default login
```

### Step 7 – Final push
```bash
cd ~/devops-project
git add .
git commit -m "Add Jenkinsfile, Ansible, Monitoring, Terraform"
git push origin main
```
Screenshots lena mat bhulna: Jenkins pipeline stage view, Docker Hub image, Prometheus targets, `terraform apply` output, running app URL.

---

## Quick Troubleshooting

| Problem | Fix |
|---|---|
| `permission denied` docker | `sudo usermod -aG docker $USER && newgrp docker` |
| Jenkins me docker permission | `sudo usermod -aG docker jenkins && sudo systemctl restart jenkins` |
| Port already in use | `sudo lsof -i :8080` ya container ka port badlo (`-p 8090:80`) |
| Git push auth failed | Password ki jagah PAT token use karo |
| SonarQube start nahi ho raha | `sudo sysctl -w vm.max_map_count=524288` (min 4GB RAM chahiye) |
| Maven/Selenium Chrome error | `--headless=new --no-sandbox` options lagao |
| Terraform billing | Kaam ke baad `terraform destroy` |
