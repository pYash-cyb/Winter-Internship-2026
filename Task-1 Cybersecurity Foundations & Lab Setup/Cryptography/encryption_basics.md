# Cryptography & Encryption Basics

## Key Concepts
- **Plaintext:** Readable original data.
- **Ciphertext:** Encrypted, unreadable output.
- **Key:** Secret value controlling encryption/decryption.
- **Algorithm:** Mathematical procedure performing the transformation.

## Symmetric vs. Asymmetric Encryption
| Type | Keys Used | Speed | Examples | Common Use |
| :--- | :--- | :--- | :--- | :--- |
| **Symmetric** | Same shared key | Fast | AES-256, ChaCha20 | Bulk data & disk encryption |
| **Asymmetric** | Public + Private key pair | Slower | RSA, ECC | Key exchange, digital signatures |

## Hashing vs. Encryption
- **Encryption** is reversible with the proper key.
- **Hashing** is one-way (fixed-length digest), used for integrity checks and password storage (e.g., SHA-256 for integrity; bcrypt/Argon2 for passwords). Avoid MD5/SHA-1 for security-sensitive uses.

## Encoding vs. Encryption
- **Encoding** (e.g., Base64, URL encoding) is for safe data representation and provides **no confidentiality**.

## My Notes
- `[Add key takeaways or definitions]`
