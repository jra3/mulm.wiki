# BASNY BAP Platform Wiki

Welcome to the Brooklyn Aquarium Society's Breeder Awards Program (BAP) management platform documentation.

**🌟 New to the project?** Start with [Development Setup](Development-Setup) or [Project Overview](Project-Overview)

**👥 Platform User?** Check out [Member User Guide](Member-User-Guide) or [Program Rules](Program-Rules)

**⚡ Need quick help?** Jump to [Admin Quick Reference](Admin-Quick-Reference), [Developer Cheat Sheet](Developer-Cheat-Sheet), or [Troubleshooting](Troubleshooting)

---

## 📚 Documentation Index

### 🚀 Getting Started

Perfect for newcomers and contributors:

| Guide | Description | Best For |
|-------|-------------|----------|
| **[Development Setup](Development-Setup)** | Complete local environment setup with prerequisites, installation, and first steps | New developers |
| **[Project Overview](Project-Overview)** | Architecture, tech stack, design decisions, and roadmap | Understanding the big picture |
| **[Contributing Guide](Contributing-Guide)** | Code style, workflow, PR process, and code of conduct | First-time contributors |

---

### 👥 User Guides

Documentation for platform users (members and administrators):

| Guide | Description | Audience |
|-------|-------------|----------|
| **[Member User Guide](Member-User-Guide)** | Complete guide: creating account, submitting breeding records, tracking progress, earning levels | Program members |
| **[Admin User Guide](Admin-User-Guide)** | Admin workflows: approval queues, witness confirmation, member management, specialty awards | Program administrators |
| **[Program Rules](Program-Rules)** | Official BAP/HAP/CAP rules, point values, level requirements, verification procedures | All users and admins |

---

### ⚡ Quick References

One-page cheat sheets for common tasks:

| Reference | Description | Use Case |
|-----------|-------------|----------|
| **[Admin Quick Reference](Admin-Quick-Reference)** | Common admin tasks, point values, approval steps, database queries | Quick lookup while administering |
| **[Developer Cheat Sheet](Developer-Cheat-Sheet)** | Common commands, code snippets, patterns, and shortcuts | Development workflow reference |

---

### 🔧 Technical Documentation

In-depth technical guides for developers:

| Guide | Description | Topics Covered |
|-------|-------------|----------------|
| **[Database Schema](Database-Schema)** | Complete database documentation with ER diagrams | 13 tables, relationships, query patterns, indexes |
| **[Species Names System](Species-Names-System)** | How the species catalog and synonyms work | Canonical names, name variants, grouping, search, linking submissions |
| **[External Data Sources](External-Data-Sources)** | Integration with Wikipedia, GBIF, and FishBase | 138 links, 173 images, sync scripts, coverage stats, troubleshooting |
| **[IUCN Red List Integration](IUCN-Red-List-Integration)** | Conservation status integration with IUCN API | Database schema, API client, sync process, deployment, troubleshooting |
| **[Species MCP Server Usage](Species-MCP-Server-Usage)** | Using the MCP server for species database management | Setup, Claude Desktop integration, tools, examples, troubleshooting |
| **[Species MCP Server Specification](Species-MCP-Server-Specification)** | Complete MCP server API reference | Resources, tools, input schemas, validations, use cases |
| **[Migration Guide](Migration-Guide)** | Database migration system workflows | Creating migrations, testing, SQLite limitations, templates |
| **[API Documentation](API-Documentation)** | REST API endpoints reference | Search APIs, rate limiting, response formats, examples |
| **[Image Upload Guide](Image-Upload-Guide)** | Image upload system architecture | R2 storage, Sharp processing, security, workflows |
| **[Testing Guide](Testing-Guide)** | Testing with Node.js native test runner | Unit/integration tests, patterns, mocking, assertions |

---

### 🚀 Deployment & Operations

Production deployment, infrastructure, and operational procedures:

| Guide | Description | Topics Covered |
|-------|-------------|----------------|
| **[Production Deployment](Production-Deployment)** | Deploy code changes to production | Docker commands, deployment procedures, SSL, rollback |
| **[Infrastructure Guide](Infrastructure-Guide)** | AWS infrastructure and CDK | EC2, EBS volumes, CDK deployment, resource protection |
| **[Backup & Recovery](Backup-Recovery)** | Data backup and disaster recovery | Backup strategies, recovery procedures, RTO/RPO |
| **[Troubleshooting](Troubleshooting)** | Common issues and solutions | Dev, test, deploy, production, images, email issues |

---

### 🔒 Security

Security posture, audits, and best practices:

| Guide | Description | Topics Covered |
|-------|-------------|----------------|
| **[Security Overview](Security-Overview)** | Security posture and completed audits | SQL injection, file uploads, auth, infrastructure security |
| **[Security Best Practices](Security-Best-Practices)** | Development security guidelines | Input validation, SQL safety, password hashing, CSRF, XSS prevention |
| **[Authentication & Authorization](Authentication-Authorization)** | How authentication and authorization work | Password auth, OAuth, sessions, RBAC, password reset flows |
| **[Security Incident Response](Security-Incident-Response)** | Security incident response procedures | Incident classification, response phases, recovery, post-mortems |
| **[Monitoring & Logs](Monitoring-Logs)** | Production monitoring and log analysis | Container logs, nginx logs, health checks, metrics, alerting |

---

## 🔗 Quick Links

- [Main Repository](https://github.com/jra3/mulm)
- [Production Site](https://bap.basny.org)
- [Issue Tracker](https://github.com/jra3/mulm/issues)
- [Security Issues](https://github.com/jra3/mulm/issues?q=is%3Aissue+label%3Asecurity)

## 📊 Project Status

**Security Grade:** B+ (Good)
- ✅ SQL Injection: A+
- ✅ File Upload Security: A
- ✅ Infrastructure: A
- ✅ Session Management: A-
- 🔄 In Progress: Authentication hardening, secrets management

**Last Security Review:** October 6, 2025

## 🎯 Current Focus

See [Security Overview](Security-Overview) for active security initiatives and progress.

---

**Need help?** File an issue or contact the maintainers.
