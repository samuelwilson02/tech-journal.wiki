# Week 5 - Cryptography and Ciphers
## Terms
* **Cryptography** - the art of writing and solving codes
* **Cryptology** - the study of cryptography (making codes and breaking them)
* **Cipher** - method/code used to disguise text
* plaintext (original message) → encrypt → ciphertext (disguised message) → decrypt → plaintext

***

## CIA + NR in Cryptography
* **Confidentiality** - cryptography protects the privacy of data
* **Integrity** - ensures data has not been altered
* **Authentication** - verifies the user is who they say they are
* **Non-repudiation** - proves the user performed an activity so they can't deny it

***

## MFA - Multi-Factor Authentication
* uses at least 2 of the 3 factors:
  * **what you know** - password, PIN, username, security question
  * **what you have** - USB, smartphone, key card, email
  * **what you are** - biometrics (face, fingerprint, voice, retina)
* important to include multiple ways to log in, makes it much harder for attackers to obtain multiple factors
* has to be a mix of different categories
> password + security question = **not** MFA, both are what you know

***

## Symmetric Encryption
* one secret key unlocks both ways
* **pros** - fast, efficient, simple
* **cons** - distributing the key securely is a problem, can't use the same key with multiple parties
* examples: **Atbash cipher** (reverses the alphabet, A → Z), **Caesar cipher** (shifts letters)

***

## Asymmetric Encryption
* uses both a public and a private key (key pair)
* modern solution
* any message encrypted with the public key needs to be decrypted with the private key
> think padlock example - anyone can lock it with your public key, only your private key opens it
* your private key can also be used to verify your identity
* **pros** - no need to exchange keys
* **cons** - slow, requires more time and processing

***

## Data in Transit and at Rest
* **in transit** - conversations start with asymmetric encryption and then switch to symmetric for the rest of the conversation
  * modern protocols do encryption for us - SSL, TLS, SSH
* **at rest** - usually symmetric encryption for the whole disk, volume, or file
  * uses **AES** (Advanced Encryption Standard)
* data in use is expensive to encrypt because it also needs to be accessed

***

## Digital Certificates
* certificates are used by third parties to ensure trusted connections
* include the public key for the connection
* issued and signed by a certificate authority (trusted third party)
* systems exchange certificates with security protocols (SSL/TLS) during data transit

***

## Hash Functions
* algorithm that computes a fixed-length string from data, used to verify the integrity of files
* **MD5** - 128-bit digest
* **SHA-1** - 160-bit digest
* **SHA-2** - 256 and 512-bit digests
* if something is changed, the hash won't match

***

## Digital Signatures
* using digital certificates and hashes, a "virtual fingerprint" is created to ensure identity
* the sender can't deny sending a message they originated (non-repudiation)
