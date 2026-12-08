# Lab 2: Authentication, tokens and cryptography

> Test how sessions and tokens are handled, upgrade weak password storage without locking anyone out, and check a TLS setup.

⏱ ~3 hours
🔗 needs: [Authentication, sessions and JWT](/2026-09/week-7/05-authentication-sessions-jwt/) · [Cryptography and TLS](/2026-09/week-7/06-cryptography-and-tls/) · [Lab setup](/2026-09/week-7/01-lab-setup/)

> ⚖️ Your own Juice Shop and the `badssl.com` test sites only. Acknowledge the [rules](/2026-09/week-7/00-rules-of-engagement/) first.

## Part 1: Look at a real login (45 min)

In your proxy, log in to **your own** Juice Shop and answer from the traffic:

1. Is the session carried in a cookie or in an `Authorization` header? Which one?
2. Decode the token's payload (a JWT is Base64). What claims does it hold? Is there anything in it that should not be readable by the user?
3. Does the token have an `exp`? How long does it live?
4. On the Score Board, read the hints for *Password Strength*, *Unsigned JWT* and *Forged Signed JWT*. In your own words: what check is the server skipping in each case?

Print your flags, and note which authentication challenges you completed.

## Part 2: Test the token checks (45 min)

Take the verifier from the [authentication page](/2026-09/week-7/05-authentication-sessions-jwt/) and the four tests from section 7. Run them. Then add **three more tests**:

- A token signed with a **different key** is rejected.
- A token with a **missing `exp`** is rejected.
- A token whose `iss` differs from the expected issuer is rejected (add an `issuer=` argument to `verify`).

```bash
uv run --with pytest --with pyjwt pytest -q test_jwt.py
```

## Part 3: Upgrade old passwords (60 min)

Use `verify_and_upgrade` and its tests from the [cryptography page](/2026-09/week-7/06-cryptography-and-tls/).

1. Write a small script that stores users as `{email: hash}`, loads a table of **legacy MD5** hashes you generate yourself from made-up passwords, and logs each user in once.
2. After each successful login, replace the stored hash with the returned argon2id hash. After a failed login, change nothing.
3. Show before and after: the table starts with MD5 hashes and ends with argon2id hashes only for users who logged in.
4. In two sentences: why can you **not** upgrade the users who have not logged in?

Use **fake** accounts only.

## Part 4: Read TLS failures (30 min)

Run the two `openssl` checks from the [cryptography page](/2026-09/week-7/06-cryptography-and-tls/) against `expired.badssl.com` and `wrong.host.badssl.com`. Then check a third host from the `badssl.com` list of your choice. For each, record the verify code and say which of the three checks (trusted signer, matching name, not expired) failed.

## What to submit

- Part 1 answers and your flags
- Part 2 test file and output (7 tests passing)
- Part 3 script and the before and after table, plus the two-sentence answer
- Part 4 table of three hosts and their verify codes

## Grading

- **Auto-checked:** flags for the authentication challenges, and your JWT tests run against a hidden set of good and bad tokens.
- **Reviewed:** the Part 1 reasoning and the Part 3 explanation.
