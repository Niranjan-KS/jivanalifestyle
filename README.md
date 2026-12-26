
# Jivana Lifestyle — Multi-Brand Commerce Platform

A full-stack furniture commerce and product customization
ecosystem connecting multiple brands through a unified
digital platform.

[![Live Website](https://img.shields.io/badge/Live-Website-2E7D32?style=for-the-badge)](https://jivanalifestyle.com)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)

## Project Overview

Jivana Lifestyle is a full-stack, multi-brand web
application designed to transform the furniture shopping
experience through interactive 3D visualization, product
customization and integrated customer services.

The platform connects multiple furniture brands under
a unified digital ecosystem, allowing customers to explore,
customize, save and manage products through a centralized
account.

## Brand Ecosystem

### Jivana Lifestyle

The centralized platform connecting brands, customer
accounts, product configurations and customer services.

### Haus of Avu

A premium furniture storefront featuring:

- Furniture collections and product exploration
- Interactive 3D product visualization
- Real-time product customization
- Image-based customization previews
- 3D furniture and space visualization
- Material and finish selection
- Saved product configurations
- Quotation requests

### Bauerkraft Shop

A configurable furniture component storefront featuring:

- Customizable furniture products
- Interactive product previews
- Material and finish configurations
- Product configuration management
- Product information and specifications
- Quotation requests

## Key Features

### Customer Account Management

- Centralized customer authentication
- Unified accounts across multiple brands
- Customer profile management
- Saved product configurations

### Product Discovery

- Multi-brand product catalogues
- Product information and specifications
- Product browsing and exploration

### Interactive Product Customization

- Interactive 3D product rendering
- Real-time customization previews
- Image-rendered product customization
- Material, colour and finish selection
- 3D furniture space visualization
- Product configuration management

### Commerce & Customer Services

- Shopping cart
- Wishlist management
- Favourite products
- Order tracking
- Quotation request workflow
- Customer-specific saved products

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Build Tool | Vite |
| Programming Language | JavaScript, Typescript |
| Backend | Node.js |
| Web Framework | Express.js |
| Database | PostgreSQL |
| API Architecture | REST APIs |
| Cloud Infrastructure | AWS |
| Backend Hosting | Amazon EC2 |
| Database Hosting | Amazon RDS |
| Static Hosting | Amazon S3 |
| Content Delivery | Amazon CloudFront |
| Product Visualization | Interactive 3D Web Rendering |
| Version Control | Git |

## System Architecture

```mermaid
flowchart TD
    U[Customers] --> J[Jivana Lifestyle]
    J --> H[Haus of Avu]
    J --> B[Bauerkraft Shop]

    H --> F[React and Vite Frontend]
    B --> F

    F --> V[3D and Image Visualization]
    F --> API[Node.js REST API]

    API --> A[Authentication]
    API --> P[Product Management]
    API --> C[Cart and Wishlist]
    API --> Q[Quotation Management]
    API --> O[Order Tracking]
    API --> PC[Product Configurations]

    A --> DB[(PostgreSQL)]
    P --> DB
    C --> DB
    Q --> DB
    O --> DB
    PC --> DB
```

## Cloud Infrastructure

```mermaid
flowchart LR
    U[Users] --> CF[Amazon CloudFront]
    CF --> S3[Amazon S3]
    CF --> EC2[Amazon EC2]
    S3 --> FE[React Frontend]
    EC2 --> API[Node.js Backend]
    API --> RDS[(Amazon RDS PostgreSQL)]
```

## Engineering Highlights

- Multi-brand application architecture
- Centralized customer identity management
- Persistent product customization configurations
- Relational database design
- Interactive 3D product experiences
- Integration of frontend and backend business workflows
- Cloud-based application deployment
- Scalable REST API architecture
- Responsive web application development

## Application Screenshots

### Jivana Lifestyle

![Jivana Lifestyle](screenshots/jivana-homepage.png)

### Haus of Avu

![Haus of Avu](screenshots/haus-of-avu.png)

### Bauerkraft Shop

![Bauerkraft Shop](screenshots/bauerkraft-shop.png)

### Interactive 3D Product Customization

![3D Customization](screenshots/3d-customization.png)

### Image-Based Customization

![Image Customization](screenshots/image-customization.png)

### 3D Space Visualization

![Space Visualization](screenshots/space-visualization.png)

### Cart and Customer Services

![Shopping Cart](screenshots/cart.png)

## My Contributions

- Full-stack application development
- Frontend architecture and implementation
- Backend REST API development
- PostgreSQL database architecture
- Multi-brand account integration
- Product customization system development
- Interactive 3D visualization integration
- Cart, wishlist and customer service workflows
- AWS infrastructure configuration
- Application deployment and maintenance
- Testing, debugging and performance optimization

## Project Status

**Live — Production Deployment**

Visit the platform:

https://jivanalifestyle.com

## Source Code Availability

This repository serves as a professional technical
case study and project showcase.

The original commercial application, proprietary assets
and production source code are not publicly distributed.

## Developer

**Niranjan K S**

Full Stack Software Engineer

Full Stack Development | Cloud Infrastructure |
Database Engineering | Interactive 3D Applications
