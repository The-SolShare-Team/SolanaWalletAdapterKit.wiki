# Examples

Practical examples and complete implementations for common use cases with SolanaWalletAdapterKit.

## Table of Contents

- [Complete SwiftUI App](#complete-swiftui-app)
- [Starting Example](#starting-example)
- [SOL Transfer](#sol-transfer)
- [Token Transfer with ATA](#token-transfer-with-ata)
- [Sign Message View](#sign-message-view)
- [Transaction History](#transaction-history)

---

## Complete SwiftUI App

A demo app can be found in the accompanying repository [DemoAppWalletAdapterKit](https://github.com/The-SolShare-Team/DemoAppSolanaWalletAdapterKit).

---

## Starting Example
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

## SOL Transfer

```swift
func sendSOL(
    wallet: PhantomWallet,
    to recipient: String,
    amount: Double
) async throws -> String {
    let rpc = SolanaRPCClient(endpoint: .mainnet)

    // Convert SOL to lamports
    let lamports = UInt64(amount * 1_000_000_000)

    // Get recent blockhash
    let blockhash = try await rpc.getLatestBlockhash().blockhash

    // Build transaction
    let transaction = try Transaction(
        feePayer: wallet.publicKey!,
        blockhash: blockhash
    ) {
        SystemProgram.transfer(
            from: wallet.publicKey!,
            to: try PublicKey(recipient),
            lamports: Int64(lamports)
        )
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

    return result.signature
}
```

## Token Transfer with ATA
```swift
func transferTokensWithATA(
    from: PublicKey,
    to: PublicKey,
    tokenMint: PublicKey,
    amount: UInt64,
    decimals: UInt8,
    blockhash: Blockhash
) throws -> Transaction {
    // Calculate ATAs
    let fromATA = try PublicKey.findProgramAddress(
        seeds: [
            from.bytes,
            TokenProgram.programId.bytes,
            tokenMint.bytes
        ],
        programId: AssociatedTokenProgram.programId
    ).0

    let toATA = try PublicKey.findProgramAddress(
        seeds: [
            to.bytes,
            TokenProgram.programId.bytes,
            tokenMint.bytes
        ],
        programId: AssociatedTokenProgram.programId
    ).0

    return try Transaction(feePayer: from, blockhash: blockhash) {
        // Create recipient's ATA if needed
        // Note: In production, check if ATA exists first
        AssociatedTokenProgram.createAssociatedTokenAccount(
            payer: from,
            associatedToken: toATA,
            owner: to,
            mint: tokenMint
        )

        // Transfer tokens
        TokenProgram.transferChecked(
            source: fromATA,
            mint: tokenMint,
            destination: toATA,
            authority: from,
            amount: amount,
            decimals: decimals
        )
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

## See Also

- [Getting Started Guide](Getting-Started)
- [API Reference](https://swak.solshare.team/documentation/)
- [Transaction Building Guide](Transactions)
- [Architecture](Architecture)
