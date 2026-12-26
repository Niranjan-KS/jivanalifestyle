
<h1 align="center">Jivana Lifestyle</h1>

<h3 align="center">
  Multi-Brand Commerce & Product Customization Ecosystem
</h3>

<p align="center">
  A full-stack furniture commerce platform combining
  centralized customer identity, independent brand
  storefronts and interactive product visualization.
</p>

<p align="center">
  <a href="https://jivanalifestyle.com">
    <img src="https://img.shields.io/badge/Live-Visit_Website-2E7D32?style=for-the-badge" />
  </a>
  <img src="https://img.shields.io/badge/Status-Live_Production-success?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" />
</p>

---

## Project Overview

Jivana Lifestyle is a full-stack, multi-brand furniture
commerce and product customization ecosystem designed
to deliver an integrated digital shopping experience.

The platform connects multiple furniture brands through
a centralized Jivana account, shared backend services
and a unified PostgreSQL database.

Each brand maintains its own independent product
catalogue, shopping cart, wishlist, favourites and
product customization workflows while sharing the
centralized customer identity system.

The application combines conventional commerce
functionalities with interactive 3D product rendering,
image-based customization and furniture space
visualization.

It also provides centralized order tracking and
restricted business services for authorized
Giardina accounts.

The entire application is deployed using Amazon EC2
and Amazon RDS.

**Live Application:** https://jivanalifestyle.com

---

## Brand Ecosystem

### Jivana Lifestyle

The central platform connecting customers, brands
and business services within a unified digital
ecosystem.

### Haus of Avu

A premium furniture storefront offering interactive
furniture customization, product visualization and
3D space experiences.

### Bauerkraft Shop

A configurable furniture product storefront offering
interactive product customization, material and
finish selection, and independent shopping workflows.

### Giardina Account Services

Account-restricted business services accessible
through the Jivana Lifestyle platform, including
Quotation Management and Know the Product.

---

## Key Features

### 1. Centralized Jivana Account

- Unified customer authentication
- Single customer identity across multiple brands
- Centralized account management
- Cross-brand account access
- Account-based service authorization
- Persistent customer-specific configurations

Customers can access Haus of Avu and Bauerkraft
Shop using the same Jivana account.

### 2. Jivana Lifestyle Services

- Centralized customer account management
- Centralized order tracking
- Access to multiple brand storefronts
- Account-based access to business services

### 3. Giardina Account Services

The following services are exclusively available
to authorized Giardina accounts:

- Quotation Management
- Know the Product

Access to these services is managed through
the centralized Jivana authentication and
authorization system.

### 4. Haus of Avu

- Premium furniture product catalogue
- Detailed product information
- Independent shopping cart
- Independent wishlist
- Favourite products
- Interactive 3D furniture customization
- Image-rendered product customization
- Material, colour and finish selection
- Saved product configurations
- Interactive 3D furniture space visualization
- Brand-specific customer shopping experience

### 5. Bauerkraft Shop

- Configurable furniture product catalogue
- Detailed product specifications
- Independent shopping cart
- Independent wishlist
- Favourite products
- Interactive product customization
- Material and finish configuration
- Product visualization and previews
- Saved product configurations
- Brand-specific customer shopping experience

---

## Feature Distribution

| Feature | Jivana | Haus of Avu | Bauerkraft |
|---|---|---|---|
| Authentication | Centralized | Shared | Shared |
| Customer Accounts | Centralized | Shared | Shared |
| Order Tracking | Centralized | — | — |
| Quotation Management | Giardina Only | — | — |
| Know the Product | Giardina Only | — | — |
| Product Catalogue | — | Independent | Independent |
| Shopping Cart | — | Independent | Independent |
| Wishlist | — | Independent | Independent |
| Favourites | — | Brand-specific | Brand-specific |
| Product Customization | — | Independent | Independent |
| Product Visualization | — | Available | Available |
| 3D Furniture Space | — | Available | — |
| PostgreSQL Database | Shared | Shared | Shared |

---

## Technology Stack

### Frontend

- TypeScript
- JavaScript
- React
- Vite
- HTML5
- CSS3
- Responsive Web Design
- Interactive Web-Based Product Rendering

### Backend

- Node.js
- Express.js
- TypeScript / JavaScript
- REST API Architecture
- Centralized Authentication
- Account-Based Authorization
- Business Logic Management

### Database

- PostgreSQL
- Relational Database Architecture
- Centralized Customer Identity Management
- Brand-Specific Data Management
- Persistent Product Configurations

### Cloud Infrastructure

- Amazon Web Services (AWS)
- Amazon EC2
- Amazon RDS for PostgreSQL
- Linux Server Environment

### Development Tools

- Git
- GitHub
- npm

---

## System Architecture

```mermaid
flowchart TD
    U[Customers] --> J[Jivana Lifestyle Portal]

    J --> AUTH[Centralized Jivana Account]

    AUTH --> JS[Jivana Services]
    AUTH --> G[Authorized Giardina Accounts]
    AUTH --> H[Haus of Avu]
    AUTH --> B[Bauerkraft Shop]

    subgraph JIVANA[Jivana Central Services]
        JS --> OT[Order Tracking]
        JS --> AM[Account Management]
    end

    subgraph GIARDINA[Restricted Business Services]
        G --> QM[Quotation Management]
        G --> KP[Know the Product]
    end

    subgraph HAUS[Haus of Avu Storefront]
        H --> HC[Independent Cart]
        H --> HW[Independent Wishlist]
        H --> HF[Favourites]
        H --> HPC[Product Customization]
        HPC --> H3D[3D Product Rendering]
        HPC --> HI[Image-Based Rendering]
        H --> HS[3D Space Visualization]
    end

    subgraph BAUER[Bauerkraft Storefront]
        B --> BC[Independent Cart]
        B --> BW[Independent Wishlist]
        B --> BF[Favourites]
        B --> BPC[Product Customization]
        BPC --> BV[Product Visualization]
    end

    AUTH --> API
    OT --> API
    AM --> API
    QM --> API
    KP --> API

    HC --> API
    HW --> API
    HF --> API
    HPC --> API

    BC --> API
    BW --> API
    BF --> API
    BPC --> API

    API[Centralized Node.js REST API]

    API --> DB[(PostgreSQL Database)]
```

---

## Cloud Infrastructure

The application is hosted on Amazon Web Services
using Amazon EC2 for application hosting and
Amazon RDS for managed PostgreSQL database services.

Amazon EC2 hosts the frontend application, backend
services, web assets and production application runtime.

Amazon RDS provides centralized relational database
management for the entire multi-brand ecosystem.

```mermaid
flowchart TD
    U[Customers and Web Browsers]
    U --> DOMAIN[jivanalifestyle.com]

    DOMAIN --> EC2

    subgraph EC2[Amazon EC2 - Application Server]
        WEB[Web Application Hosting]

        WEB --> FE[React and Vite Frontend]
        WEB --> ASSETS[Static Assets and 3D Models]

        FE --> J[Jivana Lifestyle]
        FE --> H[Haus of Avu]
        FE --> B[Bauerkraft Shop]

        FE --> API[Node.js and Express Backend]

        API --> AUTH[Authentication and Authorization]
        API --> BL[Business Logic]
        API --> REST[REST API Services]
    end

    API --> RDS

    subgraph AWSRDS[Amazon RDS]
        RDS[(PostgreSQL Database)]
    end
```

### Infrastructure Responsibilities

| Service | Responsibility |
|---|---|
| Amazon EC2 | Frontend application hosting |
| Amazon EC2 | Node.js backend execution |
| Amazon EC2 | REST API services |
| Amazon EC2 | Static assets and product models |
| Amazon EC2 | Production application runtime |
| Amazon RDS | PostgreSQL database hosting |
| Amazon RDS | Centralized application data |
| Amazon RDS | Customer and commerce data persistence |

---

## Authentication & Authorization

The platform uses a centralized customer account
system to provide unified access across multiple
brand storefronts.

Customers authenticate using their Jivana account
and can access supported brand-specific services
without maintaining separate customer identities.

Restricted Giardina services are available only
to authorized accounts.

```mermaid
flowchart TD
    U[User] --> L[Jivana Authentication]
    L --> V{Credentials Valid?}

    V -->|No| D[Access Denied]
    V -->|Yes| A[Jivana Account]

    A --> H[Haus of Avu]
    A --> B[Bauerkraft Shop]
    A --> O[Order Tracking]

    A --> G{Authorized Giardina Account?}

    G -->|Yes| Q[Quotation Management]
    G -->|Yes| K[Know the Product]
    G -->|No| R[Restricted Services Unavailable]
```

---

## Centralized Database Architecture

PostgreSQL serves as the centralized relational
database for the entire Jivana ecosystem.

The database manages customer accounts, products,
brand-specific configurations, commerce workflows
and account-restricted business services.

```mermaid
flowchart TD
    DB[(Centralized PostgreSQL)]

    DB --> IAM[Customer Identity]
    DB --> PM[Product Management]
    DB --> CM[Commerce Management]
    DB --> PC[Product Configurations]
    DB --> BS[Business Services]

    IAM --> U[Customer Accounts]
    IAM --> A[Account Authorization]

    PM --> HP[Haus of Avu Products]
    PM --> BP[Bauerkraft Products]

    CM --> HC[Haus of Avu Cart and Wishlist]
    CM --> BC[Bauerkraft Cart and Wishlist]
    CM --> F[Favourites]
    CM --> O[Orders and Tracking]

    PC --> HCONF[Haus of Avu Configurations]
    PC --> BCONF[Bauerkraft Configurations]

    BS --> Q[Quotation Management]
    BS --> K[Know the Product]
```

The architecture maintains a shared customer
identity while logically separating brand-specific
shopping data and product configurations.

---

## Product Customization & Visualization

A major component of the Jivana ecosystem is its
interactive product customization experience.

Customers can explore product variations and
visualize selected configurations before making
purchase-related decisions.

### Interactive 3D Customization

- Web-based 3D product visualization
- Interactive product configuration
- Material and finish selection
- Colour customization
- Visual product previews
- Persistent configuration management

### Image-Based Customization

- Image-rendered product previews
- Visual representation of selected options
- Product appearance customization
- Material and finish visualization

### Haus of Avu 3D Space Visualization

- Interactive furniture space visualization
- Exploration of furniture within a 3D environment
- Furniture presentation and spatial understanding

---

## Application Screenshots

### Jivana Lifestyle

![Jivana Lifestyle](screenshots/jivana-homepage.png)

### Haus of Avu

![Haus of Avu](screenshots/haus-of-avu.png)

### Bauerkraft Shop

![Bauerkraft Shop](screenshots/bauerkraft-shop.png)

### Interactive 3D Customization

![3D Product Customization](screenshots/3d-customization.png)

### Image-Based Product Customization

![Image Customization](screenshots/image-customization.png)

### 3D Furniture Space Visualization

![3D Space Visualization](screenshots/space-visualization.png)

### Shopping Cart

![Shopping Cart](screenshots/cart.png)

### Wishlist and Favourites

![Wishlist](screenshots/wishlist.png)

### Centralized Customer Account

![Customer Account](screenshots/customer-account.png)

### Order Tracking

![Order Tracking](screenshots/order-tracking.png)

---

## Engineering Highlights

- Multi-brand commerce application architecture
- Unified customer authentication across storefronts
- Independent brand-specific shopping workflows
- Account-based authorization for restricted services
- Centralized customer order tracking
- Interactive 3D product visualization
- Image-based product customization
- Interactive furniture space visualization
- Persistent customer product configurations
- TypeScript-based application development
- Modular REST API architecture
- Relational database design and management
- Centralized PostgreSQL infrastructure
- AWS EC2 application deployment
- AWS RDS managed database integration
- Separation of centralized and brand-specific services
- End-to-end full-stack application development

---

## My Contributions

As a Full Stack Software Engineer, my contributions
to the platform include:

### Frontend Engineering

- React and TypeScript application development
- Multi-brand storefront development
- Responsive user interface implementation
- Interactive product customization development
- 3D visualization integration
- Image-based customization integration
- Customer shopping and account workflows

### Backend Engineering

- Node.js backend development
- REST API development and integration
- Centralized authentication implementation
- Account-based authorization
- Cart and wishlist management
- Product configuration management
- Order tracking and business service integration

### Database Engineering

- PostgreSQL database design
- Relational data modelling
- Customer identity management
- Brand-specific commerce data organization
- Database migrations and integration

### Cloud & Deployment

- AWS EC2 application hosting
- Amazon RDS PostgreSQL integration
- Production application configuration
- Server-side application deployment
- Frontend and backend deployment
- Application maintenance and troubleshooting

---

## Project Status

**Status: Live — Production Application**

The platform is deployed and accessible through:

https://jivanalifestyle.com

---

## Source Code Availability

This repository serves as a professional project
showcase and technical case study.

Jivana Lifestyle is a commercial software
application. Its original production source code,
proprietary assets, business data and credentials
are not publicly distributed through this repository.

---

## Developer

**Niranjan K S**

Full Stack Software Engineer

- Full Stack Application Development
- Backend Engineering
- Database Architecture
- Cloud Infrastructure
- Interactive 3D Web Applications

---

<p align="center">
  <a href="https://jivanalifestyle.com">
    Explore Jivana Lifestyle
  </a>
</p>

<p align="center">
  Building digital commerce experiences through
  software engineering, customization and visualization.
</p>
