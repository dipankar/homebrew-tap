# homebrew-tap

[![License](https://img.shields.io/github/license/dipankar/homebrew-tap)](LICENSE)

Homebrew tap for command-line tools by Dipankar Sarkar.

## Formulae

None yet. This repository does not contain a `Formula/` directory, so `brew install dipankar/tap/<name>` will not find anything today.

The agent-oriented CLIs below are installed with Cargo for now (see each README):

| Tool | Install |
|------|---------|
| [gdelt-cli](https://github.com/dipankar/gdelt-cli) | `cargo install gdelt` |
| [apollo-io-cli](https://github.com/dipankar/apollo-io-cli) | `cargo install apollo-io-cli` |
| [datalab-cli](https://github.com/dipankar/datalab-cli) | `cargo install datalab-cli` |
| [gsheet-cli](https://github.com/dipankar/gsheet-cli) | `cargo install gsheet-cli` |
| [hubspot-cli](https://github.com/dipankar/hubspot-cli) | `cargo install hubspot-cli` |

## Usage

Once formulae are added under `Formula/`:

```bash
brew install dipankar/tap/<name>

# or tap once, then install by name
brew tap dipankar/tap
brew install <name>
```

## License

MIT. See [LICENSE](LICENSE).
