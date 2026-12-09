# OTP Server

**A Secure, Scalable OTP Management Platform Built with C++**

OTP Server is an API-driven One-Time Password (OTP) management platform designed to provide secure authentication and verification services for multiple applications.

The platform aims to simplify OTP generation, delivery, verification, and monitoring through a centralized C++ backend server and a modern web-based management dashboard.

## 🚀 Project Overview

OTP Server provides a centralized authentication service that applications can integrate through REST APIs.

Instead of implementing OTP functionality separately in every application, developers can connect to this server and use its OTP services.

### Key Features

- Secure OTP generation and verification.
- Email OTP delivery through SMTP.
- Mobile OTP delivery through SMS providers.
- RESTful API architecture.
- Application registration and management.
- API key generation and authentication.
- OTP expiration and retry management.
- Request rate limiting and abuse prevention.
- Transaction history and delivery logs.
- Admin dashboard for server management.
- Server health monitoring and usage analytics.

## 🏗️ System Architecture

```text
                  CLIENT APPLICATIONS
                          |
                 +--------+--------+
                 |        |        |
              App 1     App 2    App 3
                 |        |        |
                 +--------+--------+
                          |
                      REST APIs
                          |
                  +---------------+
                  |   OTP SERVER  |
                  |   C++ Backend|
                  +---------------+
                          |
             +------------+------------+
             |            |            |
         OTP Engine   API Manager   Auth Engine
             |            |            |
             +------------+------------+
                          |
                      PostgreSQL
                          |
                 +--------+--------+
                 |                 |
              Email              SMS
              Provider         Provider
```

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Backend | C++17 / C++20 |
| Backend Framework | Drogon |
| Database | PostgreSQL |
| Database Connectivity | libpqxx |
| Security | OpenSSL |
| Frontend | React + TypeScript |
| UI Framework | Tailwind CSS |
| Reverse Proxy | NGINX |
| Logging | spdlog |
| Deployment | Docker |

*Technologies are planned and may evolve during development.*

## 📡 API Overview

The platform will expose versioned REST APIs.

### OTP Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/otp/send` | Generate and send OTP |
| POST | `/api/v1/otp/verify` | Verify OTP |
| POST | `/api/v1/otp/resend` | Resend OTP |
| GET | `/api/v1/otp/status/{id}` | Check transaction status |

### Application Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/admin/applications` | Register application |
| GET | `/api/v1/admin/applications` | List applications |
| POST | `/api/v1/admin/api-keys` | Generate API key |
| DELETE | `/api/v1/admin/api-keys/{id}` | Revoke API key |

### Server Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/admin/dashboard` | Dashboard statistics |
| GET | `/api/v1/admin/transactions` | OTP transaction history |
| GET | `/api/v1/admin/providers` | Provider configuration |
| GET | `/api/v1/health` | Server health status |

## 📁 Project Structure

```text
otp-server/
│
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── database/
│   │   ├── security/
│   │   └── utils/
│   │
│   ├── include/
│   ├── tests/
│   ├── config/
│   ├── CMakeLists.txt
│   └── Dockerfile
│
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       └── dashboard/
│
├── database/
│   └── migrations/
│
├── deployment/
│   ├── nginx/
│   └── docker-compose.yml
│
├── docs/
│
├── .gitignore
└── README.md
```

## 🔐 Security

Security is a primary design consideration.

The platform will implement:

- Cryptographically secure OTP generation.
- Secure OTP hash storage.
- Configurable OTP expiration.
- Maximum verification attempt limits.
- API key authentication.
- HTTPS communication.
- Request rate limiting.
- Secure provider credential management.
- Audit logging.
- Protection against OTP replay and brute-force attacks.

## 🗺️ Development Roadmap

- [ ] Project initialization and C++ backend setup.
- [ ] REST API implementation using Drogon.
- [ ] OTP generation and verification engine.
- [ ] PostgreSQL integration.
- [ ] Email OTP integration using SMTP.
- [ ] SMS provider integration.
- [ ] API key and application management.
- [ ] Admin authentication.
- [ ] React management dashboard.
- [ ] Transaction monitoring and analytics.
- [ ] Rate limiting and security enhancements.
- [ ] Docker deployment.
- [ ] NGINX and HTTPS configuration.
- [ ] Production server deployment.

## ⚙️ Development Status

**Status: Initial Development / Architecture Phase**

This project is actively being developed. Features and APIs may change as the architecture evolves.

## 🎯 Project Goal

Build a centralized, secure, and reliable OTP infrastructure that can be integrated into multiple applications through simple REST APIs.

The long-term goal is to provide an independently deployable OTP management service suitable for real-world application authentication.

## 📄 License

License: To be decided.
