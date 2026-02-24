# Algonquin Pet Store – Cloud Microservices Deployment (Azure) (LAB2)

## 🎥 Demo Video

- YouTube : https://youtu.be/qW_HrD9nc4E

This project demonstrates a cloud-based microservices architecture deployed on Microsoft Azure using three Virtual Machines:

- **store-front** (Vue.js frontend)
- **product-service** (Rust API)
- **order-service + RabbitMQ** (Node.js + message broker)

The system allows users to view products and place orders through a web frontend, with services communicating over HTTP and RabbitMQ.

---

## 🏗️ Architecture Overview

**Components:**
- **Frontend (store-front VM)**  
  Vue.js application served on port **8080**
- **Product Service (product-service VM)**  
  Rust API serving `/products` on port **3030**
- **Order Service (order-rabbitmq VM)**  
  Node.js API serving `/orders` on port **3000**  
  RabbitMQ management UI on port **15672**

**Communication Flow:**
- Frontend → Product Service (HTTP)
- Frontend → Order Service (HTTP)
- Order Service → RabbitMQ (AMQP)

---

## ☁️ Azure Resources

- 3 × Ubuntu 24.04 LTS Virtual Machines  
- Azure Virtual Network (VNet + Subnet)  
- Network Security Groups (NSGs) allowing:
  - 8080 (store-front)
  - 3030 (product-service)
  - 3000 (order-service)
  - 15672 (RabbitMQ UI)
  - 5672 (RabbitMQ broker)
  - 22 (SSH)

---

## 🚀 How to Run

### 1️⃣ Product Service (Rust)
```bash
cd ~/product-service
cargo run

- Video demo will be uploaded shortly.
- Environment variables configured on Azure VMs.
- RabbitMQ deployed on its own VM.
