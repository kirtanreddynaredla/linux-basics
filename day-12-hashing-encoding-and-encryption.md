# Day 12 - Hashing, Encoding and Encryption

**Time:** 60 minutes

## Goal
Understand and try the three things that are often confused: **encoding**, **hashing** and **encryption**, using real commands.

🔐 **Why this matters for security:** These are the CIA-triad building blocks:
* **Confidentiality** → encryption
* **Integrity** → hashing
* **Authentication / non-repudiation** → digital signatures and keys

| | Purpose | Reversible? | Needs a key? | Example |
|---|---|---|---|---|
| **Encoding** | change the *format* of data | Yes, by anyone | No | Base64 |
| **Hashing** | create a unique *fingerprint* | **No** (one-way) | No | SHA-256 |
| **Encryption** | keep data *secret* | Yes, **with the key** | **Yes** | AES, RSA |

---

## 1. Hashing - checking that data hasn't changed

A hash function turns **any** input into a fixed-length "fingerprint". The same input always gives the same hash; a tiny change gives a completely different one.

```bash
cd ~/lab
echo -n "hello" | sha256sum
```
Expected output:
```
2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824  -
```
(`echo -n` = don't add a newline. The `-` means "from standard input".)

Change **one letter**:
```bash
echo -n "Hello" | sha256sum
```
```
185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969  -
```
Completely different! This is the **avalanche effect**.

Other algorithms:
```bash
echo -n "hello" | md5sum
echo -n "hello" | sha1sum
echo -n "hello" | sha512sum
```
```
5d41402abc4b2a76b9719d911017c592  -
aaf4c61ddcc5e8a2dabede0f3b482cd9aea9434d  -
9b71d224bd62f3785d96d46ad3ea3d73319bfbc2890caadae2dff72519673ca72323c3d99ba5c11d7c7acc6e14b8c5da0c4663475c2e5c3adef46f73bcdec043  -
```
| Algorithm | Length | Status |
|---|---|---|
| MD5 | 128 bits (32 hex chars) | ❌ **broken** (collisions); fine for casual checks only |
| SHA-1 | 160 bits | ❌ **deprecated** |
| SHA-256 | 256 bits (64 hex) | ✅ recommended |
| SHA-512 | 512 bits | ✅ strong |

### Hashing a file (file integrity)
```bash
echo "Important contract: pay \$100" > contract.txt
sha256sum contract.txt | tee contract.sha256
```
```
<64-character-hash>  contract.txt
```
Verify later:
```bash
sha256sum -c contract.sha256
```
```
contract.txt: OK
```
Now **tamper** with it:
```bash
echo "Important contract: pay \$100000" > contract.txt
sha256sum -c contract.sha256
```
```
contract.txt: FAILED
sha256sum: WARNING: 1 computed checksum did NOT match
```
🔐 This is how you verify that a **downloaded file** is genuine (compare to the publisher's posted hash) and how tools like Tripwire/AIDE detect modified system files.

### Hash the system's own files
```bash
sha256sum /bin/ls /bin/cat
```
Security teams keep a list of these "known good" hashes and compare them regularly.

## 2. Passwords: why we hash AND salt them

```bash
echo -n "password123" | sha256sum
```
```
ef92b778bafe771e89245b89ecbc08a44a4e166c06659911881f383d4473e94f  -
```
That hash of a common password is in public "rainbow tables", so it's cracked instantly by lookup.

A **salt** (random extra data) makes every hash unique:
```bash
openssl passwd -6 "password123"
openssl passwd -6 "password123"
```
Expected output (**different each time**):
```
$6$Jx3kLmN1abcdWXYZ$1p9...long-hash...
$6$Qw8rTy2pefghUVWX$8zK...a-different-long-hash...
```
Format: `$6$` = SHA-512 crypt, then the **salt**, then the hash. This is the style stored in `/etc/shadow` (Day 5).

Even two users with the same password get different hashes, and precomputed tables become useless.

## 3. Encoding - Base64 (NOT security!)

```bash
echo -n "hello" | base64
```
```
aGVsbG8=
```
Decode:
```bash
echo "aGVsbG8=" | base64 -d
```
```
hello
```
Try a "password":
```bash
echo -n "password123" | base64
```
```
cGFzc3dvcmQxMjM=
```
```bash
echo "cGFzc3dvcmQxMjM=" | base64 -d
```
```
password123
```
⚠️ **Base64 is *not* encryption.** Anyone can decode it with no key. Beginners (and some bad software) wrongly "hide" secrets this way. Base64 exists so binary data can travel through text systems like email and web headers.

Other encodings:
```bash
echo -n "hello world" | xxd              # hexadecimal view
echo -n "hello world" | xxd -p
echo "Uryyb" | tr 'A-Za-z' 'N-ZA-Mn-za-m' # ROT13: a toy cipher (decodes to "Hello")
```
```
00000000: 6865 6c6c 6f20 776f 726c 64              hello world
68656c6c6f20776f726c64
Hello
```
ROT13 / Caesar-style ciphers are trivially breakable; they show *why* we need real encryption.

## 4. Symmetric encryption (one shared key)

The **same password/key** encrypts and decrypts. Fast; used for files and bulk data (AES).

```bash
echo "Meet me at the library at 5pm" > message.txt
openssl enc -aes-256-cbc -pbkdf2 -salt -in message.txt -out message.enc
```
It prompts:
```
enter AES-256-CBC encryption password:
Verifying - enter AES-256-CBC encryption password:
```
(Use a password you'll remember, e.g. `Lab-Pass-2026!`.)

Look at the result; it's gibberish:
```bash
cat message.enc
file message.enc
```
```
Salted__...unreadable binary...
message.enc: openssl enc'd data with salted password
```
Decrypt:
```bash
openssl enc -d -aes-256-cbc -pbkdf2 -in message.enc -out message_decrypted.txt
cat message_decrypted.txt
```
```
enter AES-256-CBC decryption password:
Meet me at the library at 5pm
```
Try the **wrong** password and you'll get `bad decrypt` or garbage. Without the key the data stays secret.

Confirm integrity:
```bash
sha256sum message.txt message_decrypted.txt
```
Both hashes should be identical.

Generate a strong random key/password:
```bash
openssl rand -hex 16
openssl rand -base64 18
```
```
9f2c4e1ab07d33c85de6b1a4f0925c7e
q8T3LzXn1vJ0pWm2YhR7aBc5
```

## 5. Asymmetric encryption (public / private key pair)

Two **mathematically linked keys**:
* **Public key** → share with everyone; used to **encrypt** (or verify signatures).
* **Private key** → keep **secret**; used to **decrypt** (or create signatures).

This solves the problem "how do I share a secret key with someone I've never met?" (It is the heart of HTTPS and SSH.)

### Create a key pair
```bash
openssl genpkey -algorithm RSA -out private.pem -pkeyopt rsa_keygen_bits:2048
openssl pkey -in private.pem -pubout -out public.pem
ls -l private.pem public.pem
```
```
-rw------- 1 student student 1704 Dec 25 13:30 private.pem
-rw-rw-r-- 1 student student  451 Dec 25 13:30 public.pem
```
Look at the public key:
```bash
cat public.pem
```
```
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA...
-----END PUBLIC KEY-----
```
Protect the private key:
```bash
chmod 600 private.pem
```

### Encrypt with the public key, decrypt with the private key
```bash
echo "Top secret: the answer is 42" > short.txt
openssl pkeyutl -encrypt -pubin -inkey public.pem -in short.txt -out short.enc
openssl pkeyutl -decrypt -inkey private.pem -in short.enc
```
Expected output:
```
Top secret: the answer is 42
```
(RSA can only encrypt small messages; real systems use it to exchange a symmetric key, then use AES for the data.)

### Digital signature (proves *who* wrote it and that it wasn't altered)
```bash
openssl dgst -sha256 -sign private.pem -out contract.sig contract.txt
openssl dgst -sha256 -verify public.pem -signature contract.sig contract.txt
```
```
Verified OK
```
Change the file and verify again:
```bash
echo "tampered" >> contract.txt
openssl dgst -sha256 -verify public.pem -signature contract.sig contract.txt
```
```
Verification failure
```

## 6. Quick look at a real certificate (HTTPS)

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```
Expected output (shortened):
```
subject=CN = example.com
issuer=C = US, O = DigiCert Inc, CN = DigiCert Global G2 TLS RSA SHA256 2020 CA1
notBefore=Jan 30 00:00:00 2026 GMT
notAfter=Mar  1 23:59:59 2027 GMT
```
This is the website's **certificate**: who it belongs to, who vouched for it (the **Certificate Authority**), and when it expires.
(Your real output will show the current certificate; only connect to sites you're allowed to, ordinary public websites are fine.)

## 7. Optional: GnuPG (`gpg`) quick encryption
```bash
gpg --symmetric --cipher-algo AES256 message.txt      # creates message.txt.gpg (asks for a passphrase)
gpg --decrypt message.txt.gpg
```
Used for email encryption and signing software releases.

---

## Cheat box for today

| Task | Command |
|---|---|
| Hash a string | `echo -n "text" \| sha256sum` |
| Hash a file | `sha256sum file` |
| Verify hashes | `sha256sum -c file.sha256` |
| Base64 encode / decode | `base64` / `base64 -d` |
| Encrypt a file (AES) | `openssl enc -aes-256-cbc -pbkdf2 -salt -in f -out f.enc` |
| Decrypt a file | `openssl enc -d -aes-256-cbc -pbkdf2 -in f.enc -out f` |
| Random key | `openssl rand -hex 16` |
| RSA key pair | `openssl genpkey -algorithm RSA -out private.pem -pkeyopt rsa_keygen_bits:2048` |
| Sign / verify | `openssl dgst -sha256 -sign/-verify ...` |

---

## ✅ Practice Challenge
1. Create `report.txt`, compute its SHA-256, change one character, and show that the hash changes.
2. Base64-encode your name, then decode it back.
3. Encrypt `report.txt` with AES-256 and prove you can decrypt it back to the same hash.
4. In your own words: why can't you "decrypt" a hash?

<details><summary>Answers</summary>

```bash
echo "Quarterly report" > report.txt; sha256sum report.txt
echo "Quarterly Report" > report.txt; sha256sum report.txt
echo -n "Sam" | base64 ; echo "U2Ft" | base64 -d
openssl enc -aes-256-cbc -pbkdf2 -salt -in report.txt -out report.enc
openssl enc -d -aes-256-cbc -pbkdf2 -in report.enc -out report_out.txt
sha256sum report.txt report_out.txt
```
4. A hash is one-way: many inputs are squeezed into a fixed-size fingerprint, so information is thrown away and can't be recovered. (Attackers can only *guess* inputs and compare hashes.)
</details>

## ❓ Quick Quiz
1. Is Base64 encryption?
2. Which key do you share in public-key cryptography?
3. Which property of the CIA triad do hashes help with?
4. Why add a salt to passwords before hashing?

<details><summary>Answers</summary>

1. No, it's reversible encoding with no key.
2. The public key (never the private key).
3. Integrity.
4. So identical passwords get different hashes and precomputed (rainbow) tables don't work.
</details>

⬅️ [Day 11](day-11-packages-and-patching.md) | ➡️ [Day 13 - SSH and Firewalls](day-13-ssh-and-firewalls.md)
