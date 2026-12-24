<div align="center">

# 📊 AWS EC2 Monitoring & Alerting

### Automated CPU and health monitoring with email alerts

**Amazon EC2 · Amazon CloudWatch · Amazon SNS**

[Overview](#-overview) • [Architecture](#️-architecture) • [Configuration](#️-configuration) • [Setup](#-setup) • [Results](#-test-results) • [Screenshots](#-screenshots)

</div>

---

## 📌 Overview

This project monitors an EC2 instance with **Amazon CloudWatch**. When CPU usage is high or a status check fails, **Amazon SNS** sends an email alert.

- ⚡ High CPU alarm (above 70%)
- ❤️ Instance health alarm
- 📧 Email notifications
- 📈 CloudWatch dashboard

## 🏗️ Architecture

```mermaid
flowchart LR
    EC2["🖥️ EC2 Instance"] -->|Metrics| CW["📊 CloudWatch"]
    CW --> A1["🔥 High-alert-alarm"]
    CW --> A2["❤️ Instance-health-alarm"]
    A1 --> SNS["📨 SNS Topic: Alerts"]
    A2 --> SNS
    SNS -->|Email| U["👤 User"]
    CW --> D["📈 Dashboard"]

    classDef ec2 fill:#FF9900,stroke:#232F3E,color:#000
    classDef cw fill:#E7157B,stroke:#232F3E,color:#fff
    classDef sns fill:#8C4FFF,stroke:#232F3E,color:#fff
    class EC2 ec2
    class CW,A1,A2,D cw
    class SNS sns
```

## ⚙️ Configuration

| Resource | Setting |
|---|---|
| 🌍 Region | us-east-1 (N. Virginia) |
| 🖥️ EC2 instance | `Monitering-server`, t3.micro, Amazon Linux 2023 |
| 🔐 Security group | SSH (22) from my IP only |
| 📨 SNS topic | `Alerts` (Standard, email subscription) |

| Alarm | Metric | Statistic | Period | Condition |
|---|---|---|---|---|
| `High-alert-alarm` | `CPUUtilization` | Average | 5 min | > 70 |
| `Instance-health-alarm` | `StatusCheckFailed` | Maximum | 5 min | >= 1 |

## 🚀 Setup

1. Launch the EC2 instance.
2. Create the SNS topic, add an email subscription and confirm it.
3. Create both CloudWatch alarms with the SNS topic as the notification target.
4. Add the metrics to a CloudWatch dashboard.

## 🧪 Testing

```bash
sudo yum install stress-ng -y
stress-ng --cpu 8 --io 4 --vm 2 --vm-bytes 128m --timeout 10m
```

## ✅ Test Results

| Test | Result |
|---|---|
| SNS subscription | ✅ Confirmed |
| CPU alarm | ✅ Triggered at 85.72% average |
| Email alert | ✅ Received on 24 Dec 2026, 18:11 IST |
| Recovery | ✅ Alarm returned to OK after the test |
| Health check | ✅ Stayed OK |

> **Flow:** `OK` ➜ CPU load ➜ `ALARM` ➜ Email ➜ load ends ➜ `OK`

## 📸 Screenshots

### 1️⃣ EC2 instance
<p align="center">
  <img src="Image%2024-12-26%20at%205.56%E2%80%AFPM.png" alt="1️⃣ EC2 instance" width="900">
  <br><em>Instance running with status checks passed</em>
</p>

### 2️⃣ SNS subscription
<p align="center">
  <img src="Screenshot%202026-12-24%20at%206.08.08%E2%80%AFPM.png" alt="2️⃣ SNS subscription" width="900">
  <br><em>Email subscription confirmed</em>
</p>

### 3️⃣ CPU stress test
<p align="center">
  <img src="Screenshot%202026-12-24%20at%206.08.08%E2%80%AFPM.png" alt="2️⃣ SNS subscription" width="900">
  <br><em>Generating load with stress-ng</em>
</p>

### 4️⃣ Alarm triggered
<p align="center">
  <img src="Screenshot%202026-12-24%20at%206.19.12%E2%80%AFPM.png" alt="5️⃣ CPU graph" width="900">
  <br><em>High CPU alarm in ALARM state</em>
</p>

### 5️⃣ CPU graph
<p align="center">
  <img src="Screenshot%202026-12-24%20at%206.24.38%E2%80%AFPM.png" alt="6️⃣ Email alert" width="900">
  <br><em>CPU crossing the 70% threshold and recovering</em>
</p>

### 6️⃣ Email alert
<p align="center">
  <img src="Screenshot%202026-12-24%20at%206.13.22%E2%80%AFPM.png" alt="3️⃣ CPU stress test" width="900">
  <br><em>Notification sent by Amazon SNS</em>
</p>

### 7️⃣ Dashboard
<p align="center">
  <img src="Screenshot%202026-12-24%20at%206.15.46%E2%80%AFPM.png" alt="4️⃣ Alarm triggered" width="900">
  <br><em>CPU and status check metrics</em>
</p>

<img src="Screenshot%202026-12-24%20at%206.05.02%E2%80%AFPM.png" alt="1️⃣ EC2 instance" width="900">

## 🧹 Cleanup

To avoid charges, terminate the EC2 instance, then delete the alarms, dashboard and SNS topic.

---

<div align="center">

**👤 Vishal Dipak Bhalekar**<br>
AWS Cloud & DevOps, Fortune Cloud Technology, Pune

⭐ If you found this useful, give the repository a star!

</div>
