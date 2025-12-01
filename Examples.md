# Examples

Practical examples and complete implementations for common use cases with SolanaWalletAdapterKit.

## Table of Contents

- [Complete SwiftUI App](#complete-swiftui-app)
- [Starting Example](#starting-example)
- [Wallet Connection View](#wallet-connection-view)
- [SOL Transfer View](#sol-transfer-view)
- [Token Transfer View](#token-transfer-view)
- [NFT Minting Example](#nft-minting-example)
- [Multi-Wallet Support](#multi-wallet-support)
- [Transaction History](#transaction-history)
- [Error Handling Patterns](#error-handling-patterns)
- [Testing Examples](#testing-examples)

---

## Complete SwiftUI App

A demo app can be found in the accompanying repository [DemoAppWalletAdapterKit](https://github.com/The-SolShare-Team/DemoAppSolanaWalletAdapterKit).

---

## Full Starting Example
```swift
import SwiftUI
import SolanaWalletAdapterKit

// MARK: - App Entry Point

@main
struct MySolanaApp: App {
    init() {
        // Register the callback scheme used for deep link responses
        SolanaWalletAdapter.registerCallbackScheme("yourapp")
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
                .onOpenURL { url in
                    SolanaWalletAdapter.handleOnOpenURL(url)
                }
        }
    }
}

// MARK: - ViewModel

@MainActor
class WalletViewModel: ObservableObject {
    @Published var connectedWallet: (any Wallet)?
    @Published var statusMessage = "Ready"

    private let rpc = SolanaRPCClient(endpoint: .devnet)

    // Persistent session manager
    let manager = WalletConnectionManager(
        availableWallets: [
            PhantomWallet.self,
            SolflareWallet.self,
            BackpackWallet.self
        ],
        storage: KeychainStorage()
    )

    init() {
        Task {
            await recoverExistingSessions()
        }
    }

    func recoverExistingSessions() async {
        do {
            try await manager.recoverWallets()
            if let first = manager.wallets.values.first {
                connectedWallet = first
                statusMessage = "Recovered: \(first.walletName)"
            }
        } catch {
            statusMessage = "Failed to recover sessions: \(error)"
        }
    }

    // MARK: - Connect

    func connectPhantom() async {
        let identity = AppIdentity(
            name: "My Solana App",
            url: URL(string: "https://myapp.com")!,
            icon: "https://myapp.com/icon.png"
        )

        guard PhantomWallet.isProbablyAvailable() else {
            statusMessage = "Phantom is not installed"
            return
        }

        do {
            try await manager.pair(
                PhantomWallet.self,
                for: identity,
                cluster: .devnet
            )
            connectedWallet = manager.wallets[.phantom]
            statusMessage = "Connected to Phantom!"
        } catch {
            statusMessage = "Connection failed: \(error)"
        }
    }

    // MARK: - Send Transaction Example

    func sendTestTransaction() async {
        guard let wallet = connectedWallet,
              let publicKey = wallet.publicKey
        else {
            statusMessage = "No wallet connected"
            return
        }

        do {
            // 1. Get blockhash
            let blockhashInfo = try await rpc.getLatestBlockhash()

            // 2. Build a transaction
            let tx = try Transaction(
                feePayer: publicKey,
                blockhash: blockhashInfo.blockhash
            ) {
                SystemProgram.transfer(
                    from: publicKey,
                    to: publicKey, // sending to self (example)
                    lamports: 100_000
                )
            }

            // 3. Sign + send
            let result = try await wallet.signAndSendTransaction(
                transaction: tx,
                sendOptions: SendOptions(
                    skipPreflight: false,
                    preflightCommitment: .confirmed
                )
            )

            statusMessage = "Transaction sent! Signature: \(result.signature)"

        } catch SolanaWalletAdapterError.userRejectedRequest {
            statusMessage = "User rejected the request"
        } catch {
            statusMessage = "Error: \(error)"
        }
    }

    // MARK: - Disconnect

    func disconnect() async {
        guard let wallet = connectedWallet,
              let pubkey = wallet.publicKey
        else {
            statusMessage = "No wallet to disconnect"
            return
        }

        try? await wallet.disconnect()
        try? await manager.unpair(publicKey: pubkey)

        connectedWallet = nil
        statusMessage = "Disconnected"
    }
}

// MARK: - UI

struct ContentView: View {
    @StateObject var vm = WalletViewModel()

    var body: some View {
        VStack(spacing: 24) {

            Text("SolanaWalletAdapterKit Demo")
                .font(.title.bold())

            Text(vm.statusMessage)
                .font(.callout)
                .foregroundStyle(.secondary)
                .multilineTextAlignment(.center)

            if vm.connectedWallet == nil {
                Button("Connect Phantom") {
                    Task { await vm.connectPhantom() }
                }
                .buttonStyle(.borderedProminent)
            } else {
                Button("Send Test Transaction") {
                    Task { await vm.sendTestTransaction() }
                }
                .buttonStyle(.bordered)

                Button("Disconnect") {
                    Task { await vm.disconnect() }
                }
                .buttonStyle(.bordered)
                .tint(.red)
            }

            Spacer()
        }
        .padding()
    }
}

```

## SOL Transfer View

Complete SOL transfer implementation with validation.

```swift
import SwiftUI
import SolanaWalletAdapterKit

struct TransferSOLView: View {
    @EnvironmentObject var walletManager: WalletConnectionManager
    @Environment(\.dismiss) var dismiss

    @State private var recipientAddress = ""
    @State private var amount = ""
    @State private var memo = ""
    @State private var isProcessing = false
    @State private var errorMessage: String?
    @State private var successSignature: String?

    var body: some View {
        Form {
            Section("Transfer Details") {
                TextField("Recipient Address", text: $recipientAddress)
                    .textInputAutocapitalization(.never)
                    .autocorrectionDisabled()
                    .font(.system(.body, design: .monospaced))

                TextField("Amount (SOL)", text: $amount)
                    .keyboardType(.decimalPad)

                TextField("Memo (Optional)", text: $memo)
            }

            if let error = errorMessage {
                Section {
                    Text(error)
                        .foregroundColor(.red)
                        .font(.caption)
                }
            }

            if let signature = successSignature {
                Section("Success") {
                    VStack(alignment: .leading, spacing: 8) {
                        Text("Transaction sent!")
                            .foregroundColor(.green)
                            .fontWeight(.bold)

                        Text("Signature:")
                            .font(.caption)
                            .foregroundColor(.secondary)

                        Text(signature)
                            .font(.system(.caption, design: .monospaced))
                            .lineLimit(2)
                    }
                }
            }

            Section {
                Button(action: sendSOL) {
                    if isProcessing {
                        HStack {
                            ProgressView()
                            Text("Processing...")
                        }
                    } else {
                        Text("Send SOL")
                            .frame(maxWidth: .infinity)
                    }
                }
                .disabled(isProcessing || !isValid)
            }
        }
        .navigationTitle("Send SOL")
    }

    private var isValid: Bool {
        !recipientAddress.isEmpty &&
        !amount.isEmpty &&
        Double(amount) != nil &&
        Double(amount)! > 0
    }

    private func sendSOL() {
        Task {
            isProcessing = true
            errorMessage = nil
            successSignature = nil

            do {
                guard let wallet = walletManager.connectedWallets[0] else {
                    throw SolanaWalletAdapterError.notConnected
                }

                // Validate amount
                guard let amountDouble = Double(amount) else {
                    throw ValidationError.invalidAmount
                }
                let lamports = UInt64(amountDouble * 1_000_000_000)

                // Validate recipient
                let recipient = try PublicKey(string: recipientAddress)

                // Create RPC client
                let rpc = SolanaRPCClient(endpoint: .mainnet)

                // Get blockhash
                let blockhash = try await rpc.getLatestBlockhash().blockhash

                // Build transaction
                let transaction = try Transaction(
                    feePayer: wallet.publicKey!,
                    blockhash: blockhash
                ) {
                    SystemProgram.transfer(
                        from: wallet.publicKey!,
                        to: recipient,
                        lamports: Int64(lamports)
                    )

                    if !memo.isEmpty {
                        MemoProgram.publishMemo(
                            account: wallet.publicKey!,
                            memo: memo
                        )
                    }
                }

                // Sign and send
                let result = try await wallet.signAndSendTransaction(
                    transaction: transaction,
                    sendOptions: SendOptions(
                        maxRetries: 3,
                        skipPreflight: false,
                        preflightCommitment: .confirmed
                    )
                )

                successSignature = result.signature

                // Clear form
                DispatchQueue.main.asyncAfter(deadline: .now() + 2) {
                    dismiss()
                }
            } catch SolanaWalletAdapterError.userRejectedRequest {
                errorMessage = "Transaction cancelled"
            } catch SolanaWalletAdapterError.transactionRejected(let message) {
                errorMessage = "Transaction rejected: \(message)"
            } catch {
                errorMessage = "Error: \(error.localizedDescription)"
            }

            isProcessing = false
        }
    }
}

enum ValidationError: Error {
    case invalidAmount
    case invalidAddress
}
```

---

## Token Transfer View

SPL token transfer with ATA creation.

```swift
import SwiftUI
import SolanaWalletAdapterKit

struct TransferTokenView: View {
    @EnvironmentObject var walletManager: WalletConnectionManager
    @Environment(\.dismiss) var dismiss

    @State private var tokenMint = ""
    @State private var recipientAddress = ""
    @State private var amount = ""
    @State private var decimals = "6"
    @State private var isProcessing = false
    @State private var errorMessage: String?
    @State private var successSignature: String?

    var body: some View {
        Form {
            Section("Token Details") {
                TextField("Token Mint Address", text: $tokenMint)
                    .textInputAutocapitalization(.never)
                    .autocorrectionDisabled()
                    .font(.system(.body, design: .monospaced))

                TextField("Decimals", text: $decimals)
                    .keyboardType(.numberPad)
            }

            Section("Transfer Details") {
                TextField("Recipient Address", text: $recipientAddress)
                    .textInputAutocapitalization(.never)
                    .autocorrectionDisabled()
                    .font(.system(.body, design: .monospaced))

                TextField("Amount", text: $amount)
                    .keyboardType(.decimalPad)
            }

            if let error = errorMessage {
                Section {
                    Text(error)
                        .foregroundColor(.red)
                        .font(.caption)
                }
            }

            if let signature = successSignature {
                Section("Success") {
                    VStack(alignment: .leading, spacing: 8) {
                        Text("Tokens sent!")
                            .foregroundColor(.green)
                            .fontWeight(.bold)

                        Text(signature)
                            .font(.system(.caption, design: .monospaced))
                            .lineLimit(2)
                    }
                }
            }

            Section {
                Button(action: sendTokens) {
                    if isProcessing {
                        HStack {
                            ProgressView()
                            Text("Processing...")
                        }
                    } else {
                        Text("Send Tokens")
                            .frame(maxWidth: .infinity)
                    }
                }
                .disabled(isProcessing || !isValid)
            }
        }
        .navigationTitle("Send Tokens")
    }

    private var isValid: Bool {
        !tokenMint.isEmpty &&
        !recipientAddress.isEmpty &&
        !amount.isEmpty &&
        Double(amount) != nil &&
        UInt8(decimals) != nil
    }

    private func sendTokens() {
        Task {
            isProcessing = true
            errorMessage = nil
            successSignature = nil

            do {
                guard let wallet = walletManager.connectedWallet else {
                    throw SolanaWalletAdapterError.notConnected
                }

                // Parse inputs
                guard let amountDouble = Double(amount),
                      let decimalsUInt8 = UInt8(decimals) else {
                    throw ValidationError.invalidAmount
                }

                let mint = try PublicKey(tokenMint)
                let recipient = try PublicKey(recipientAddress)

                // Calculate amount in smallest unit
                let lamports = UInt64(amountDouble * pow(10.0, Double(decimalsUInt8)))

                // Calculate ATAs
                let fromATA = try PublicKey.findProgramAddress(
                    seeds: [
                        wallet.publicKey!.bytes,
                        try PublicKey("TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA").bytes,
                        mint.bytes
                    ],
                    programId: try PublicKey("ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL")
                ).0

                let toATA = try PublicKey.findProgramAddress(
                    seeds: [
                        recipient.bytes,
                        try PublicKey("TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA").bytes,
                        mint.bytes
                    ],
                    programId: try PublicKey("ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL")
                ).0

                // Get blockhash
                let rpc = SolanaRPCClient(endpoint: .mainnet)
                let blockhash = try await rpc.getLatestBlockhash().blockhash

                // Build transaction
                let transaction = try Transaction(
                    feePayer: wallet.publicKey!,
                    blockhash: blockhash
                ) {
                    // Create recipient ATA
                    AssociatedTokenProgram.createAssociatedTokenAccount(
                        payer: wallet.publicKey!,
                        associatedToken: toATA,
                        owner: recipient,
                        mint: mint
                    )

                    // Transfer tokens
                    TokenProgram.transferChecked(
                        source: fromATA,
                        mint: mint,
                        destination: toATA,
                        authority: wallet.publicKey!,
                        amount: lamports,
                        decimals: decimalsUInt8
                    )
                }

                // Sign and send
                let result = try await (wallet as! PhantomWallet).signAndSendTransaction(
                    transaction: transaction,
                    sendOptions: SendOptions(maxRetries: 3)
                )

                successSignature = result.signature

                DispatchQueue.main.asyncAfter(deadline: .now() + 2) {
                    dismiss()
                }
            } catch {
                errorMessage = "Error: \(error.localizedDescription)"
            }

            isProcessing = false
        }
    }
}
```

---

## Sign Message View

Message signing implementation.

```swift
import SwiftUI
import SolanaWalletAdapterKit

struct SignMessageView: View {
    @EnvironmentObject var walletManager: WalletManager

    @State private var message = ""
    @State private var displayFormat: SignMessageDisplay = .utf8
    @State private var signature: String?
    @State private var isProcessing = false
    @State private var errorMessage: String?

    var body: some View {
        Form {
            Section("Message") {
                TextEditor(text: $message)
                    .frame(height: 120)
                    .font(.system(.body, design: .monospaced))

                Picker("Display Format", selection: $displayFormat) {
                    Text("UTF-8").tag(SignMessageDisplay.utf8)
                    Text("Hex").tag(SignMessageDisplay.hex)
                }
            }

            if let error = errorMessage {
                Section {
                    Text(error)
                        .foregroundColor(.red)
                        .font(.caption)
                }
            }

            if let sig = signature {
                Section("Signature") {
                    Text(sig)
                        .font(.system(.caption, design: .monospaced))
                        .lineLimit(3)
                }
            }

            Section {
                Button(action: signMessage) {
                    if isProcessing {
                        HStack {
                            ProgressView()
                            Text("Signing...")
                        }
                    } else {
                        Text("Sign Message")
                            .frame(maxWidth: .infinity)
                    }
                }
                .disabled(message.isEmpty || isProcessing)
            }
        }
        .navigationTitle("Sign Message")
    }

    private func signMessage() {
        Task {
            isProcessing = true
            errorMessage = nil
            signature = nil

            do {
                guard let wallet = walletManager.connectedWallet else {
                    throw SolanaWalletAdapterError.notConnected
                }

                guard let messageData = message.data(using: .utf8) else {
                    throw ValidationError.invalidMessage
                }

                let result = try await (wallet as! PhantomWallet).signMessage(
                    message: messageData,
                    display: displayFormat
                )

                signature = result.signature.base58EncodedString
            } catch SolanaWalletAdapterError.userRejectedRequest {
                errorMessage = "Signing cancelled"
            } catch {
                errorMessage = "Error: \(error.localizedDescription)"
            }

            isProcessing = false
        }
    }
}

extension ValidationError {
    static let invalidMessage = ValidationError.invalidAmount
}
```

---

## Multi-Wallet Support

Managing multiple wallet connections.

```swift
import SwiftUI
import SolanaWalletAdapterKit

struct MultiWalletView: View {
    @StateObject private var manager = MultiWalletManager()

    var body: some View {
        List {
            Section("Connected Wallets") {
                ForEach(manager.connectedWallets, id: \.type) { info in
                    WalletRow(info: info, manager: manager)
                }
            }

            Section("Available Wallets") {
                ForEach(manager.availableWalletTypes, id: \.self) { type in
                    if !manager.isConnected(type) {
                        Button("Connect \(type.rawValue.capitalized)") {
                            Task {
                                await manager.connect(type)
                            }
                        }
                    }
                }
            }
        }
        .navigationTitle("Multi-Wallet")
        .task {
            await manager.recoverAll()
        }
    }
}

struct WalletRow: View {
    let info: WalletInfo
    let manager: MultiWalletManager

    var body: some View {
        HStack {
            VStack(alignment: .leading) {
                Text(info.type.rawValue.capitalized)
                    .font(.headline)

                Text(info.publicKey.base58EncodedString)
                    .font(.system(.caption, design: .monospaced))
                    .lineLimit(1)
                    .truncationMode(.middle)
            }

            Spacer()

            Button("Disconnect") {
                Task {
                    await manager.disconnect(info.type)
                }
            }
            .foregroundColor(.red)
        }
    }
}

struct WalletInfo {
    let type: WalletType
    let publicKey: PublicKey
}

@MainActor
class MultiWalletManager: ObservableObject {
    @Published var connectedWallets: [WalletInfo] = []

    private let connectionManager: WalletConnectionManager
    private let appIdentity: AppIdentity

    let availableWalletTypes: [WalletType] = [.phantom, .solflare, .backpack]

    init() {
        self.appIdentity = AppIdentity(
            name: "Multi-Wallet App",
            url: URL(string: "https://myapp.com")!,
            icon: "https://myapp.com/icon.png"
        )

        self.connectionManager = WalletConnectionManager(
            availableWallets: [
                PhantomWallet.self,
                SolflareWallet.self,
                BackpackWallet.self
            ],
            storage: KeychainStorage()
        )
    }

    func recoverAll() async {
        do {
            try await connectionManager.recoverWallets()
            updateConnectedWallets()
        } catch {
            print("Recovery error: \(error)")
        }
    }

    func connect(_ type: WalletType) async {
        do {
            switch type {
            case .phantom:
                try await connectionManager.pair(
                    PhantomWallet.self,
                    for: appIdentity,
                    cluster: .mainnet
                )
            case .solflare:
                try await connectionManager.pair(
                    SolflareWallet.self,
                    for: appIdentity,
                    cluster: .mainnet
                )
            case .backpack:
                try await connectionManager.pair(
                    BackpackWallet.self,
                    for: appIdentity,
                    cluster: .mainnet
                )
            }
            updateConnectedWallets()
        } catch {
            print("Connection error: \(error)")
        }
    }

    func disconnect(_ type: WalletType) async {
        do {
            try await connectionManager.unpair(walletType: type)
            updateConnectedWallets()
        } catch {
            print("Disconnect error: \(error)")
        }
    }

    func isConnected(_ type: WalletType) -> Bool {
        connectedWallets.contains { $0.type == type }
    }

    private func updateConnectedWallets() {
        connectedWallets = connectionManager.wallets.compactMap { type, wallet in
            guard let publicKey = wallet.publicKey else { return nil }
            return WalletInfo(type: type, publicKey: publicKey)
        }
    }
}
```

---

## Error Handling Patterns

Best practices for handling errors.

```swift
import SolanaWalletAdapterKit

// Comprehensive error handling
func handleTransaction() async {
    do {
        let result = try await wallet.signAndSendTransaction(transaction: tx)
        await showSuccess(result.signature)
    } catch SolanaWalletAdapterError.userRejectedRequest(let message) {
        // User cancelled - don't show as error
        print("User cancelled: \(message)")
    } catch SolanaWalletAdapterError.transactionRejected(let message) {
        // Transaction failed validation
        await showError("Transaction failed: \(message)")
    } catch SolanaWalletAdapterError.notConnected {
        // Wallet not connected
        await showError("Please connect your wallet first")
    } catch SolanaWalletAdapterError.invalidInput(let message) {
        // Invalid parameters
        await showError("Invalid input: \(message)")
    } catch {
        // Unexpected errors
        await showError("Unexpected error: \(error.localizedDescription)")
    }
}

// Retry logic
func sendWithRetry(maxAttempts: Int = 3) async throws -> String {
    var lastError: Error?

    for attempt in 1...maxAttempts {
        do {
            let result = try await wallet.signAndSendTransaction(transaction: tx)
            return result.signature
        } catch SolanaWalletAdapterError.userRejectedRequest {
            // Don't retry user cancellations
            throw SolanaWalletAdapterError.userRejectedRequest("Cancelled")
        } catch {
            lastError = error
            if attempt < maxAttempts {
                try await Task.sleep(nanoseconds: UInt64(attempt) * 1_000_000_000)
            }
        }
    }

    throw lastError ?? SolanaWalletAdapterError.internalError("Retry failed")
}
```

---

## Testing Examples

Unit testing wallet integration.

```swift
import XCTest
@testable import YourApp
import SolanaWalletAdapterKit

// Mock storage for testing
class MockStorage: SecureStorage {
    var storage: [String: Data] = [:]

    func retrieve(key: String) async throws -> Data {
        guard let data = storage[key] else {
            throw NSError(domain: "MockStorage", code: 404)
        }
        return data
    }

    func retrieveAll() async throws -> [String: Data] {
        return storage
    }

    func store(_ data: Data, key: String) async throws {
        storage[key] = data
    }

    func clear(key: String) async throws {
        storage.removeValue(forKey: key)
    }
}

// Test wallet manager
class WalletManagerTests: XCTestCase {
    var mockStorage: MockStorage!
    var manager: WalletConnectionManager!

    override func setUp() {
        super.setUp()
        mockStorage = MockStorage()
        manager = WalletConnectionManager(
            availableWallets: [PhantomWallet.self],
            storage: mockStorage
        )
    }

    func testStoragePersistence() async throws {
        // Test that connections are persisted
        XCTAssertTrue(mockStorage.storage.isEmpty)

        // Connect wallet (would require actual wallet interaction in real test)
        // ...

        // Verify storage
        let all = try await mockStorage.retrieveAll()
        XCTAssertFalse(all.isEmpty)
    }
}

// Test transaction building
class TransactionBuilderTests: XCTestCase {
    func testSimpleTransfer() throws {
        let feePayer = try PublicKey("11111111111111111111111111111111")
        let recipient = try PublicKey("22222222222222222222222222222222")
        let blockhash = try Blockhash("11111111111111111111111111111111")

        let tx = try Transaction(feePayer: feePayer, blockhash: blockhash) {
            SystemProgram.transfer(
                from: feePayer,
                to: recipient,
                lamports: 1_000_000
            )
        }

        // Verify transaction structure
        XCTAssertNotNil(tx)
        // Additional assertions...
    }
}
```

---

## See Also

- [Getting Started Guide](Getting-Started)
- [API Reference](https://swak.solshare.team/documentation/)
- [Transaction Building Guide](Transactions)
- [Architecture](Architecture)
