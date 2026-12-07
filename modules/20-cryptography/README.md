# Module 20: Cryptography

**Course:** CYB410 Ethical Hacking II, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** October 2026

Hashed, encrypted and signed data, created a self-signed certificate and encrypted a disk volume.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Encrypt and decrypt files and text, and chain hashes into an HMAC | CryptoForge, CyberChef | Screenshot |
| 2.1 | Create a self-signed certificate and bind it to an HTTPS site | IIS on Windows Server 2019 | Screenshot |
| 3.1 | Create an encrypted volume | VeraCrypt | Screenshot |
| 4.1 | Run hashing and encoding commands from prompts | ShellGPT | Screenshot |

## Results

- Chained MD5 and SHA-1 and wrapped the result in an HMAC with a secret key.
- Observed how browsers warn on a certificate that no certificate authority vouches for.

## Skills demonstrated

Hashing and integrity, Symmetric encryption, PKI and certificates, Disk encryption

## Defender's takeaway

Use certificates from a trusted CA, encrypt data at rest and prefer modern hashes such as SHA-256.

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 4 screenshots</summary>

**Lab 1.1:** Encrypt and decrypt files and text, and chain hashes into an HMAC

![Lab 1.1: Encrypt and decrypt files and text, and chain hashes into an HMAC](images/lab1-task1.webp)

**Lab 2.1:** Create a self-signed certificate and bind it to an HTTPS site

![Lab 2.1: Create a self-signed certificate and bind it to an HTTPS site](images/lab2-task1.webp)

**Lab 3.1:** Create an encrypted volume

![Lab 3.1: Create an encrypted volume](images/lab3-task1.webp)

**Lab 4.1:** Run hashing and encoding commands from prompts

![Lab 4.1: Run hashing and encoding commands from prompts](images/lab4-task1.webp)

</details>

[Back to all modules](../../README.md)
