# 🛍️ Django E-Commerce Platform :
A full-stack e-commerce platform built with Django, featuring secure user authentication, product browsing, cart management, and order processing. The application includes an admin dashboard for product and inventory control, integrates with payment gateways for secure transactions, and uses optimized database queries for better performance and scalability.

![E-Commerce Banner](https://images.unsplash.com/photo-1555529669-e69e7aa0ba9a?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1600&q=80)
--- 

<div align="center">
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white">
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
</div>

## 🌟 Project Highlights :

### 🛠️ Core Functionality :
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 1.5rem; margin: 2rem 0;">
  
  <div style="background: #f8f9fa; padding: 1.5rem; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);">
    <h3>🔐 Secure Auth System :</h3>
    <p>Implemented Django's authentication system with password hashing, session management, and user role permissions</p>
  </div>
  
  <div style="background: #f8f9fa; padding: 1.5rem; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);">
    <h3>🛒 Smart Cart System :</h3>
    <p>Persistent shopping cart with session storage, quantity adjustment, and real-time price calculation</p>
  </div>
  
  <div style="background: #f8f9fa; padding: 1.5rem; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);">
    <h3>💳 PayTM Integration :</h3>
    <p>Secure payment processing with PayTM gateway including success/failure callbacks and order status updates</p>
  </div>
  
  <div style="background: #f8f9fa; padding: 1.5rem; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.1);">
    <h3>📊 Admin Dashboard :</h3>
    <p>Custom admin interface for product management, order tracking, and sales analytics</p>
  </div>
</div>

## 🏗️ Architecture Overview :

```mermaid
graph LR
    A[Client] --> B[Django Templates]
    B --> C[Django Views]
    C --> D[Django Models]
    D --> E[(PostgreSQL)]
    C --> F[Payment Gateway]
    C --> G[Email Service]
