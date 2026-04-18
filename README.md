# Ilsa_Maryam_Cipher_Stack

# CipherStack

A node-based cascade encryption builder built for the VYRO Hackathon.

## What It Does

CipherStack lets you visually construct an encryption pipeline by stacking cipher nodes in sequence. Plaintext flows through each node, getting transformed at every step. The final output is a ciphertext encrypted by every algorithm in your chain.

## Tech Stack

- **React** (Vite)
- **Tailwind CSS**
- **All cipher logic is custom-built** — no external crypto libraries

## Ciphers Available

| Cipher | Type | Config |
|---|---|---|
| Caesar | Configurable | Shift amount |
| XOR | Configurable | Key string |
| Vigenère | Configurable | Keyword |
| Rail Fence | Configurable | Number of rails |
| Base64 | Static | — |
| Reverse | Static | — |

## How to Run Locally

```bash
git clone <your-repo-url>
cd cipherstack
npm install
npm run dev
```

Open `http://localhost:5173`

## How to Use

1. Add cipher nodes from the **Cipher Library** (left panel)
2. Configure each node with your desired keys/values
3. Type your plaintext in the **Input** panel (right)
4. Click **▶ Run Encryption**
5. Copy the ciphertext output
6. Switch to **Decrypt** mode, paste the ciphertext, click **◀ Run Decryption**
7. You get back the exact original plaintext ✅

## Rules Met

- Minimum 3 configurable cipher types ✅
- Pipeline requires at least 3 nodes ✅
- Full encrypt + decrypt round-trip ✅
- Intermediate outputs visible on each node ✅
