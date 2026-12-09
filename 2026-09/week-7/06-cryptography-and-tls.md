# Cryptography and TLS: use the right tool, never invent one

> **Most cryptographic failures are not broken maths. They are the wrong tool, a reused value or a key left lying around.**

⏱ ~25 min read · ~1 hour hands-on ([Lab 2](/2026-09/labs/week-7/02-auth-and-crypto/))
🔗 needs: [Authentication, sessions and JWT](/2026-09/week-7/05-authentication-sessions-jwt/) · [HTTP & Chrome DevTools](/2026-09/bridge-course/03-http-and-devtools/)

## Pick the tool by the job

| Job | Use | Never use |
|---|---|---|
| Store a **password** | A slow password hash: **argon2id** (or bcrypt, scrypt) | MD5, SHA-1 or plain SHA-256, encryption, or reversible storage |
| Prove data was **not changed** (with a shared secret) | **HMAC-SHA256** | A plain hash with a secret glued on |
| Check a file download | A published **checksum or signature** | "It looks right" |
| Keep data **secret** | Authenticated encryption: **AES-GCM** or **ChaCha20-Poly1305** | ECB mode, home-made schemes |
| Make a **random** token | `secrets` module / `os.urandom` | `random`, timestamps, counters |
| Send data over the network | **TLS** (HTTPS) | Plain HTTP, or HTTPS with certificate checks turned off |

Rule one: **do not invent your own cryptography.** Use a well-known library and its high-level interface.

## Hashing is not encryption

- **Encryption** is reversible with a key. **Hashing** is one-way.
- A **fast** hash (MD5, SHA-256) is for integrity. That speed is exactly why it is wrong for passwords: an attacker can try billions of guesses a second.
- A **password hash** is deliberately slow and uses a **salt** (a unique random value per password), so two users with the same password get different hashes.

### Why MD5 password storage fails

Juice Shop stores unsalted MD5 password hashes, which is why a leaked hash can be turned back into the password. I checked that the administrator's hash in Juice Shop 20.5 matches the MD5 of a weak, guessable password. That is the lesson: the algorithm is not the only issue, **weak passwords plus a fast hash** is fatal.

### Store passwords properly, and upgrade old ones

```python
import hashlib

from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher()


def verify_and_upgrade(stored: str, password: str):
    """Return (ok, new_hash_or_None). Accepts legacy MD5 hashes and upgrades them to argon2id on a good login."""
    if stored.startswith("$argon2"):
        try:
            ph.verify(stored, password)
        except VerifyMismatchError:
            return False, None
        return True, (ph.hash(password) if ph.check_needs_rehash(stored) else None)
    if hashlib.md5(password.encode()).hexdigest() == stored:   # legacy format
        return True, ph.hash(password)
    return False, None
```

If you have old weak hashes, **you cannot convert them in bulk** (you do not know the passwords). Upgrade each one **when its owner logs in**, as above.

```python
import hashlib

from pw import verify_and_upgrade


def test_legacy_md5_login_upgrades_the_hash():
    legacy = hashlib.md5(b"correct horse").hexdigest()
    ok, new = verify_and_upgrade(legacy, "correct horse")
    assert ok and new.startswith("$argon2id$")


def test_wrong_password_never_upgrades():
    legacy = hashlib.md5(b"correct horse").hexdigest()
    assert verify_and_upgrade(legacy, "nope") == (False, None)


def test_argon2_hash_verifies_and_needs_no_upgrade():
    _, new = verify_and_upgrade(hashlib.md5(b"pw").hexdigest(), "pw")
    assert verify_and_upgrade(new, "pw") == (True, None)
    assert verify_and_upgrade(new, "bad") == (False, None)
```

I ran these three tests against the function above: all pass.

When you compare secret values (tokens, HMACs), use a **constant-time comparison** so response time leaks nothing:

```python
import hmac

hmac.compare_digest(received_tag, expected_tag)
```

## The classic mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| **Reusing a nonce** with AES-GCM or a stream cipher | Two messages encrypted with the same key and nonce leak information about each other. | A fresh random nonce for every message. |
| **Hard-coded key** in source | Anyone with the repo has the key. | See [Secrets management](/2026-09/week-7/07-secrets-management/). |
| **`random` for tokens** | It is predictable. | `secrets.token_urlsafe(32)` |
| **Encrypting without authenticating** | An attacker can alter the ciphertext undetected. | Use an authenticated mode (AES-GCM). |
| **Turning off certificate checks** (`verify=False`) | You lose the whole point of TLS. | Fix the certificate problem instead. |
| **Rolling your own** scheme | Subtle flaws, no review. | Use a library's high-level API. |

You can see nonce reuse for yourself in a few lines. XOR the two ciphertexts and you get the XOR of the two plaintexts:

```python
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

aes = AESGCM(AESGCM.generate_key(bit_length=128))
nonce = os.urandom(12)
p1, p2 = b"PIN is 4821 for alice", b"PIN is 9937 for bobby"
c1, c2 = aes.encrypt(nonce, p1, None), aes.encrypt(nonce, p2, None)   # BUG: same nonce twice
leak = bytes(a ^ b for a, b in zip(c1[:len(p1)], c2[:len(p2)]))
print(leak == bytes(a ^ b for a, b in zip(p1, p2)))   # True: the ciphertexts leak the plaintexts' relationship
```

## TLS: what the padlock actually checks

When you open an `https://` site, your client checks, in order:

```mermaid
flowchart LR
    A[Connect] --> B[Server shows a certificate]
    B --> C{Signed by a CA you trust?}
    C --> D{Name matches the site?}
    D --> E{Not expired?}
    E --> F[Encrypted session]
```

Practise reading failures on purpose, using the safe test sites at `badssl.com` (allowed targets, see the [rules](/2026-09/week-7/00-rules-of-engagement/)). I tested these commands:

```bash
echo | openssl s_client -connect expired.badssl.com:443 -servername expired.badssl.com 2>/dev/null | grep "Verify return code"
# Verify return code: 10 (certificate has expired)

echo | openssl s_client -connect wrong.host.badssl.com:443 -servername wrong.host.badssl.com \
  -verify_hostname wrong.host.badssl.com 2>/dev/null | grep "Verify return code"
# Verify return code: 62 (hostname mismatch)
```

Without `-verify_hostname`, OpenSSL's `s_client` does not check the name at all, so the second command shows why clients must verify it. Browsers and libraries do this for you. **Never disable it.**

For a site you own, check the basics:

- **HTTPS everywhere**, with HTTP redirecting to it, and a valid certificate from a public CA (Let's Encrypt is free).
- **TLS 1.2 or higher.** Old protocol versions are refused by modern clients.
- **HSTS** (`Strict-Transport-Security` header) so browsers refuse to downgrade to HTTP.
- Tools such as `testssl.sh` or SSL Labs' public test report the details. Use them only on sites you own.

## Key management in one page

- **Never in code or Git.** Environment, a secrets manager or an encrypted file.
- **Separate keys** per environment and purpose.
- **Rotate** them on a schedule, and immediately after a suspected leak.
- **Least privilege**: a signing key should not also decrypt data.

## Check your own project

```text
How are my passwords stored? Which algorithm, and is there a salt?
Where do my keys live, and who can read them?
Do I ever disable certificate checks "just for now"?
Do I use random for anything security-related?
```

## Go deeper

- [OWASP: Password storage cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP: Cryptographic storage cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [badssl.com](https://badssl.com/)
