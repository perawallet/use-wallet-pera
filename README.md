# @perawallet/use-wallet-pera

[![npm version](https://img.shields.io/npm/v/@perawallet/use-wallet-pera)](https://www.npmjs.com/package/@perawallet/use-wallet-pera)
[![License](https://img.shields.io/github/license/perawallet/use-wallet-pera)](./LICENSE)

The [Pera Wallet](https://perawallet.app) adapter for [use-wallet](https://github.com/TxnLab/use-wallet), maintained by Pera.

It wraps [`@perawallet/connect`](https://github.com/perawallet/connect), so one adapter covers the Pera mobile app (WalletConnect), Pera Web and the Pera browser extension.

## Install

```bash
pnpm add @txnlab/use-wallet @perawallet/use-wallet-pera algosdk
```

If you use a framework adapter (`@txnlab/use-wallet-react`, `-vue`, `-solid` or `-svelte`), install it instead of `@txnlab/use-wallet`.

Requires `@txnlab/use-wallet` 5.x and `algosdk` 3.5.2 or later.

## Usage

```ts
import { WalletManager } from "@txnlab/use-wallet";
import { pera } from "@perawallet/use-wallet-pera";

const manager = new WalletManager({
  wallets: [pera()],
});
```

`pera()` accepts every [`PeraWalletConnect` option](https://github.com/perawallet/connect#options) and passes them through unchanged, plus use-wallet's shared `metadata` option to change the name or icon shown for the wallet:

```ts
pera({
  shouldShowSignTxnToast: false,
  compactMode: true,
  metadata: { name: "Pera Wallet" },
});
```

The adapter supports MainNet and TestNet, transaction signing (`signTransactions` and `transactionSigner`) and ARC-60 data signing (`signData`).

### Empty signatures

With use-wallet 5.1 or later, the adapter asks Pera for each account's empty signature right after `connect()` and sets it as `WalletAccount.emptySignature`. It tells your app the account's type, and `emptyTransactionSigner` uses it to simulate with the right signature shape for fees. Pera answers without prompting the user.

- Pera Mobile and the Pera browser extension answer on MainNet and TestNet. Pera Web, Pera apps and extensions without support, and other networks leave the accounts' types unknown.
- `connect()` doesn't wait for the answer. If Pera doesn't answer within 30 seconds, the types stay unknown.
- A resumed session keeps the empty signatures it connected with. use-wallet clears an account's if the account was rekeyed since.
- With use-wallet 5.0, the adapter doesn't ask.
- A Falcon-1024 account's empty signature also lets `signData` sign with the `falcon-1024-det` scheme, from use-wallet 5.1.0-next.2. Pera versions that can't sign Falcon ARC-60 yet reject the request.

### Migrating from `@txnlab/use-wallet-pera`

Swap the package and the import. Nothing else changes:

```diff
- import { pera } from "@txnlab/use-wallet-pera";
+ import { pera } from "@perawallet/use-wallet-pera";
```

The wallet id is still `"pera"`, so sessions that use-wallet has already persisted are picked up as they are and users stay connected across the upgrade.

What's different from the TxnLab package:

- **Pera browser extension sessions.** Revoking a site from the extension's Connections screen now disconnects the wallet in your app. The old adapter only listened on the WalletConnect connector, which extension sessions don't have.
- **All connect options.** Options such as `singleAccount`, `shouldPreferExtension` and `algod` are passed through, not just `bridge`, `shouldShowSignTxnToast`, `chainId` and `compactMode`.
- **Typed signing errors.** A rejected or failed signing request throws use-wallet's `SignTxnsError` or `SignDataError`. The code is `4001` when the user cancelled and `4300` otherwise, and the original Pera error type is in `error.data.type`.
- **A strict response count.** If the wallet returns a different number of signed transactions than it was asked for, `signTransactions` throws instead of returning a misaligned array.
- **Sharing an app with other WalletConnect wallets.** From connect 1.7, Pera keeps its WalletConnect session under its own storage key, so it no longer competes with other WalletConnect v1 wallets for the shared one. Pera's session also resumes on page load while another wallet is active.

### Error handling

```ts
import { SignTxnsError } from "@txnlab/use-wallet";

try {
  await wallet.signTransactions(txns);
} catch (error) {
  if (error instanceof SignTxnsError && error.code === 4001) {
    // the user rejected the request in Pera
  }
}
```

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md). Report security issues through GitHub private vulnerability reporting on this repository, not in a public issue.

## Security

Please report vulnerabilities privately, never in a public issue. See the [security policy](https://github.com/perawallet/.github/blob/main/SECURITY.md).

## License

[MIT](./LICENSE). This package began as a fork of TxnLab's `@txnlab/use-wallet-pera`.
