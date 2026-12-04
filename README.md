# Secret Box (`mendozaezequiel310-blip`)


A containerized two-lock challenge box shipping only encrypted files.

## Build and Run

```bash
docker build -t secret-box https://github.com/mendozaezequiel310-blip/secret-box
docker run --rm secret-box
```

## Proving a Break

To prove you cracked Level 1 or Level 2, open a GitHub Issue on this repository with the SHA-256 hash of the flag (`echo -n 'FLAG{...}' | sha256sum`). Never post the flag itself, the shift, or the password.
