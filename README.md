
## Production-Grade Cloud Networking Project

### Enterprise VPC Design with Multi-Size Subnets & Controlled Internet Access

---

## 📌 Project Overview

This project demonstrates the **design and implementation of a production-grade AWS Virtual Private Cloud (VPC)** following **enterprise CIDR planning, subnet sizing, and controlled internet access principles**.

The goal was to design a **single scalable network** capable of supporting multiple workload types for years without redesign.

---

## 🎯 Objectives

* Design a **/16 VPC CIDR** for long-term scalability
* Create **6 subnets with unequal sizes** based on workload demand
* Implement **strict internet access control**
* Follow **enterprise route table architecture**
* Ensure the design is **secure, auditable, and expandable**

---

## 🧠 Business Use Case

This VPC represents a **shared enterprise cloud platform** hosting:

* Admin & Operations (Bastion access)
* Public ingress / Load Balancers
* Web tier services
* Application backend services
* Container platforms and internal tools
* Large shared internal services

The network is designed **once** and reused across multiple teams and services.

---

## 🏗️ Architecture Overview

* **One VPC** with `/16` CIDR
* **6 subnets** of different sizes
* **One Internet Gateway**
* **Two Route Tables**

  * Public Route Table
  * Private Route Table
* **No NAT Gateway** (intentional isolation)

---

## 🌐 VPC Design

| Component        | Value          |
| ---------------- | -------------- |
| VPC Name         | Enterprise-VPC |
| CIDR Block       | `10.0.0.0/16`  |
| Total IPs        | 65,536         |
| Internet Gateway | Enterprise-IGW |

---
<img width="602" height="269" alt="image" src="https://github.com/user-attachments/assets/ff9c3792-93c3-4419-af6d-986a1c76a622" />

<img width="602" height="228" alt="image" src="https://github.com/user-attachments/assets/f7356738-592f-496a-b4d5-d2a0a1d2dfbc" />

<img width="602" height="281" alt="image" src="https://github.com/user-attachments/assets/ad1ebf3a-ad40-489f-a6ed-c1b7c2dded61" />

## 🧮 Subnet Design & CIDR Allocation

### Subnet Planning Strategy

* **Largest subnets allocated first**
* Ensures:

  * No IP overlap
  * Correct CIDR boundaries
  * Future scalability
* All subnets fit cleanly inside the VPC CIDR

---

### Subnet CIDR Table

| Subnet Name | Purpose                  | CIDR  | Approx IPs | IP Range                  |
| ----------- | ------------------------ | ----- | ---------- | ------------------------- |
| Shared      | Large internal services  | `/19` | ~8,192     | `10.0.0.0 – 10.0.31.255`  |
| Platform    | Containers & tools       | `/20` | ~4,096     | `10.0.32.0 – 10.0.47.255` |
| App         | Application tier         | `/21` | ~2,048     | `10.0.48.0 – 10.0.55.255` |
| Web         | Web tier                 | `/22` | ~1,024     | `10.0.56.0 – 10.0.59.255` |
| Edge        | Ingress / Load Balancers | `/23` | ~512       | `10.0.60.0 – 10.0.61.255` |
| Admin       | Bastion / Ops            | `/24` | ~256       | `10.0.62.0 – 10.0.62.255` |


<img width="602" height="274" alt="image" src="https://github.com/user-attachments/assets/deffd691-44a6-4df0-90d3-05ca9cba83e6" />

<img width="602" height="265" alt="image" src="https://github.com/user-attachments/assets/ddc9fa39-7315-4209-82d7-6f39532648e0" />

<img width="602" height="119" alt="image" src="https://github.com/user-attachments/assets/d0381836-c7f2-4c44-b5f7-8c00b34795bc" />

<img width="602" height="248" alt="image" src="https://github.com/user-attachments/assets/59ff5701-a7b5-49b7-969c-781613721e4a" />

<img width="602" height="236" alt="image" src="https://github.com/user-attachments/assets/a2bb189a-875e-4c34-818b-ea4c44b5ce96" />

<img width="602" height="278" alt="image" src="https://github.com/user-attachments/assets/b1d91944-2137-45f5-a67a-49dab56049b1" />

<img width="602" height="161" alt="image" src="https://github.com/user-attachments/assets/0830108a-6501-45ca-870e-b60ce00203df" />

<img width="602" height="216" alt="image" src="https://github.com/user-attachments/assets/0f9e2691-167d-4d13-a120-8d9658b89ee2" />

<img width="602" height="161" alt="image" src="https://github.com/user-attachments/assets/0d10fe74-603f-4daf-bb65-8dbf57fcb2e4" />

<img width="602" height="261" alt="image" src="https://github.com/user-attachments/assets/c04fa1fe-ec2d-45b5-b6da-6efa234ed9aa" />

<img width="602" height="254" alt="image" src="https://github.com/user-attachments/assets/a5cb68c6-4775-47ce-92d3-93568a5f14e0" />

<img width="602" height="163" alt="image" src="https://github.com/user-attachments/assets/0ca49b9f-a695-4381-b1b3-8b33bf9f3b2d" />

<img width="602" height="249" alt="image" src="https://github.com/user-attachments/assets/3cb8c66b-eb32-490f-b31c-56573175728c" />

<img width="602" height="263" alt="image" src="https://github.com/user-attachments/assets/00f66f28-397f-4017-9d6c-3fc8c9ab3102" />

<img width="602" height="146" alt="image" src="https://github.com/user-attachments/assets/8a5e4d85-1e6c-42ee-b76b-69a903bcc0ff" />

<img width="602" height="257" alt="image" src="https://github.com/user-attachments/assets/2178a325-522d-45ea-8c96-45b0f489948e" />

<img width="602" height="200" alt="image" src="https://github.com/user-attachments/assets/28345931-4448-45b3-9405-1454124efe21" />

<img width="602" height="154" alt="image" src="https://github.com/user-attachments/assets/2eb21c1d-7c8d-47e7-8f5c-06f1b0f854b5" />


<img width="602" height="193" alt="image" src="https://github.com/user-attachments/assets/2553c37c-85ee-471e-9d3f-508051688e9a" />


---

## 🧮 How Subnets Were Calculated (Short & Clear)

| CIDR | Total IPs | Increment Rule                    |
| ---- | --------- | --------------------------------- |
| /19  | 8,192     | Increments of **32** in 3rd octet |
| /20  | 4,096     | Increments of **16**              |
| /21  | 2,048     | Increments of **8**               |
| /22  | 1,024     | Increments of **4**               |
| /23  | 512       | Increments of **2**               |
| /24  | 256       | Increments of **1**               |

### Example

* `/19` must start at:

  ```
  10.0.0.0
  10.0.32.0
  10.0.64.0
  ```

❌ `10.0.10.0/19` is invalid (not on a boundary)

---

## 🌍 Internet Gateway Configuration

* **One Internet Gateway** attached to the VPC
* Acts as the **only internet boundary**
* No direct internet access for private workloads


<img width="602" height="202" alt="image" src="https://github.com/user-attachments/assets/148855f4-ba2d-48df-b197-520094a7c1ae" />

<img width="602" height="173" alt="image" src="https://github.com/user-attachments/assets/4f71a4c4-dc44-47cb-a0e3-4c33c205a8d8" />

<img width="602" height="136" alt="image" src="https://github.com/user-attachments/assets/28920b80-99fe-483c-8e19-b2f562a67720" />

<img width="602" height="159" alt="image" src="https://github.com/user-attachments/assets/fdf435b7-f424-4340-8883-9ce648306b06" />


---

## 🧭 Route Table Architecture

### Public Route Table (`Public-RT`)

Used by:

* Admin Subnet
* Edge Subnet

Routes:

```
10.0.0.0/16 → local
0.0.0.0/0   → Internet Gateway
```
<img width="602" height="212" alt="image" src="https://github.com/user-attachments/assets/b0c6c72c-b38f-47e7-9a6a-6a3e891d6721" />

<img width="602" height="269" alt="image" src="https://github.com/user-attachments/assets/870bdc60-e5f9-46bb-bee7-54a8f82339cc" />

<img width="602" height="188" alt="image" src="https://github.com/user-attachments/assets/bbad25e5-c303-4e8b-bcc1-18f4f2726ab0" />


---

### Private Route Table (`Private-RT`)

Used by:

* Web
* App
* Platform
* Shared

Routes:

```
10.0.0.0/16 → local
```
<img width="602" height="273" alt="image" src="https://github.com/user-attachments/assets/52a794fc-b85d-458a-ae69-2884fd369d22" />

<img width="602" height="273" alt="image" src="https://github.com/user-attachments/assets/cfd89ed1-042b-446c-9cac-0b47632b8372" />



---

## 🔗 Route Table Associations

| Subnet   | Route Table |
| -------- | ----------- |
| Admin    | Public-RT   |
| Edge     | Public-RT   |
| Web      | Private-RT  |
| App      | Private-RT  |
| Platform | Private-RT  |
| Shared   | Private-RT  |

✔ Explicit associations
✔ No subnet uses the main route table

<img width="602" height="233" alt="image" src="https://github.com/user-attachments/assets/1c0c0d7b-0ada-4665-95e3-59601d3f2b60" />

<img width="602" height="263" alt="image" src="https://github.com/user-attachments/assets/2050901f-4c37-4c5a-97db-026f9edf1a7a" />

<img width="602" height="252" alt="image" src="https://github.com/user-attachments/assets/f3bef866-78ec-4730-b348-49192553ade0" />

<img width="602" height="252" alt="image" src="https://github.com/user-attachments/assets/5ec9ec66-f1f9-43da-a2cc-74b3058d63da" />


---

## 🔐 Security-Driven Network Behavior

| Subnet Type | Internet Access | Reason            |
| ----------- | --------------- | ----------------- |
| Public      | ✅ Allowed       | Route to IGW      |
| Private     | ❌ Blocked       | No default route  |
| Internal    | ✅ Allowed       | Local VPC routing |

> **Security Groups intentionally excluded** to keep focus on pure networking.

---

## 🧪 Validation & Testing

### Public Subnets

* Can access:

  * Internet
  * Internal VPC resources

<img width="602" height="250" alt="image" src="https://github.com/user-attachments/assets/1f1a0a5d-896b-470b-ad1a-98db9c9fade7" />

<img width="602" height="277" alt="image" src="https://github.com/user-attachments/assets/41cdef7f-9a25-4b8f-9397-05a677f260e2" />

<img width="602" height="234" alt="image" src="https://github.com/user-attachments/assets/e9b63bec-5d74-4b33-8557-9169a6ae95db" />



### Private Subnets

* Cannot access:

  * Internet
* Can access:

  * Internal VPC resources

<img width="602" height="263" alt="image" src="https://github.com/user-attachments/assets/c89f746b-1729-4f2d-b456-67b739f55292" />

<img width="602" height="272" alt="image" src="https://github.com/user-attachments/assets/55988700-49f9-4807-bce4-205aabb50c42" />

<img width="602" height="106" alt="image" src="https://github.com/user-attachments/assets/f4edd412-9e04-4049-a0cf-a22b58fd5a27" />

### Reason

* All subnets have local routing
* Only public subnets have IGW routes


---

## 🚨 Failure & Audit Scenarios

### 1️⃣ Internet Gateway Detached

* Public subnets lose internet
* Internal traffic unaffected

### 2️⃣ Private Subnet Associated with Public Route Table

* Subnet becomes public
* Major security violation
* Audit failure

### 3️⃣ Incorrect CIDR Boundary

* Causes overlap
* Breaks future subnet expansion
* May be rejected by AWS

---

## 📈 Scalability & Future Growth

This design supports:

* New AZ expansion
* Additional application tiers
* VPC peering
* Transit Gateway integration
* NAT Gateway (future upgrade)

No re-IP required.

---

##  Summary

> “This project demonstrates enterprise-level CIDR planning, subnet sizing, and controlled internet access using AWS VPC.
> The network is secure by design, scalable for future growth, and follows real-world production standards.”

---

## ✅ Project Status

✔ Completed
✔ Tested
✔ Production-ready

---

