# Collaborative-Code-Editor

![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker)
![AWS](https://img.shields.io/badge/AWS-Deployed-232F3E?style=for-the-badge&logo=amazon-aws)
![Yjs](https://img.shields.io/badge/CRDT-Yjs-FF9900?style=for-the-badge)

An enterprise-grade, highly available collaborative code editor engineered to resolve complex distributed state management. This platform utilizes **Conflict-free Replicated Data Types (CRDTs)** via **Yjs** to enable sub-millisecond, bidirectional synchronization across concurrent clients without centralized database locking.

---

##  System Architecture & Core Engineering

This system was architected to solve the classic distributed systems problem of concurrent document mutations. Instead of relying on operational transformation (OT) or slow, latency-heavy database locks, the backend leverages a decentralized CRDT approach synchronized via persistent WebSockets.

* **Conflict-Free State Resolution:** Autonomous merging of concurrent user edits utilizing mathematical commutativity, ensuring absolute eventual consistency.
* **Low-Latency Network Transport:** Bidirectional, persistent WebSocket connections replacing standard HTTP polling for real-time keystroke transmission.
* **Production UI Integration:** Microsoft's Monaco Editor (the engine behind VS Code) customized and bound directly to the Yjs document state.
* **Fault-Tolerant Infrastructure:** Fully containerized backend microservices deployed on AWS, ensuring isolated runtime environments and scalability.

---

##  Technology Stack

| Domain | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend/UI** | Monaco Editor | High-performance code rendering and syntax highlighting |
| **State Management** | Yjs (CRDT) | Conflict-free distributed document synchronization |
| **Backend/Network** | Node.js & WebSockets | Persistent, low-latency bidirectional client-server communication |
| **Infrastructure** | Docker | Environment containerization and dependency isolation |
| **Cloud Deployment** | AWS (EC2 / ECS) | Scalable, high-availability cloud hosting |

---
## 💻 Local Development & Quickstart

To run this distributed system locally, you must have Docker and Docker Compose installed on your machine.

### 1. Clone the Repository
```bash
git clone [https://github.com/07arpita/syncscript-editor.git](https://github.com/07arpita/syncscript-editor.git)
cd syncscript-editor
