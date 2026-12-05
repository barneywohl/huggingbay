# Verify a signed model lock

This example pins a Qwen2.5 0.5B Instruct model file by repository, revision, size, and SHA-256. The publisher signs those fields with Ed25519. [publisher.jwks.json](publisher.jwks.json) is the public key for this example. For your own project, obtain the trusted publisher key independently of the lock and keep the private signing key outside the project and CI runner.

From this directory, with native hbay 0.2.12 or newer:

```sh
hbay fetch hb.lock --dir models --keys publisher.jwks.json
hbay verify --lock hb.lock --dir models --keys publisher.jwks.json
```

`fetch` checks the signature before downloading and verifies file size and SHA-256 before installing the bytes. `verify` checks the lock and local files offline. This example downloads about 491 MB.

## GitHub Actions

Use a standard x86-64 Linux runner with Bash, curl, jq, and OpenSSL. After checking out your project, add this step. The public action is pinned to the exact revision used in the [successful hosted example](https://github.com/barneywohl/hugging-bay-agents/actions/runs/47552945883).

```yaml
- uses: barneywohl/homebrew-hbay/verify-model-lock@f9f3e93252c2a612eaddfa2a1e9c90782e82f4e3
  with:
    lock: hb.lock
    publisher-jwks: publisher.jwks.json
    model-dir: models
```

This repository also exposes the same action through [`verify-model-lock`](../../verify-model-lock/action.yml). If you use that entry point, pin it to a full commit SHA from this repository.

[Create and sign a lock for your project](https://huggingbay.xyz/docs/signed-model-lock.md)
