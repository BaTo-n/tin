# Tin (Sn)

**Tin** is a lightweight P2P file transfer tool. 

## Concept: The Solder Workflow

Tin uses a staging mechanism inspired by Git:

1.  **Stage (`tin add`)**: Prepare files for transfer.
2.  **Send (`tin push`)**: Establish a direct IPv6 connection or use a relay.
3.  **Listen (`tin listen`)**: Receive files with interactive confirmation.

## Main objectives
- **IPv6-Only**: For best peer-to-peer connectivity.
- **E2EE**: All files can be encrypted before leaving the source.
- **Relay-Ready**: Asynchronous transfers via a central relay when the target is offline.

## 🛠️ Quick Start
```bash
# Add files to staging
tin add document.pdf

# See what's ready to be sent
tin status

# Push to a specific host via IPv6
tin push --to debian-srv
