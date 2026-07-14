# Protocol

## Registration

Client -> Provider -> Registry

## Sending

1. Discover registry via DNS.
2. Fetch recipient certificate.
3. Verify registry signature.
4. Verify transparency proof.
5. Encrypt and sign.

## Receiving

1. Decrypt.
2. Verify sender signature.
3. Validate certificate.

Fallback to normal SMTP if no certificate exists.
