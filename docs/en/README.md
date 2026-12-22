<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# cancellation

**Cancellation tokens and deadlines**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

A token tells running work that its result is no longer wanted. The work checks the token at points where it is safe to stop; nothing is interrupted from outside.

## Features

- One token shared by any number of copies: cancelling one cancels all
- Optional deadlines on the monotonic clock
- Child tokens with an earlier deadline
- The time remaining, for passing on to other calls

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add cancellation
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `cancellation.cancel` | `إلغاء.إلغاء` | The token and its operations |

## License

[MIT](../../LICENSE)
