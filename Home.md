# SolanaWalletAdapterKit

## Overview
**SolanaWalletAdapterKit** is a Swift library for integrating Solana wallets into iOS and macOS apps via deeplinks. It simplifies wallet connections, transaction signing, and message signing while supporting multiple wallet providers.

[![Swift](https://img.shields.io/badge/Swift-6.2-orange.svg)](https://swift.org)
[![Platforms](https://img.shields.io/badge/Platforms-iOS%2014%2B%20|%20macOS%2011%2B-blue.svg)](https://developer.apple.com)

### Key Features
- Multi-wallet support: Phantom, Solflare, Backpack
- Type-safe transaction builder with DSL
- Encrypted deeplink communication (Diffie-Hellman)
- Persistent sessions via Keychain
- Built-in programs: System, Token, AssociatedToken, Memo
- Async/await RPC client for Solana

### Supported Platforms
- iOS 14.0+
- macOS 11.0+
- Swift 6.2+

### Getting Started
To get started, add the package via Swift Package Manager and import it into your project:

```swift
dependencies: [
    .package(url: "https://github.com/The-SolShare-Team/SolanaWalletAdapterKit.git", from: "1.0.0")
]
```

## Quick Start

```swift
import SolanaWalletAdapterKit

// Register callback scheme
SolanaWalletAdapter.registerCallbackScheme("myapp")

// Create wallet
let appIdentity = AppIdentity(name: "My App", url: URL(string: "https://myapp.com")!, icon: "icon.png")
var wallet = PhantomWallet(for: appIdentity, cluster: .mainnet)

// Connect
try await wallet.connect()

// Build and send transaction
let rpc = SolanaRPCClient(endpoint: .mainnet)
let blockhash = try await rpc.getLatestBlockhash().blockhash

let tx = try Transaction(feePayer: wallet.publicKey!, blockhash: blockhash) {
    SystemProgram.transfer(from: wallet.publicKey!, to: "Recipient...", lamports: 1_000_000)
}

let result = try await wallet.signAndSendTransaction(transaction: tx)
```

### Handle Callbacks

**SwiftUI:**
```swift
.onOpenURL { url in
    SolanaWalletAdapter.handleOnOpenURL(url)
}
```