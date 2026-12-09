> **Moved.** This guard is now `postmark` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# postmark

**Email headers built through an API that refuses CRLF — header injection proven blocked both ways in CI.**

Email-header (CRLF) injection smuggles new headers into a message: a recipient
or subject field containing `\r\n` lets an attacker add `Bcc: evil@...` to steal
the mail, or a blank line to inject a whole new body. `postmark` shows the
injection **succeeding** in a raw, hand-built header block, then shows the
message API refusing the same input — on every push.

```
build_unsafe("victim@x\r\nBcc: evil@x", …)  ─► a Bcc: evil@x header appears   → INJECTION (the risk)
build_safe(  "victim@x\r\nBcc: evil@x", …)  ─► ValueError (CR/LF in header)    → REFUSED
build_safe(  subject="Hello\r\nBcc: …")     ─► ValueError (CR/LF in header)    → REFUSED
build_safe(  "victim@x", "Hello", "body")   ─► clean message, no Bcc           → OK
```

## How it works

[`postmark.py`](postmark.py):

- **`build_safe`** — assembles the message with `email.message.EmailMessage` and
  sets each field through the header API. A value containing a carriage return
  or linefeed raises `ValueError: Header values may not contain linefeed or
  carriage return characters`, so a field can never spill into a new header or
  into the body.
- **`build_unsafe`** — concatenates the fields into a raw header block, included
  only to demonstrate the injection in the tests.

Letting the library own header framing — rather than building the block by hand
— is what makes this safe.

## Run it

Requires Docker.

```bash
bash tests/run_hdrinject.sh
```

Expected tail:

```
 postmark header injection: 7 passed, 0 failed
```

## Layout

```
postmark.py            build_safe (EmailMessage API) + build_unsafe (the demo)
tests/test_postmark.py the two-way proof (injection demonstrated, then refused; benign builds cleanly)
tests/run_hdrinject.sh runs it in a pinned Python image
.github/workflows/     CI: the header-injection proof + shellcheck
```

## Limits (what this does and does not prove)

- **The same rule applies to any header sink.** HTTP response headers
  (`Location`, `Set-Cookie`) have the identical CRLF-splitting risk; use the
  framework's header API there too, never string concatenation. This repo
  demonstrates the email case.
- **Refusing CR/LF is necessary, not sufficient, for addresses.** Also validate
  that recipients are well-formed addresses and, for multi-recipient fields,
  that the count and domains are what you expect — a single valid-looking
  address can still be the wrong one.
- **Encode display names.** Non-ASCII or structured display names should go
  through the library's address/`Header` encoding, which `EmailMessage` does;
  don't hand-assemble `Name <addr>` strings.
- **`build_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
