# Architecture

## Flow

1. User generates OpenPGP key pair locally.
2. User uploads only the public key to their email provider.
3. Provider authenticates the user.
4. Provider registers the public key with the chosen registry.
5. Registry issues an identity certificate.
6. Registry appends the issuance to a transparency log.

## Registry Discovery

The recipient domain publishes a DNS record indicating the authoritative registry.

Example:

```
_openpgp-reg.example.com IN TXT "registry=registry.example.net"
```

The domain does not host keys; it only advertises the registry.
