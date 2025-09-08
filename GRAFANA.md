#Setup Monitoring Server Linux Menggunakan Grafana, Prometheus, Node Exporter

##Instalasi Node Exporter

1. Update system
```
dnf update -y
```

2. Install wget & tar
```
dnf install wget tar -y
```

3. Download node_exporter package
```
cd /opt
```

```
wget https://github.com/prometheus/node_exporter/releases/download/v1.9.1/node_exporter-1.9.1.linux-amd64.tar.gz
```

4. Extract node_exporter package
```
tar -xvzf node_exporter-1.9.1.linux-amd64.tar.gz
```

5. Create a system user
```
useradd --no-create-home --shell /bin/false node_exporter
```

6. Set permissions
```
chown -R node_exporter:node_exporter /opt/node_exporter-1.9.1.linux-amd64/node_exporter
```

7. Create node_exporter service file
```
vi /etc/systemd/system/node_exporter.service
```

```
[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/opt/node_exporter-1.9.1.linux-amd64/node_exporter

[Install]
WantedBy=multi-user.target
```

9. Reload daemon, start service, enable service, and verify service
```
systemctl daemon-reload && systemctl start node_exporter && systemctl enable node_exporter && systemctl status node_exporter
```

Jika firewall aktif
```
firewall-cmd --add-port=9100/tcp --permanent && firewall-cmd --reload
```

10. Akses Node Exporter via browser
http://<server-ip>:9100/metrics


## Instalasi Prometheus

1. Download Prometheus package
```
cd /opt
```

```
wget https://github.com/prometheus/prometheus/releases/download/v3.5.0/prometheus-3.5.0.linux-amd64.tar.gz
```

2. Extract Prometheus package
```
tar -xvzf prometheus-3.5.0.linux-amd64.tar.gz
```

3. Create a system user
```
useradd --no-create-home --shell /bin/false prometheus
```

4. Create directories
```
mkdir /etc/prometheus && chown prometheus:prometheus /etc/prometheus
```

```
mkdir /var/lib/prometheus && chown prometheus:prometheus /var/lib/prometheus
```

5. Move binaries and set permissions
```
cp /opt/prometheus-3.5.0.linux-amd64/prometheus /usr/local/bin/ && chown prometheus:prometheus /usr/local/bin/prometheus
```

```
cp /opt/prometheus-3.5.0.linux-amd64/promtool /usr/local/bin/ && chown prometheus:prometheus /usr/local/bin/promtool
```

6. Set permissions

```
chown -R prometheus:prometheus /etc/prometheus
```

7. Create main config
```
vi /etc/prometheus/prometheus.yml
```

```
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node_exporter"
    static_configs:
      - targets: ["localhost:9100"]
```

8. Create systemd service
```
vi /etc/systemd/system/prometheus.service
```

```
[Unit]
Description=Prometheus Monitoring
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus/

[Install]
WantedBy=multi-user.target
```

9. Start and enable
```
systemctl daemon-reload && systemctl start prometheus && systemctl enable prometheus && systemctl status prometheus
```

Jika firewall aktif
```
firewall-cmd --add-port=9090/tcp --permanent && firewall-cmd --reload
```

10. Akses Prometheus via browser
http://<server-ip>:9090


## Instalasi Grafana

1. Menambahkan repository Grafana
```
vi /etc/yum.repos.d/grafana.repo
```

```
[grafana]
name=Grafana
baseurl=https://packages.grafana.com/oss/rpm
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://packages.grafana.com/gpg.key
```

2. Install Grafana
```
dnf install grafana -y
```

3. Enable & Start Service
```
systemctl enable grafana-server && systemctl start grafana-server && systemctl status grafana-server
```

Jika firewall aktif
```
firewall-cmd --add-port=3000/tcp --permanent && firewall-cmd --reload
```

4. Akses Grafana via browser
http://<server-ip>:3000

Default login:

Username: admin

Password: admin (akan diminta ganti setelah login)