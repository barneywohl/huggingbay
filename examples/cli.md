# Native hbay CLI

Install the [native hbay CLI](https://huggingbay.xyz/developers/cli). On a supported Homebrew system, run `brew install barneywohl/hbay/hbay`. Use native hbay 0.2.12 or newer for the signed-lock example. The [hbay-cli source repository](https://github.com/barneywohl/hbay-cli) has build instructions.

```sh
hbay --help
hbay --json catalog "Qwen2.5 0.5B"
```

Use an exact artifact ID from the results with `hbay info "$ARTIFACT_ID"`. For a repeatable download with a pinned revision, file size and SHA-256, use the [signed model lock example](signed-model-lock/README.md).
