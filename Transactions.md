# Transaction Building Guide

A comprehensive guide to building, signing, and sending Solana transactions using SolanaWalletAdapterKit.

## Table of Contents

- [Transaction Basics](#transaction-basics)
- [Instruction Builder DSL](#instruction-builder-dsl)
- [Common Patterns](#common-patterns)
- [System Program Operations](#system-program-operations)
- [Token Operations](#token-operations)
- [Associated Token Accounts](#associated-token-accounts)
- [Program Derived Addresses](#program-derived-addresses)
---

## Transaction Basics

### Transaction Structure

A Solana transaction consists of:

1. **Signatures**: Ed25519 signatures from required signers
2. **Message**: The transaction payload containing:
   - **Fee Payer**: Account paying transaction fees
   - **Recent Blockhash**: Proof of recency (valid ~60 seconds)
   - **Instructions**: List of program instructions to execute
   - **Account List**: All accounts involved in the transaction

### Creating a Basic Transaction

```swift
let transaction = try Transaction(
    feePayer: wallet.publicKey!,
    blockhash: blockhash
) {
    // Instructions go here
}
```

**Required Parameters:**
- `feePayer`: The account that will pay transaction fees
- `blockhash`: A recent blockhash from `getLatestBlockhash()`

**Optional Parameters:**
- `version`: `.legacy` (default) or `.v0` for versioned transactions

### Getting a Recent Blockhash

Always fetch a fresh blockhash before building transactions:

```swift
let rpc = SolanaRPCClient(endpoint: .mainnet) // make sure your cluster for your wallets and your RPC client match
let result = try await rpc.getLatestBlockhash()
let blockhash = result.blockhash
```

**Blockhash Validity:**
- Valid for approximately 60 seconds
- Can be reused for multiple transactions within validity window
- Expired blockhash = transaction rejected

---

## Instruction Builder DSL

SolanaWalletAdapterKit provides a declarative DSL for building instructions.
### Example Usage

```swift
let tx = try Transaction(feePayer: wallet.publicKey!, blockhash: blockhash) {
    // Multiple Static instruction
    MemoProgram.publishMemo(account: wallet.publicKey!, memo: "Batch transfer")
    SystemProgram.transfer( from: wallet.publicKey!, to: "recipientPublicKey", lamports: 10_000_000)

    // Loop
    for recipient in recipients {
        SystemProgram.transfer(
            from: wallet.publicKey!,
            to: recipient.publicKey,
            lamports: recipient.amount
        )
    }

    // Conditional
    if totalAmount > threshold {
        MemoProgram.publishMemo(
            account: wallet.publicKey!,
            memo: "Large transaction"
        )
    }
}
```

---

## Common Patterns

### Simple SOL Transfer

```swift
func transferSOL(
    from: PublicKey,
    to: PublicKey,
    lamports: UInt64,
    blockhash: Blockhash
) throws -> Transaction {
    try Transaction(feePayer: from, blockhash: blockhash) {
        SystemProgram.transfer(
            from: from,
            to: to,
            lamports: Int64(lamports)
        )
    }
}
```

### Multi-Recipient Payment

```swift
struct Recipient {
    let address: PublicKey
    let amount: UInt64
}

func batchPayment(
    from: PublicKey,
    recipients: [Recipient],
    blockhash: Blockhash
) throws -> Transaction {
    try Transaction(feePayer: from, blockhash: blockhash) {
        for recipient in recipients {
            SystemProgram.transfer(
                from: from,
                to: recipient.address,
                lamports: Int64(recipient.amount)
            )
        }
    }
}
```

### Transfer with Memo

```swift
func transferWithMemo(
    from: PublicKey,
    to: PublicKey,
    lamports: UInt64,
    memo: String,
    blockhash: Blockhash
) throws -> Transaction {
    try Transaction(feePayer: from, blockhash: blockhash) {
        SystemProgram.transfer(
            from: from,
            to: to,
            lamports: Int64(lamports)
        )
        MemoProgram.publishMemo(account: from, memo: memo)
    }
}
```

---

## System Program Operations

The System Program handles SOL transfers and account creation.

**Program ID:** `11111111111111111111111111111111`

### Transfer SOL

```swift
// Transfer 0.1 SOL
SystemProgram.transfer(
    from: wallet.publicKey!,
    to: try! PublicKey("RecipientAddressHere"),
    lamports: 100_000_000
)
```

### Create Account

```swift
// Create a new account owned by Token Program
let newAccountKeypair = /* generate keypair */

SystemProgram.createAccount(
    from: wallet.publicKey!,
    newAccount: newAccountKeypair.publicKey,
    lamports: rentExemptBalance,
    space: 165, // Size of token account
    owner: TokenProgram.programId
)
```

---

## Token Operations

The Token Program handles SPL token operations.

**Program ID:** `TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA`

### Transfer Tokens

```swift
// Transfer 100 tokens (assuming 6 decimals)
TokenProgram.transfer(
    source: sourceTokenAccount,
    destination: destTokenAccount,
    authority: wallet.publicKey!,
    amount: 100_000_000 // 100 * 10^6
)
```

### Transfer Tokens (Checked)

Safer version that validates decimals:

```swift
TokenProgram.transferChecked(
    source: sourceTokenAccount,
    mint: tokenMintAddress,
    destination: destTokenAccount,
    authority: wallet.publicKey!,
    amount: 100_000_000,
    decimals: 6
)
```

### Initialize Mint

```swift
// Create a new token with 9 decimals
TokenProgram.initializeMint(
    mint: newMintKeypair.publicKey,
    mintAuthority: wallet.publicKey!,
    freezeAuthority: wallet.publicKey!,
    decimals: 9
)
```

### Initialize Token Account
```swift
TokenProgram.initializeAccount(
    account: newTokenAccount,
    mint: tokenMintAddress,
    owner: wallet.publicKey!
)
```

### Mint Tokens
```swift
// Mint 1000 tokens (with 6 decimals)
TokenProgram.mintTo(
    mint: tokenMintAddress,
    destination: destinationTokenAccount,
    authority: mintAuthority,
    amount: 1_000_000_000 // 1000 * 10^6
)
```

### Close Token Account
```swift
// Close token account and return rent to wallet
TokenProgram.closeAccount(
    account: tokenAccountToClose,
    destination: wallet.publicKey!, // Receives remaining lamports
    authority: wallet.publicKey!
)
```
---

## Associated Token Accounts

Associated Token Accounts (ATAs) are deterministic token accounts derived from a wallet's public key and token mint.

**Program ID:** `ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL`

### Create Associated Token Account
```swift
// 1. Calculate ATA address
let ata = try PublicKey.findProgramAddress(
    seeds: [
        owner.bytes,
        TokenProgram.programId.bytes,
        tokenMint.bytes
    ],
    programId: AssociatedTokenProgram.programId
).0

// 2. Create the ATA
AssociatedTokenProgram.createAssociatedTokenAccount(
    payer: wallet.publicKey!,
    associatedToken: ata,
    owner: wallet.publicKey!,
    mint: tokenMint
)
```

---

## Program Derived Addresses

PDAs are deterministic addresses derived from seeds and a program ID.

### Find PDA

```swift
let (vaultPDA, vaultBump) = try PublicKey.findProgramAddress(
    seeds: [
        "vault".data(using: .utf8)!,
        userPublicKey.bytes,
        tokenMint.bytes
    ],
    programId: myProgramId
)
```

### Create PDA with Known Bump

```swift
let pda = try PublicKey.createProgramAddress(
    seeds: [
        "vault".data(using: .utf8)!,
        userPublicKey.bytes,
        Data([bump]) // Include bump seed
    ],
    programId: myProgramId
)
```

---

## See Also

- [Getting Started Guide](Getting-Started)
- [API Reference](https://swak.solshare.team/documentation/)
- [Examples](Examples)
- [Architecture](Architecture)
