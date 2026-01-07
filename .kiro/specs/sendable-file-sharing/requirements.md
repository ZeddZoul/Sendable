# Requirements Document

## Introduction

Sendable is a decentralized, cross-platform local file-sharing application built on Tauri 2.0. It enables high-speed peer-to-peer file transfers between devices on the same network using hybrid BLE/mDNS discovery, secure encryption, and a zero-install web portal mode. The application targets Windows, macOS, iOS, and Android platforms.

## Glossary

- **Discovery_Service**: The background service responsible for finding and advertising peer devices using mDNS and BLE protocols
- **Transfer_Engine**: The async TCP stream handler responsible for high-speed file transfers with encryption
- **Web_Portal**: An embedded axum web server that serves a WASM receiver for zero-install file sharing
- **Peer**: A remote device discovered on the local network capable of sending or receiving files
- **Handshake_Manager**: The component responsible for secure pairing using X25519 key exchange and TOTP-style verification
- **Session_Token**: A temporary cryptographic token used to authenticate web portal connections
- **Transfer_Queue**: A global state structure managing pending, active, and completed file transfers

## Requirements

### Requirement 1: Project Initialization

**User Story:** As a developer, I want a properly initialized Tauri 2.0 project with React, TypeScript, and Tailwind CSS, so that I can build a cross-platform file-sharing application.

#### Acceptance Criteria

1. THE Project_Initializer SHALL create a Tauri 2.0 project structure using create-tauri-app with React + TypeScript frontend
2. THE Project_Initializer SHALL configure Tailwind CSS for styling
3. THE Project_Initializer SHALL configure build targets for Windows, macOS, iOS (Swift), and Android (Kotlin)
4. THE Project_Initializer SHALL include Rust dependencies: tokio (full), axum, tower-http, ring, mdns-sd, btleplug, serde, tauri-plugin-shell, and tauri-plugin-fs
5. THE Project_Initializer SHALL include React dependencies: framer-motion, lucide-react, qrcode.react, and tanstack-query

### Requirement 2: mDNS Discovery

**User Story:** As a user, I want my device to automatically discover other Sendable devices on the local network, so that I can share files without manual configuration.

#### Acceptance Criteria

1. WHEN the Discovery_Service starts, THE Discovery_Service SHALL advertise a _rustshare._tcp.local mDNS service
2. WHEN the Discovery_Service detects a new mDNS peer, THE Discovery_Service SHALL validate the peer identity
3. WHEN a peer is validated via mDNS, THE Discovery_Service SHALL emit a peer-discovered event to the frontend with JSON: { name: string, ip: string, os: "ios" | "android" | "windows" | "macos" }
4. WHILE the application is running, THE Discovery_Service SHALL continuously scan for new peers
5. WHEN a previously discovered peer becomes unavailable, THE Discovery_Service SHALL emit a peer-lost event to the frontend

### Requirement 3: BLE Discovery

**User Story:** As a mobile user, I want my device to discover nearby devices via Bluetooth Low Energy, so that I can share files even without WiFi connectivity.

#### Acceptance Criteria

1. WHEN the Discovery_Service starts on desktop, THE Discovery_Service SHALL use btleplug to broadcast a specific Service UUID
2. WHEN the Discovery_Service starts on iOS, THE Discovery_Service SHALL use native Swift bindings for BLE broadcast/scan
3. WHEN the Discovery_Service starts on Android, THE Discovery_Service SHALL use native Kotlin bindings for BLE broadcast/scan
4. WHEN a BLE peer is detected and validated, THE Discovery_Service SHALL emit a peer-discovered event with the same JSON format as mDNS discovery
5. THE Discovery_Service SHALL deduplicate peers discovered via both mDNS and BLE

### Requirement 4: High-Speed File Transfer

**User Story:** As a user, I want to transfer large files (>2GB) quickly with low memory overhead, so that I can share any file regardless of size.

#### Acceptance Criteria

1. WHEN a file transfer is initiated, THE Transfer_Engine SHALL create an async TCP stream connection to the peer
2. THE Transfer_Engine SHALL use tokio::io::copy with a 64KB buffer size for streaming
3. THE Transfer_Engine SHALL NOT load entire files into memory
4. THE Transfer_Engine SHALL use tokio::fs for all file operations (non-blocking)
5. THE Transfer_Engine SHALL NOT use std::fs::read for any file operations
6. WHEN transferring files, THE Transfer_Engine SHALL report progress updates to the frontend
7. IF a transfer is interrupted, THEN THE Transfer_Engine SHALL support resumable transfers from the last checkpoint

### Requirement 5: WiFi Direct for Mobile

**User Story:** As a mobile user, I want to transfer files directly between devices without a router using the fastest available WiFi band, so that I can share files quickly in any location.

#### Acceptance Criteria

1. WHEN WiFi Direct is initiated on Android, THE WiFi_Direct_Manager SHALL trigger WifiP2pManager via Tauri native bindings
2. WHEN WiFi Direct is initiated on iOS, THE WiFi_Direct_Manager SHALL utilize MultipeerConnectivity or NEHotspotConfiguration
3. WHEN a WiFi Direct connection is established, THE Transfer_Engine SHALL use the direct connection for file transfers
4. THE WiFi_Direct_Manager SHALL prefer 5GHz band over 2.4GHz when available for higher throughput
5. WHERE WiFi 6 (802.11ax) or WiFi 6E is available, THE WiFi_Direct_Manager SHALL utilize the fastest available band
6. THE WiFi_Direct_Manager SHALL detect and report the active WiFi band/speed to the frontend
7. IF the preferred high-speed band is unavailable, THEN THE WiFi_Direct_Manager SHALL fallback to the next fastest available option

### Requirement 6: Web Portal (Zero-Install Mode)

**User Story:** As a user, I want to share files with devices that don't have Sendable installed, so that I can share with anyone on my network.

#### Acceptance Criteria

1. WHEN "Share to Web" is toggled on, THE Web_Portal SHALL spawn a background axum server thread
2. THE Web_Portal SHALL serve a single-page WASM-compiled HTML file that acts as a stream receiver
3. THE Web_Portal SHALL generate a temporary session token in the URL (e.g., http://192.168.1.5:8080/receive?token=x123)
4. WHEN a valid session token is provided, THE Web_Portal SHALL allow the receiver to download shared files
5. IF an invalid or expired session token is provided, THEN THE Web_Portal SHALL reject the connection
6. WHEN "Share to Web" is toggled off, THE Web_Portal SHALL gracefully shutdown the axum server

### Requirement 7: Encryption and Security

**User Story:** As a user, I want all my file transfers to be encrypted, so that my data remains private and secure.

#### Acceptance Criteria

1. WHEN a connection is established, THE Handshake_Manager SHALL perform X25519 ephemeral key exchange using ring
2. THE Transfer_Engine SHALL encrypt every file packet with AES-256-GCM
3. THE Handshake_Manager SHALL implement a 4-digit TOTP-style pairing mechanism
4. THE Transfer_Engine SHALL block the TCP stream until the confirm-pairing command is received from the UI
5. WHEN pairing is confirmed, THE Handshake_Manager SHALL derive session keys from the X25519 exchange

### Requirement 8: State Management

**User Story:** As a developer, I want centralized state management for transfers and peers, so that the application maintains consistency across all components.

#### Acceptance Criteria

1. THE State_Manager SHALL use Tauri's AppHandle and State to manage global transfer queues
2. THE State_Manager SHALL maintain a peer list with connection status for each discovered peer
3. WHEN a transfer is queued, THE State_Manager SHALL add it to the global transfer queue
4. WHEN a transfer completes or fails, THE State_Manager SHALL update the transfer status and notify the frontend

### Requirement 9: Permissions and Capabilities

**User Story:** As a developer, I want properly configured Tauri permissions, so that the application has necessary access while maintaining security.

#### Acceptance Criteria

1. THE Configuration SHALL include core:event:allow-emit capability in tauri.conf.json
2. THE Configuration SHALL include core:event:allow-listen capability in tauri.conf.json
3. THE Configuration SHALL include network permissions for both client and server modes
4. THE Configuration SHALL include file system permissions via tauri-plugin-fs

### Requirement 10: Frontend User Interface

**User Story:** As a user, I want an intuitive interface to discover peers, initiate transfers, and monitor progress, so that I can easily share files.

#### Acceptance Criteria

1. WHEN the application starts, THE UI SHALL display a list of discovered peers
2. WHEN a user selects files to share, THE UI SHALL show a file selection interface
3. WHEN a transfer is in progress, THE UI SHALL display transfer progress with animations using framer-motion
4. THE UI SHALL display QR codes for web portal sharing using qrcode.react
5. THE UI SHALL use lucide-react icons for consistent visual design
6. THE UI SHALL use tanstack-query for managing server state and caching
