# Implementation Plan: Sendable File Sharing

## Overview

This implementation plan breaks down the Sendable file-sharing application into incremental coding tasks. Each task builds on previous work, ensuring no orphaned code. The plan follows a bottom-up approach: core utilities first, then services, then integration.

## Tasks

- [ ] 1. Project Initialization and Setup
  - [ ] 1.1 Initialize Tauri 2.0 project with React + TypeScript
    - Run `pnpm create tauri-app@latest` with React + TypeScript template
    - Configure project name as "sendable"
    - _Requirements: 1.1_

  - [ ] 1.2 Configure Tailwind CSS
    - Install tailwindcss, postcss, autoprefixer
    - Create tailwind.config.js with content paths
    - Add Tailwind directives to main CSS
    - _Requirements: 1.2_

  - [ ] 1.3 Add Rust dependencies to Cargo.toml
    - Add tokio (full features), axum, tower-http, ring, mdns-sd, btleplug
    - Add serde, serde_json, uuid, thiserror
    - Add tauri-plugin-shell, tauri-plugin-fs
    - _Requirements: 1.4_

  - [ ] 1.4 Add React dependencies to package.json
    - Install framer-motion, lucide-react, qrcode.react
    - Install @tanstack/react-query
    - _Requirements: 1.5_

  - [ ] 1.5 Configure Tauri capabilities in tauri.conf.json
    - Add core:event:allow-emit, core:event:allow-listen
    - Add fs and shell plugin permissions
    - Configure network permissions
    - _Requirements: 9.1, 9.2, 9.3, 9.4_

- [ ] 2. Core Types and State Management
  - [ ] 2.1 Create Rust type definitions in `src-tauri/src/types.rs`
    - Define Peer, OperatingSystem, DiscoveryMethod, ConnectionStatus
    - Define Transfer, TransferStatus, TransferDirection
    - Define error types using thiserror
    - _Requirements: 2.3, 8.2_

  - [ ] 2.2 Create TypeScript type definitions in `src/types/index.ts`
    - Define Peer, Transfer, WebPortalSession interfaces
    - Define PairingRequest, WiFiDirectInfo interfaces
    - Define event payload types
    - _Requirements: 10.1_

  - [ ] 2.3 Implement State Manager in `src-tauri/src/state.rs`
    - Create AppState struct with Arc<RwLock<>> wrappers
    - Implement TransferQueue with pending, active, completed
    - Implement PeerList with HashMap and favorites
    - _Requirements: 8.1, 8.2, 8.3_

  - [ ]* 2.4 Write property test for transfer queue integrity
    - **Property 17: Transfer Queue Integrity**
    - Test queue add/remove operations maintain invariants
    - **Validates: Requirements 8.3**

- [ ] 3. Checkpoint - Verify core types compile
  - Ensure all types compile, run `cargo check`
  - Ask the user if questions arise

- [ ] 4. Encryption Module
  - [ ] 4.1 Implement Encryptor in `src-tauri/src/crypto.rs`
    - Create Encryptor struct with key and nonce counter
    - Implement encrypt_chunk using ring's AES-256-GCM
    - Implement decrypt_chunk with authentication
    - Implement next_nonce with atomic counter
    - _Requirements: 7.2_

  - [ ]* 4.2 Write property test for encryption round-trip
    - **Property 12: AES-256-GCM Encryption Round-Trip**
    - Generate random plaintext, encrypt, decrypt, verify equality
    - **Validates: Requirements 7.2**

- [ ] 5. Handshake Manager
  - [ ] 5.1 Implement X25519 key exchange in `src-tauri/src/security.rs`
    - Create HandshakeManager struct
    - Implement initiate_handshake generating keypair
    - Implement receive_handshake computing shared secret
    - _Requirements: 7.1_

  - [ ]* 5.2 Write property test for key exchange correctness
    - **Property 11: X25519 Key Exchange Correctness**
    - Generate random keypairs, verify shared secret equality
    - **Validates: Requirements 7.1**

  - [ ] 5.3 Implement TOTP-style pairing
    - Implement generate_totp_code from shared secret (4 digits)
    - Implement confirm_pairing validating code
    - Implement derive_session_keys using HKDF
    - _Requirements: 7.3, 7.5_

  - [ ]* 5.4 Write property test for TOTP code format
    - **Property 13: TOTP Code Format**
    - Generate many codes, verify 4-digit format (0000-9999)
    - **Validates: Requirements 7.3**

  - [ ]* 5.5 Write property test for session key derivation
    - **Property 15: Session Key Derivation Determinism**
    - Verify same shared secret produces same keys
    - **Validates: Requirements 7.5**

- [ ] 6. Checkpoint - Verify security module
  - Run all security tests
  - Ensure encryption and key exchange work correctly
  - Ask the user if questions arise

- [ ] 7. Discovery Service
  - [ ] 7.1 Implement mDNS discovery in `src-tauri/src/discovery.rs`
    - Create DiscoveryService struct with mdns_daemon
    - Implement start_mdns_advertising for _rustshare._tcp.local
    - Implement start_mdns_browsing for peer detection
    - Implement peer validation logic
    - _Requirements: 2.1, 2.2_

  - [ ] 7.2 Implement BLE discovery (desktop)
    - Add btleplug adapter initialization
    - Implement start_ble_advertising with Service UUID
    - Implement start_ble_scanning for peer detection
    - _Requirements: 3.1_

  - [ ] 7.3 Implement peer event emission
    - Implement emit_peer_discovered with JSON payload
    - Implement emit_peer_lost for unavailable peers
    - Implement deduplicate_peer for mDNS/BLE overlap
    - _Requirements: 2.3, 2.5, 3.5_

  - [ ]* 7.4 Write property test for peer event format
    - **Property 1: Peer Event Format Consistency**
    - Generate random peers, verify event JSON structure
    - **Validates: Requirements 2.2, 2.3, 3.4**

  - [ ]* 7.5 Write property test for peer deduplication
    - **Property 2: Peer Deduplication**
    - Generate duplicate discoveries, verify single entry
    - **Validates: Requirements 3.5**

- [ ] 8. Transfer Engine
  - [ ] 8.1 Implement TCP stream handler in `src-tauri/src/network.rs`
    - Create TransferEngine struct with active_transfers
    - Implement send_file with tokio::fs and 64KB buffer
    - Implement receive_file with streaming decryption
    - _Requirements: 4.1, 4.2, 4.4_

  - [ ] 8.2 Implement transfer progress and checkpoints
    - Implement emit_progress for UI updates
    - Implement checkpoint creation during transfer
    - Implement resume_transfer from last checkpoint
    - _Requirements: 4.6, 4.7_

  - [ ] 8.3 Implement transfer blocking until confirmation
    - Block TCP stream until confirm-pairing received
    - Wire handshake manager with transfer engine
    - _Requirements: 7.4_

  - [ ]* 8.4 Write property test for transfer progress reporting
    - **Property 5: Transfer Progress Reporting**
    - Verify progress events emitted during transfer
    - **Validates: Requirements 4.6**

  - [ ]* 8.5 Write property test for transfer blocking
    - **Property 14: Transfer Blocking Until Confirmation**
    - Verify no data transmitted before confirmation
    - **Validates: Requirements 7.4**

- [ ] 9. Checkpoint - Verify transfer engine
  - Run transfer tests with mock connections
  - Verify encryption integration works
  - Ask the user if questions arise

- [ ] 10. WiFi Direct Manager
  - [ ] 10.1 Implement WiFi Direct base in `src-tauri/src/wifi_direct.rs`
    - Create WiFiDirectManager struct
    - Implement WiFiBand enum and selection logic
    - Implement select_fastest_band with priority (6GHz > 5GHz > 2.4GHz)
    - _Requirements: 5.4, 5.5_

  - [ ] 10.2 Add platform stubs for mobile
    - Add #[cfg(target_os = "android")] stub for WifiP2pManager
    - Add #[cfg(target_os = "ios")] stub for MultipeerConnectivity
    - Implement get_active_band reporting
    - _Requirements: 5.1, 5.2, 5.6_

  - [ ]* 10.3 Write property test for WiFi band selection
    - **Property 7: WiFi Band Selection Priority**
    - Test band selection with various availability scenarios
    - **Validates: Requirements 5.4, 5.5, 5.6, 5.7**

- [ ] 11. Web Portal
  - [ ] 11.1 Implement axum server in `src-tauri/src/web_portal.rs`
    - Create WebPortal struct with server handle
    - Implement start() spawning background axum thread
    - Implement stop() with graceful shutdown
    - _Requirements: 6.1, 6.6_

  - [ ] 11.2 Implement session management
    - Implement create_session with token generation
    - Implement invalidate_session for cleanup
    - Implement session expiration logic
    - _Requirements: 6.3_

  - [ ] 11.3 Implement download handler
    - Implement handle_download with token validation
    - Implement serve_wasm_receiver (placeholder HTML)
    - Wire file streaming with encryption
    - _Requirements: 6.2, 6.4, 6.5_

  - [ ]* 11.4 Write property test for session token uniqueness
    - **Property 8: Session Token Uniqueness**
    - Generate many tokens, verify no collisions
    - **Validates: Requirements 6.3**

  - [ ]* 11.5 Write property test for token validation
    - **Property 9: Valid Token Acceptance**
    - **Property 10: Invalid Token Rejection**
    - Test valid tokens accepted, invalid rejected
    - **Validates: Requirements 6.4, 6.5**

- [ ] 12. Checkpoint - Verify web portal
  - Test web portal start/stop
  - Test session creation and download
  - Ask the user if questions arise

- [ ] 13. Tauri Commands
  - [ ] 13.1 Implement discovery commands in `src-tauri/src/commands.rs`
    - Implement start_discovery, stop_discovery
    - Implement get_peers returning peer list
    - _Requirements: 2.1, 2.4_

  - [ ] 13.2 Implement transfer commands
    - Implement send_files initiating transfers
    - Implement get_transfer_status, cancel_transfer
    - Implement confirm_pairing for handshake
    - _Requirements: 4.1, 7.4_

  - [ ] 13.3 Implement web portal commands
    - Implement start_web_portal, stop_web_portal
    - Return session URL with QR code data
    - _Requirements: 6.1, 6.6_

  - [ ] 13.4 Wire commands in main.rs
    - Register all commands with Tauri builder
    - Initialize AppState and inject into commands
    - Set up event listeners
    - _Requirements: 8.1_

- [ ] 14. Frontend Components
  - [ ] 14.1 Create peer list component in `src/components/PeerList.tsx`
    - Display discovered peers with OS icons (lucide-react)
    - Show connection status for each peer
    - Handle peer selection for file sharing
    - _Requirements: 10.1_

  - [ ] 14.2 Create transfer progress component in `src/components/TransferProgress.tsx`
    - Display active transfers with progress bars
    - Use framer-motion for smooth animations
    - Show speed and estimated time remaining
    - _Requirements: 10.3_

  - [ ] 14.3 Create pairing dialog component in `src/components/PairingDialog.tsx`
    - Display 4-digit TOTP code
    - Input field for confirming peer's code
    - Handle confirm/cancel actions
    - _Requirements: 7.3_

  - [ ] 14.4 Create web portal component in `src/components/WebPortal.tsx`
    - Toggle for "Share to Web" mode
    - Display QR code using qrcode.react
    - Show session URL and expiration
    - _Requirements: 10.4_

- [ ] 15. Frontend Integration
  - [ ] 15.1 Set up TanStack Query in `src/App.tsx`
    - Configure QueryClient with defaults
    - Create custom hooks for Tauri commands
    - Set up event listeners for peer/transfer updates
    - _Requirements: 10.6_

  - [ ] 15.2 Create main application layout
    - Implement responsive layout with sidebar
    - Wire peer list, transfer progress, web portal components
    - Add file drop zone for sharing
    - _Requirements: 10.1, 10.2_

  - [ ] 15.3 Implement Tauri event handlers
    - Listen for peer-discovered, peer-lost events
    - Listen for transfer-progress, transfer-complete events
    - Listen for pairing-request events
    - _Requirements: 2.3, 4.6, 7.3_

- [ ] 16. Final Checkpoint - Integration Testing
  - Run full application
  - Test peer discovery flow
  - Test file transfer with encryption
  - Test web portal sharing
  - Ask the user if questions arise

## Notes

- Tasks marked with `*` are optional property-based tests that can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation before proceeding
- Property tests use the `proptest` crate with minimum 100 iterations
- Mobile-specific implementations (iOS Swift, Android Kotlin) are stubbed for future native binding work
