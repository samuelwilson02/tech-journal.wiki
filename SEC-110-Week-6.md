# Week 6 - PKI and Hash Functions
## Review - CIA + NR
* **Confidentiality** - encryption/decryption algorithms
* **Integrity** - hash functions
* **Authenticity** - digital signatures and certificates
* **Non-repudiation** - digital signatures and certificates

***

## Hash Functions
* changes data of any size into a fixed amount every time, no matter the length/size
* hashes need to be efficient and avoid collisions
* usually used for password files - hashes are stored instead of the plain password

### Properties of cryptographic hashes
* **Variable input/fixed output** - any size data in, always the same number of bits out
* **Preimage resistant** - non-reversible
* **Collision resistant** - can't find two inputs with the same hash
* **Efficient** - fast to compute
* **Pseudorandom** - output looks random with no patterns

### Uses
* running files through hashing algorithms lets you verify the integrity of a file
  * every file has a hash, check your file against the record
  * verify downloads - the hash of the downloaded file should match the published one
* known malware also has hashes (blacklist)
* you can whitelist programs and only allow software that has verified hashes
* a change in a file's hash may mean an intrusion or virus
* digital signatures - the hash of the message is signed instead of the whole message
* file syncing (cloud storage) - only upload if the hash changed

***

## Hash Algorithms
| **Algorithm** | **Notes** |
| :--- | :--- |
| MD4, MD5 | 128-bit, not reliable, MD5 is compromised |
| SHA-1 | 160-bit, designed by the NSA, attacks found in 2005 so no longer considered secure |
| SHA-2 (SHA-256/512) | longer and more secure, the current standard |
* MD5 and SHA-1 are cheap/fast to compute, which also makes them easier to crack

***

## Salting
* adding a string of **random** characters to a password before it's hashed for extra layers of randomness
* prevents **rainbow tables** (precomputed hash lists used to crack passwords)
* acts as a modifier, prevents the same data (same password for 2 users) from having the same hash

***

## Steganography
* hiding data in plain sight to avoid detection
* embedding text in a picture, video, or audio file, hiding text in white space, metadata
* hackers use it to pass data along publicly (hiding malware in social media)
