# Design Document: Sendable File Sharing

## Overview

Sendable is a decentralized, cross-platform file-sharing application built on Tauri 2.0. The architecture follows a modular design with clear separation between discovery, transfer, security, and UI layers. The Rust backend handles all performance-critical operations (discovery, encryption, streaming) while the React frontend provides an intuitive user interface.

The system uses a hybrid discovery approach combining mDNS for network-based discovery and BLE for proximity-based discovery. File transfers are encrypted end-to-end using X25519 key exchange and AES-256-GCM encryption, with a 4-digit TOTP-style pairing mechanism for user verification.

## Architecture

```mermaid
graph TB
    subgraph Frontend["React Frontend"]
        UI[UI Components]
        TQ[TanStack Query]
        State[React State]
    end

    subgraph Tauri["Tauri Core"]
        IPC[IPC Bridge]
        AppHandle[AppHandle & State]
    end

    subgraph Backend["Rust Backend"]
        Discovery[Discovery Service]
        Transfer[Transfer Engine]
        Security[Handshake Manager]
        WebPortal[Web Portal]
        
        subgraph Discovery
            mDNS[mDNS Service]
            BLE[BLE Scanner]
        end
        
        subgraph Transfer
            TCP[TCP Stream Handler]
            WiFiDirect[WiFi Direct Manager]
        end
        
        subgraph Security
            KeyExchange[X25519 Exchange]
            Encryption[AES-256-GCM]
            TOTP[TOTP Pairing]
        end
        
        subgraph WebPortal
            Axum[Axum Server]
            WASM[WASM Receiver]
        end
    end

    UI --> TQ
    TQ --> IPC
    State --> IPC
    IPC --> AppHandle
    AppHandle --> Discovery
    AppHandle --> Transfer
    AppHandle --> Security
    AppHandle --> WebPortal
    
    Discovery --> IPC
    Transfer --> IPC
    Security --> Transfer
```

### Data Flow

```mermaid
sequenceDiagram
    participant Sender as Sender Device
    participant Discovery as Discovery Service
    participant Receiver as Receiver Device
    participant Security as Handshake Manager
    participant Transfer as Transfer Engine

    Sender->>Discovery: Advertise mDNS/BLE
    Receiver->>Discovery: Scan for peers
    Discovery->>Receiver: peer-discovered event
    
    Receiver->>Sender: Initiate connection
    Sender->>Security: Generate X25519 keypair
    Receiver->>Security: Generate X25519 keypair
    Security->>Security: Derive shared secret
    
    Sender->>Receiver: Display 4-digit TOTP
    Receiver->>Sender: Confirm pairing code
    
    Sender->>Transfer: Stream encrypted file
    Transfer->>Receiver: Receive & decrypt chunks
    Transfer->>Receiver: Progress updates
```

## Components and Interfaces

### 1. Discovery Service (`src-tauri/src/discovery.rs`)

Responsible for peer discovery using hybrid mDNS and BLE protocols.

```rust
pub struct DiscoveryService {
    mdns_daemon: ServiceDaemon,
    ble_adapter: Option<Adapter>,
    peers: Arc<RwLock<HashMap<String, Peer>>>,
    app_handle: AppHandle,
}

pub struct Peer {
    pub id: String,
    pub name: String,
    pub ip: IpAddr,
    pub os: OperatingSystem,
    pub discovery_method: DiscoveryMethod,
    pub last_seen: Instant,
    pub connection_status: ConnectionStatus,
}

#[derive(Serialize)]
pub enum OperatingSystem {
    #[serde(rename = "ios")]
    IOS,
    #[serde(rename = "android")]
    Android,
    #[serde(rename = "windows")]
    Windows,
    #[serde(rename = "macos")]
    MacOS,
}

#[derive(Clone)]
pub enum DiscoveryMethod {
    MDNS,
    BLE,
    Both,
}

impl DiscoveryService {
    pub async fn new(app_handle: AppHandle) -> Result<Self>;
    pub async fn start(&self) -> Result<()>;
    pub async fn stop(&self) -> Result<()>;
    async fn start_mdns_advertising(&self) -> Result<()>;
    async fn start_mdns_browsing(&self) -> Result<()>;
    async fn start_ble_advertising(&self) -> Result<()>;
    async fn start_ble_scanning(&self) -> Result<()>;
    fn emit_peer_discovered(&self, peer: &Peer);
    fn emit_peer_lost(&self, peer_id: &str);
    async fn deduplicate_peer(&self, peer: Peer) -> bool;
}
```

### 2. Transfer Engine (`src-tauri/src/network.rs`)

Handles high-speed async file transfers with streaming and encryption.

```rust
pub struct TransferEngine {
    active_transfers: Arc<RwLock<HashMap<Uuid, Transfer>>>,
    app_handle: AppHandle,
}

pub struct Transfer {
    pub id: Uuid,
    pub file_path: PathBuf,
    pub file_size: u64,
    pub transferred_bytes: AtomicU64,
    pub status: TransferStatus,
    pub peer_id: String,
    pub direction: TransferDirection,
    pub encryption_key: [u8; 32],
    pub checkpoints: Vec<Checkpoint>,
}

pub struct Checkpoint {
    pub offset: u64,
    pub hash: [u8; 32],
    pub timestamp: Instant,
}

pub enum TransferStatus {
    Queued,
    Connecting,
    Transferring,
    Paused,
    Completed,
    Failed(String),
}

pub enum TransferDirection {
    Send,
    Receive,
}

const BUFFER_SIZE: usize = 64 * 1024; // 64KB buffer

impl TransferEngine {
    pub async fn new(app_handle: AppHandle) -> Self;
    
    pub async fn send_file(
        &self,
        peer: &Peer,
        file_path: PathBuf,
        encryption_key: [u8; 32],
    ) -> Result<Uuid>;
    
    pub async fn receive_file(
        &self,
        stream: TcpStream,
        save_path: PathBuf,
        encryption_key: [u8; 32],
    ) -> Result<Uuid>;
    
    async fn stream_file(
        &self,
        transfer_id: Uuid,
        file: tokio::fs::File,
        stream: &mut TcpStream,
        key: &[u8; 32],
    ) -> Result<()>;
    
    pub async fn resume_transfer(&self, transfer_id: Uuid) -> Result<()>;
    pub async fn pause_transfer(&self, transfer_id: Uuid) -> Result<()>;
    pub async fn cancel_transfer(&self, transfer_id: Uuid) -> Result<()>;
    
    fn emit_progress(&self, transfer_id: Uuid, progress: f64);
}
```

### 3. WiFi Direct Manager (`src-tauri/src/wifi_direct.rs`)

Platform-specific WiFi Direct implementation for mobile devices.

```rust
pub struct WiFiDirectManager {
    connection_state: Arc<RwLock<WiFiDirectState>>,
    app_handle: AppHandle,
}

pub struct WiFiDirectState {
    pub is_connected: bool,
    pub is_group_owner: bool,
    pub group_info: Option<GroupInfo>,
    pub active_band: WiFiBand,
}

pub struct GroupInfo {
    pub ssid: String,
    pub passphrase: String,
    pub owner_address: IpAddr,
}

#[derive(Clone, Serialize)]
pub enum WiFiBand {
    Band2_4GHz,
    Band5GHz,
    Band6GHz,  // WiFi 6E
    Unknown,
}

impl WiFiDirectManager {
    pub async fn new(app_handle: AppHandle) -> Result<Self>;
    
    #[cfg(target_os = "android")]
    pub async fn initialize_android(&self) -> Result<()>;
    
    #[cfg(target_os = "ios")]
    pub async fn initialize_ios(&self) -> Result<()>;
    
    pub async fn create_group(&self, prefer_5ghz: bool) -> Result<GroupInfo>;
    pub async fn connect_to_group(&self, group_info: &GroupInfo) -> Result<()>;
    pub async fn disconnect(&self) -> Result<()>;
    pub async fn get_active_band(&self) -> WiFiBand;
    pub async fn select_fastest_band(&self) -> Result<WiFiBand>;
}
```

### 4. Handshake Manager (`src-tauri/src/security.rs`)

Handles X25519 key exchange and TOTP-style pairing.

```rust
pub struct HandshakeManager {
    pending_handshakes: Arc<RwLock<HashMap<String, PendingHandshake>>>,
}

pub struct PendingHandshake {
    pub peer_id: String,
    pub local_private_key: EphemeralPrivateKey,
    pub local_public_key: PublicKey,
    pub remote_public_key: Option<PublicKey>,
    pub shared_secret: Option<[u8; 32]>,
    pub totp_code: String,
    pub created_at: Instant,
    pub confirmed: bool,
}

pub struct SessionKeys {
    pub encryption_key: [u8; 32],
    pub mac_key: [u8; 32],
}

impl HandshakeManager {
    pub fn new() -> Self;
    
    pub fn initiate_handshake(&self, peer_id: &str) -> Result<(PublicKey, String)>;
    
    pub fn receive_handshake(
        &self,
        peer_id: &str,
        remote_public_key: &[u8],
    ) -> Result<(PublicKey, String)>;
    
    pub fn confirm_pairing(&self, peer_id: &str, code: &str) -> Result<SessionKeys>;
    
    pub fn derive_session_keys(&self, shared_secret: &[u8; 32]) -> SessionKeys;
    
    fn generate_totp_code(&self, shared_secret: &[u8; 32]) -> String;
    
    pub fn cleanup_expired_handshakes(&self);
}
```

### 5. Encryption Module (`src-tauri/src/crypto.rs`)

AES-256-GCM encryption for file packets.

```rust
pub struct Encryptor {
    key: [u8; 32],
    nonce_counter: AtomicU64,
}

pub struct EncryptedPacket {
    pub nonce: [u8; 12],
    pub ciphertext: Vec<u8>,
    pub tag: [u8; 16],
}

impl Encryptor {
    pub fn new(key: [u8; 32]) -> Self;
    
    pub fn encrypt_chunk(&self, plaintext: &[u8]) -> Result<EncryptedPacket>;
    
    pub fn decrypt_chunk(&self, packet: &EncryptedPacket) -> Result<Vec<u8>>;
    
    fn next_nonce(&self) -> [u8; 12];
}
```

### 6. Web Portal (`src-tauri/src/web_portal.rs`)

Axum-based web server for zero-install file sharing.

```rust
pub struct WebPortal {
    server_handle: Option<JoinHandle<()>>,
    shutdown_tx: Option<oneshot::Sender<()>>,
    active_sessions: Arc<RwLock<HashMap<String, WebSession>>>,
    app_handle: AppHandle,
}

pub struct WebSession {
    pub token: String,
    pub files: Vec<SharedFile>,
    pub created_at: Instant,
    pub expires_at: Instant,
    pub download_count: AtomicU32,
}

pub struct SharedFile {
    pub path: PathBuf,
    pub name: String,
    pub size: u64,
    pub mime_type: String,
}

impl WebPortal {
    pub async fn new(app_handle: AppHandle) -> Self;
    
    pub async fn start(&mut self, port: u16) -> Result<String>;
    
    pub async fn stop(&mut self) -> Result<()>;
    
    pub fn create_session(&self, files: Vec<PathBuf>) -> Result<String>;
    
    pub fn invalidate_session(&self, token: &str) -> Result<()>;
    
    async fn serve_wasm_receiver() -> impl IntoResponse;
    
    async fn handle_download(
        token: &str,
        sessions: Arc<RwLock<HashMap<String, WebSession>>>,
    ) -> Result<impl IntoResponse>;
    
    fn generate_session_token() -> String;
}
```

### 7. State Manager (`src-tauri/src/state.rs`)

Global state management using Tauri's State system.

```rust
pub struct AppState {
    pub discovery_service: Arc<RwLock<DiscoveryService>>,
    pub transfer_engine: Arc<TransferEngine>,
    pub handshake_manager: Arc<HandshakeManager>,
    pub web_portal: Arc<RwLock<WebPortal>>,
    pub transfer_queue: Arc<RwLock<TransferQueue>>,
    pub peer_list: Arc<RwLock<PeerList>>,
}

pub struct TransferQueue {
    pub pending: VecDeque<QueuedTransfer>,
    pub active: HashMap<Uuid, Transfer>,
    pub completed: Vec<CompletedTransfer>,
    pub max_concurrent: usize,
}

pub struct PeerList {
    pub peers: HashMap<String, Peer>,
    pub favorites: HashSet<String>,
}

pub struct QueuedTransfer {
    pub id: Uuid,
    pub file_path: PathBuf,
    pub peer_id: String,
    pub queued_at: Instant,
}

pub struct CompletedTransfer {
    pub id: Uuid,
    pub file_name: String,
    pub file_size: u64,
    pub peer_name: String,
    pub direction: TransferDirection,
    pub completed_at: Instant,
    pub duration: Duration,
}
```

### 8. Tauri Commands (`src-tauri/src/commands.rs`)

IPC commands exposed to the frontend.

```rust
#[tauri::command]
pub async fn start_discovery(state: State<'_, AppState>) -> Result<(), String>;

#[tauri::command]
pub async fn stop_discovery(state: State<'_, AppState>) -> Result<(), String>;

#[tauri::command]
pub async fn get_peers(state: State<'_, AppState>) -> Result<Vec<Peer>, String>;

#[tauri::command]
pub async fn send_files(
    state: State<'_, AppState>,
    peer_id: String,
    file_paths: Vec<String>,
) -> Result<Vec<Uuid>, String>;

#[tauri::command]
pub async fn confirm_pairing(
    state: State<'_, AppState>,
    peer_id: String,
    code: String,
) -> Result<bool, String>;

#[tauri::command]
pub async fn start_web_portal(
    state: State<'_, AppState>,
    file_paths: Vec<String>,
) -> Result<String, String>;

#[tauri::command]
pub async fn stop_web_portal(state: State<'_, AppState>) -> Result<(), String>;

#[tauri::command]
pub async fn get_transfer_status(
    state: State<'_, AppState>,
    transfer_id: String,
) -> Result<TransferStatus, String>;

#[tauri::command]
pub async fn cancel_transfer(
    state: State<'_, AppState>,
    transfer_id: String,
) -> Result<(), String>;
```

## Data Models

### Frontend Types (`src/types/index.ts`)

```typescript
export interface Peer {
  id: string;
  name: string;
  ip: string;
  os: 'ios' | 'android' | 'windows' | 'macos';
  discoveryMethod: 'mdns' | 'ble' | 'both';
  connectionStatus: 'available' | 'connecting' | 'connected' | 'transferring';
}

export interface Transfer {
  id: string;
  fileName: string;
  fileSize: number;
  transferredBytes: number;
  status: 'queued' | 'connecting' | 'transferring' | 'paused' | 'completed' | 'failed';
  direction: 'send' | 'receive';
  peerId: string;
  peerName: string;
  progress: number;
  speed: number;
  estimatedTimeRemaining: number;
}

export interface WebPortalSession {
  url: string;
  token: string;
  files: SharedFile[];
  expiresAt: Date;
  qrCodeData: string;
}

export interface SharedFile {
  path: string;
  name: string;
  size: number;
  mimeType: string;
}

export interface PairingRequest {
  peerId: string;
  peerName: string;
  code: string;
  expiresAt: Date;
}

export interface WiFiDirectInfo {
  isConnected: boolean;
  isGroupOwner: boolean;
  activeBand: '2.4GHz' | '5GHz' | '6GHz' | 'unknown';
  ssid?: string;
}
```

### Tauri Configuration (`src-tauri/tauri.conf.json` capabilities)

```json
{
  "capabilities": [
    {
      "identifier": "main-capability",
      "windows": ["main"],
      "permissions": [
        "core:event:allow-emit",
        "core:event:allow-listen",
        "fs:allow-read",
        "fs:allow-write",
        "shell:allow-open",
        "network:allow-connect",
        "network:allow-listen"
      ]
    }
  ]
}
```

### Event Payloads

```typescript
// peer-discovered event
interface PeerDiscoveredEvent {
  name: string;
  ip: string;
  os: 'ios' | 'android' | 'windows' | 'macos';
}

// peer-lost event
interface PeerLostEvent {
  peerId: string;
}

// transfer-progress event
interface TransferProgressEvent {
  transferId: string;
  progress: number;
  speed: number;
  transferredBytes: number;
}

// transfer-complete event
interface TransferCompleteEvent {
  transferId: string;
  success: boolean;
  error?: string;
}

// pairing-request event
interface PairingRequestEvent {
  peerId: string;
  peerName: string;
  code: string;
}
```



## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Peer Event Format Consistency

*For any* peer discovered via mDNS or BLE, the emitted `peer-discovered` event SHALL contain a valid JSON object with fields: `name` (non-empty string), `ip` (valid IP address), and `os` (one of "ios", "android", "windows", "macos").

**Validates: Requirements 2.2, 2.3, 3.4**

### Property 2: Peer Deduplication

*For any* peer discovered via both mDNS and BLE with the same identifier, the peer list SHALL contain exactly one entry for that peer with `discoveryMethod` set to "both".

**Validates: Requirements 3.5**

### Property 3: Peer Loss Notification

*For any* peer that was previously discovered and becomes unavailable, a `peer-lost` event SHALL be emitted containing the peer's ID.

**Validates: Requirements 2.5**

### Property 4: Memory-Bounded File Transfer

*For any* file transfer regardless of file size, the memory usage of the transfer operation SHALL remain bounded by a constant factor of the buffer size (64KB), not proportional to file size.

**Validates: Requirements 4.3**

### Property 5: Transfer Progress Reporting

*For any* active file transfer, progress update events SHALL be emitted at regular intervals containing: `transferId`, `progress` (0.0-1.0), `speed`, and `transferredBytes`.

**Validates: Requirements 4.6**

### Property 6: Resumable Transfer Integrity

*For any* interrupted file transfer that is resumed, the final received file SHALL be byte-identical to the original file (verified via checksum).

**Validates: Requirements 4.7**

### Property 7: WiFi Band Selection Priority

*For any* WiFi Direct connection where multiple bands are available, the WiFi_Direct_Manager SHALL select bands in priority order: 6GHz (WiFi 6E) > 5GHz > 2.4GHz, and SHALL report the active band to the frontend.

**Validates: Requirements 5.4, 5.5, 5.6, 5.7**

### Property 8: Session Token Uniqueness

*For any* two web portal sessions created, their session tokens SHALL be unique (no collisions).

**Validates: Requirements 6.3**

### Property 9: Valid Token Acceptance

*For any* request to the web portal with a valid, non-expired session token, the download SHALL be permitted.

**Validates: Requirements 6.4**

### Property 10: Invalid Token Rejection

*For any* request to the web portal with an invalid or expired session token, the request SHALL be rejected with an appropriate error response.

**Validates: Requirements 6.5**

### Property 11: X25519 Key Exchange Correctness

*For any* two parties performing X25519 key exchange, both parties SHALL derive the same shared secret from their respective private keys and the other party's public key.

**Validates: Requirements 7.1**

### Property 12: AES-256-GCM Encryption Round-Trip

*For any* plaintext data encrypted with AES-256-GCM, decrypting with the same key SHALL produce the original plaintext (round-trip property).

**Validates: Requirements 7.2**

### Property 13: TOTP Code Format

*For any* handshake initiated, the generated TOTP code SHALL be exactly 4 digits (0000-9999).

**Validates: Requirements 7.3**

### Property 14: Transfer Blocking Until Confirmation

*For any* initiated transfer, no file data SHALL be transmitted until the `confirm-pairing` command is received and validated.

**Validates: Requirements 7.4**

### Property 15: Session Key Derivation Determinism

*For any* confirmed pairing with a given shared secret, the derived session keys (encryption_key, mac_key) SHALL be deterministic and identical for both parties.

**Validates: Requirements 7.5**

### Property 16: Peer Status Consistency

*For any* peer in the peer list, the connection status SHALL accurately reflect the current state (available, connecting, connected, transferring).

**Validates: Requirements 8.2**

### Property 17: Transfer Queue Integrity

*For any* transfer added to the queue, it SHALL appear in the pending queue until processing begins, then move to active transfers.

**Validates: Requirements 8.3**

### Property 18: Transfer Completion Notification

*For any* transfer that completes (success or failure), the status SHALL be updated and a notification event SHALL be emitted to the frontend.

**Validates: Requirements 8.4**

## Error Handling

### Discovery Errors

| Error | Cause | Handling |
|-------|-------|----------|
| `MdnsInitError` | Failed to initialize mDNS daemon | Log error, retry with exponential backoff, notify user if persistent |
| `BleAdapterNotFound` | No Bluetooth adapter available | Disable BLE discovery, continue with mDNS only |
| `BlePermissionDenied` | Bluetooth permission not granted | Prompt user for permission, disable BLE if denied |
| `PeerValidationFailed` | Peer identity validation failed | Ignore peer, do not emit event |

### Transfer Errors

| Error | Cause | Handling |
|-------|-------|----------|
| `ConnectionRefused` | Peer rejected connection | Notify user, allow retry |
| `ConnectionTimeout` | Peer unreachable | Notify user, mark peer as unavailable |
| `TransferInterrupted` | Network disruption during transfer | Save checkpoint, allow resume |
| `FileNotFound` | Source file deleted during transfer | Cancel transfer, notify user |
| `DiskFull` | Insufficient space on receiver | Pause transfer, notify user |
| `DecryptionFailed` | Invalid encryption key or corrupted data | Cancel transfer, notify user, suggest re-pairing |

### Security Errors

| Error | Cause | Handling |
|-------|-------|----------|
| `KeyExchangeFailed` | X25519 key exchange failed | Abort handshake, notify user |
| `InvalidPairingCode` | User entered wrong TOTP code | Allow retry (max 3 attempts), then abort |
| `HandshakeTimeout` | Pairing not confirmed within timeout | Abort handshake, cleanup resources |
| `SessionExpired` | Web portal session token expired | Reject request, return 401 |

### Web Portal Errors

| Error | Cause | Handling |
|-------|-------|----------|
| `PortInUse` | Requested port already bound | Try alternative ports, notify user |
| `ServerStartFailed` | Failed to start axum server | Log error, notify user |
| `InvalidToken` | Request with invalid session token | Return 401 Unauthorized |

## Testing Strategy

### Unit Tests

Unit tests verify specific examples and edge cases:

- **Discovery Service**: Test mDNS service registration, peer validation logic, event emission
- **Transfer Engine**: Test buffer management, checkpoint creation, progress calculation
- **Handshake Manager**: Test key generation, TOTP code generation, session key derivation
- **Encryption Module**: Test encrypt/decrypt with known test vectors
- **Web Portal**: Test session creation, token validation, URL generation
- **State Manager**: Test queue operations, peer list management

### Property-Based Tests

Property-based tests verify universal properties across randomly generated inputs. Use `proptest` crate for Rust property testing.

**Configuration**: Minimum 100 iterations per property test.

**Test Annotations**: Each test must reference its design property:
```rust
// Feature: sendable-file-sharing, Property 12: AES-256-GCM Encryption Round-Trip
```

**Key Properties to Test**:

1. **Encryption Round-Trip** (Property 12): Generate random plaintext, encrypt, decrypt, verify equality
2. **Key Exchange Correctness** (Property 11): Generate random keypairs, verify shared secret equality
3. **Session Token Uniqueness** (Property 8): Generate many tokens, verify no collisions
4. **TOTP Code Format** (Property 13): Generate many codes, verify 4-digit format
5. **Peer Deduplication** (Property 2): Generate duplicate peer discoveries, verify single entry
6. **Transfer Queue Integrity** (Property 17): Generate random queue operations, verify invariants

### Integration Tests

- **End-to-end transfer**: Test complete file transfer between two instances
- **Discovery integration**: Test mDNS/BLE discovery with mock peers
- **Web portal flow**: Test complete web portal session lifecycle
- **Pairing flow**: Test complete handshake and pairing process

### Test Framework

- **Rust**: `#[cfg(test)]` modules with `tokio::test` for async tests, `proptest` for property tests
- **Frontend**: Vitest for React component tests, React Testing Library for UI tests
