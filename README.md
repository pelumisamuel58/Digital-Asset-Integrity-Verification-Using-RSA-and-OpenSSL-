# Digital-Asset-Integrity-Verification-Using-RSA-and-OpenSSL
# Digital Asset Integrity Verification Using RSA and OpenSSL

## Project Overview

This project demonstrates how digital signatures can be used to verify the integrity and authenticity of digital assets using OpenSSL.

The practical exercise involved generating an RSA key pair, signing a digital document using the private key, and verifying the signature using the corresponding public key.

It also demonstrates how modifying a signed document affects the verification process.

## Project Objectives

- Understand the role of digital signatures in information security.
- Generate RSA public and private key pairs using OpenSSL.
- Apply SHA-256 hashing to digital documents.
- Create digital signatures using a private key.
- Verify digital signatures using a public key.
- Demonstrate how unauthorized modifications can be detected.

## Tools and Technologies

- Kali Linux
- OpenSSL
- RSA (Rivest–Shamir–Adleman)
- SHA-256
- Linux Terminal

## Practical Implementation

### 1. Generate an RSA Private Key

An encrypted RSA private key was generated using OpenSSL.

```bash
openssl genpkey -algorithm RSA -out user_private.pem -aes256
```

### 2. Extract the Public Key

The corresponding public key was derived from the private key.

```bash
openssl pkey -in user_private.pem -pubout -out user_public.pem
```

### 3. Create a Digital Asset

A sample text document was created to serve as the digital asset.

```bash
echo "My plan for 2027 is amazingly big" > plan2027.txt
```

### 4. Generate the Digital Signature

The private key was used to sign the document using SHA-256.

```bash
openssl dgst -sha256 -sign user_private.pem -out plan2027.sig plan2027.txt
```

### 5. Verify the Digital Signature

The public key was used to verify the signature.

```bash
openssl dgst -sha256 -verify user_public.pem -signature plan2027.sig plan2027.txt
```

**Expected result:**

```text
Verified OK
```

### 6. Test Document Integrity

The original document was modified to simulate an unauthorized change.

```bash
echo "My plan for 2027 is amazingly big." > plan2027.txt
```

The verification command was executed again.

**Observed result:**

```text
Verification failure
```

This demonstrates that modifying the signed content invalidates the original digital signature.

## Key Security Lessons

1. **Private Key Protection:** The private key must remain confidential and should never be shared publicly.
2. **Public Key Verification:** The public key allows recipients to verify signatures without accessing the private key.
3. **Data Integrity:** Digital signatures help identify whether signed content has been modified.
4. **Authenticity:** A valid signature provides evidence that the document was signed using the corresponding private key, assuming the public key's ownership has been trusted.
5. **SHA-256:** Cryptographic hashing helps ensure that changes to the document are detected during verification.

## Project Outcome

Successfully generated an RSA key pair, signed a digital document, and verified its authenticity and integrity using OpenSSL.

The exercise also demonstrated that modifying the original document causes digital signature verification to fail.

## Conclusion

This practical exercise strengthened my understanding of public-key cryptography and the role of digital signatures in protecting digital assets.

It provided hands-on experience with OpenSSL and demonstrated how cryptographic techniques can support data integrity and authenticity in cybersecurity.

## Disclaimer

This project was conducted in a controlled personal learning environment for educational purposes.


