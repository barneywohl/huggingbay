# Hugging Bay

[Hugging Bay](https://huggingbay.xyz) is a verified catalog for finding open model files and checking which models fit your hardware. Downloads come from Hugging Face or the original source. Hugging Bay checks each verified download against its published SHA-256 and shows the recorded license for the model.

- [Tug](https://huggingbay.xyz/tug) is the desktop app for finding, downloading, and running models locally. [Tug source and releases](https://github.com/barneywohl/tug)
- [hbay](https://github.com/barneywohl/hbay-cli) is the native command-line tool for model discovery, verified downloads, and signed model locks. [CLI examples](examples/cli.md)
- The [remote MCP server](https://huggingbay.xyz/api/mcp) lets clients discover models, inspect exact files and checksums, and get local run plans. The read-only discovery tools require no API key. [Setup for Claude, ChatGPT, and Cursor](examples/mcp.md)

[Try a signed model lock](examples/signed-model-lock/README.md) locally or use the [GitHub Action](verify-model-lock/action.yml) in CI.

Hugging Bay is operated at `huggingbay.xyz` and has no affiliation with `thehuggingbay.io`.

[Security policy](SECURITY.md) · [Apache 2.0 license](LICENSE)
