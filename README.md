# CST8915 Lab 1 – Algonquin Pet Store (12-Factor App)

## 🎥 Demo Video
YouTube (Unlisted):  
👉 https://youtube.com/watch?v=PLACEHOLDER_LINK  
*(Video will be added shortly)*

---

## 🔗 Service Repositories

- Store Front (Vue):  
  https://github.com/muhannadj27/store-front

- Order Service (Node.js):  
  https://github.com/muhannadj27/order-service

- Product Service (Rust):  
  https://github.com/muhannadj27/product-service

---

## 🧠 Reflection Questions

### 1. What changes did you make to the order-service and product-service to comply with the Configurations and Backing Services factors?

The order-service and product-service were updated to use environment variables for configuration such as service URLs and RabbitMQ connection strings instead of hard-coded values. This ensures the services can run in different environments without code changes. Backing services like RabbitMQ were treated as attached resources and accessed through environment configuration, following 12-Factor principles.

---

### 2. Why is it important to use environment variables instead of hard-coding configurations?

Using environment variables allows configuration to be separated from application code, making deployments more flexible and secure. This avoids exposing sensitive values in source code and allows the same application build to be deployed across multiple environments (development, staging, production) without modification.

---

### 3. Why is it important to have separate repositories for each microservice?

Separate repositories allow each microservice to be developed, deployed, and scaled independently. This improves maintainability, enables different teams to work in parallel, and prevents tight coupling between services. It also allows each service to evolve at its own pace without impacting others.

---

## 📝 Notes

- Video demo will be uploaded shortly.
- Environment variables configured on Azure VMs.
- RabbitMQ deployed on its own VM.
