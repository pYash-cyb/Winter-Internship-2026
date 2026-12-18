# OpenSSL Hands-On Lab

**Author:** Yash Patel  
**Date:** `[YYYY-MM-DD]`

## Objective
Practice symmetric encryption/decryption, hashing, and inspecting keys/certificates locally using `openssl`.

## Lab Steps to Run
```bash
# 1. Create a sample text file
echo "Cybersecurity Lab Test" > sample.txt

# 2. Generate a SHA-256 hash
openssl dgst -sha256 sample.txt

# 3. Encrypt symmetrically with AES-256-CBC and PBKDF2
openssl enc -aes-256-cbc -pbkdf2 -salt -in sample.txt -out sample.enc

# 4. Decrypt back to verify integrity
openssl enc -d -aes-256-cbc -pbkdf2 -in sample.enc -out sample_decrypted.txt
cat sample_decrypted.txt
```

## My Output & Observations
```text
[Paste your terminal output here]
```

## Key Takeaways
- `[Summarize what you learned]`
