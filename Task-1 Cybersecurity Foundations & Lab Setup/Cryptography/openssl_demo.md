# OpenSSL Encryption & Decryption Demo

OpenSSL is an open-source cryptographic toolkit used for symmetric/asymmetric encryption, hashing, and X.509 certificate management.

---

## Step 1: Create a Sample Plaintext File

```bash
echo "This is a confidential lab test message" > secret.txt
```

## Step 2: Encrypt the File (AES-256-CBC)

```bash
openssl enc -aes-256-cbc -pbkdf2 -salt -in secret.txt -out encrypted.enc
```

You will be prompted to enter and confirm a passphrase. Using `-pbkdf2` applies proper key derivation alongside random salting.

## Step 3: Decrypt the File

```bash
openssl enc -aes-256-cbc -pbkdf2 -d -in encrypted.enc -out decrypted.txt
```

Enter the same passphrase used during encryption.

## Step 4: Verify Output

```bash
cat decrypted.txt
```

The original plaintext message should match `secret.txt`.

---

## Security Best Practices

- Never hardcode or share encryption passphrases or private keys.
- Use strong, high-entropy passphrases and modern key derivation (`-pbkdf2`).
- Prefer authenticated modes (such as AES-256-GCM) or strong ciphers over legacy algorithms like DES or RC4.

## Conclusion

This exercise demonstrates practical file-level confidentiality using OpenSSL symmetric encryption and verifies lossless decryption back to plaintext.
