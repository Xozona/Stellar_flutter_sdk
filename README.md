# [Stellar SDK for Flutter](https://github.com/Soneso/stellar_flutter_sdk)

![Dart](https://img.shields.io/badge/Dart-green.svg)
![Flutter](https://img.shields.io/badge/Flutter-blue.svg)
[![codecov](https://codecov.io/gh/Soneso/stellar_flutter_sdk/branch/master/graph/badge.svg)](https://codecov.io/gh/Soneso/stellar_flutter_sdk)
[![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-blue)](https://deepwiki.com/Soneso/stellar_flutter_sdk)

Build and sign Stellar transactions, query [Horizon](https://developers.stellar.org/docs/data/apis/horizon), and interact with [Soroban](https://developers.stellar.org/docs/build/smart-contracts/overview) smart contracts via RPC. Communicate with anchors and external services using built-in support for 21 Stellar Ecosystem Proposals (SEPs).

## Features

- Build, sign, and submit transactions with a fluent, typed builder API.
- Query Horizon for accounts, balances, transactions, operations, effects, offers, and order books.
- Stream live ledger updates through server-sent event subscriptions.
- Deploy and invoke Soroban smart contracts over RPC, including Stellar Asset Contract helpers.
- Support OpenZeppelin smart accounts with WebAuthn passkeys, multi-signer authorization, context rules, and policy contracts.
- Integrate with anchors and wallets through built-in support for 21 Stellar Ecosystem Proposals (SEPs).
- Encode and decode XDR, TXREP, and SEP-51 representations, with generated types kept current.
- Run on Android, iOS, and Flutter web from a single codebase.

## Table of contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Supported networks](#supported-networks)
- [Agent skill](#agent-skill)
- [Documentation](#documentation)
- [Smart Accounts (Passkey) support](#smart-accounts-passkey-support)
- [Web Support](#web-support)
- [Compatibility](#compatibility)
- [Common tasks](#common-tasks)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [Security](#security)
- [Community and support](#community-and-support)
- [Contributing](#contributing)
- [Versioning](#versioning)
- [Related SDKs](#related-sdks)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Requirements

- Dart SDK `>=3.8.0 <4.0.0` and Flutter `>=3.32.0`, matching `pubspec.yaml`.
- iOS 15.0 or newer as the deployment target. Smart account passkey features additionally need iOS 16 at runtime.
- Flutter web is supported; 64-bit integers use `BigInt` to stay exact on the web.

## Installation

```yaml
dependencies:
  stellar_flutter_sdk: ^3.12.0
```

```bash
flutter pub get
```

Requires Dart SDK >=3.8.0 <4.0.0 and Flutter >=3.32.0.

### iOS

Set your app's iOS deployment target to 15.0 or higher (`platform :ios, '15.0'` in `ios/Podfile`, and the Xcode project's iOS Deployment Target). Smart account passkey features additionally require iOS 16 at runtime; on iOS 15 those calls return a not-supported result while the rest of the SDK works normally.

## Quick start

Import the SDK with `import 'package:stellar_flutter_sdk/stellar_flutter_sdk.dart';`. The snippets assume the relevant builders and an `Asset`, `Network`, and `StellarSDK` instance are in scope.

## Quick examples

### Send a payment

Transfer XLM between accounts:

```dart
import 'package:stellar_flutter_sdk/stellar_flutter_sdk.dart';

Transaction transaction = TransactionBuilder(senderAccount)
    .addOperation(PaymentOperationBuilder(receiverId, Asset.NATIVE, '100').build())
    .build();
transaction.sign(senderKeyPair, Network.TESTNET);
await sdk.submitTransaction(transaction);
```

### Trust an asset

Enable your account to receive a token (like USDC):

```dart
Asset usdc = Asset.createNonNativeAsset('USDC', issuerAccountId);
Transaction transaction = TransactionBuilder(account)
    .addOperation(ChangeTrustOperationBuilder(usdc, ChangeTrustOperationBuilder.MAX_LIMIT).build())
    .build();
transaction.sign(accountKeyPair, Network.TESTNET);
await sdk.submitTransaction(transaction);
```

### Call a smart contract

Invoke a Soroban contract method:

```dart
SorobanClient client = await SorobanClient.forClientOptions(
    options: ClientOptions(
        sourceAccountKeyPair: keyPair,
        contractId: 'CABC...',
        network: Network.TESTNET,
        rpcUrl: 'https://soroban-testnet.stellar.org',
    ),
);
XdrSCVal result = await client.invokeMethod(name: 'hello', args: [XdrSCVal.forSymbol('World')]);
```

For complete walkthroughs, see the [documentation](documentation/).

### Your first end-to-end transaction

This walkthrough creates two accounts on testnet, funds them with FriendBot, sends a payment, and reads the result. It matches the [quick-start guide](documentation/quick-start.md).

```dart
import 'package:stellar_flutter_sdk/stellar_flutter_sdk.dart';

Future<void> main() async {
  KeyPair alice = KeyPair.random();
  KeyPair bob = KeyPair.random();

  await FriendBot.fundTestAccount(alice.accountId);
  await FriendBot.fundTestAccount(bob.accountId);

  StellarSDK sdk = StellarSDK.TESTNET;
  AccountResponse aliceAccount = await sdk.accounts.account(alice.accountId);

  PaymentOperation payment = PaymentOperationBuilder(
    bob.accountId,
    Asset.NATIVE,
    '100',
  ).build();

  Transaction transaction = TransactionBuilder(aliceAccount)
      .addOperation(payment)
      .build();
  transaction.sign(alice, Network.TESTNET);

  SubmitTransactionResponse response = await sdk.submitTransaction(transaction);
  if (response.success) {
    print('Payment sent: ${response.hash}');
  }
}
```

For the public network, replace `StellarSDK.TESTNET` with `StellarSDK.PUBLIC` and `Network.TESTNET` with `Network.PUBLIC`.

## Supported networks

The `Network` helper supplies the passphrase for a network, and each client takes a Horizon or RPC URL:

| Network | Horizon |
|---------|---------|
| Public (mainnet) | `https://horizon.stellar.org` |
| Testnet | `https://horizon-testnet.stellar.org` |
| Futurenet | `https://horizon-futurenet.stellar.org` |
| Custom or local | your own passphrase and server URL |

Soroban RPC endpoints follow the same pattern, for example `https://soroban-testnet.stellar.org`. Always sign with the passphrase of the network you submit to; the network rejects a signature made for another passphrase.

## Agent Skill

This repository includes an [Agent Skill](https://agentskills.io) that teaches AI coding agents how to use this SDK. See [skills/](skills/) for installation instructions.

## Documentation

| Guide | Description |
|-------|-------------|
| [Quick start](documentation/quick-start.md) | Your first transaction in 15 minutes |
| [Getting started](documentation/getting-started.md) | Keys, accounts, and fundamentals |
| [SDK usage](documentation/sdk-usage.md) | Transactions, operations, Horizon queries, streaming |
| [Soroban](documentation/soroban.md) | Smart contract deployment and interaction |
| [Smart Accounts](documentation/smart-accounts/README.md) | OpenZeppelin smart account support: passkeys, multi-signer authorization, context rules, policies |
| [SEPs](documentation/sep/) | Anchor integration, authentication, KYC, etc. |

## Smart Accounts (Passkey) support

This SDK ships first-class support for OpenZeppelin smart accounts on Stellar: WebAuthn passkey authentication on iOS, Android, and Web; multi-signer authorization; on-chain context rules; and policy contracts (threshold, weighted threshold, spending limit). An optional fee-bump relayer and credential indexer integrate transparently.

See the [Smart Accounts documentation](documentation/smart-accounts/README.md) for an overview, the [developer onboarding guide](documentation/smart-accounts/onboarding.md) for conceptual material, the [API reference](documentation/smart-accounts/api-reference.md) for every public symbol, and the per-platform WebAuthn setup guides: [iOS](documentation/smart-accounts/webauthn-ios.md), [Android](documentation/smart-accounts/webauthn-android.md), [Web](documentation/smart-accounts/webauthn-web.md). For a runnable reference implementation, see the [demo app](https://github.com/Soneso/flutter-oz-smartaccount-demo).

## Web Support

Starting with version 3.0.0, this SDK fully supports Flutter web. All 64-bit integer types have been migrated to BigInt to address JavaScript's 53-bit number precision limitation.

If you are upgrading from version 2.x, please refer to the [Migration Guide](v3_migration_guide.md) for details on breaking changes and how to update your code.

## Compatibility

- [Horizon API compatibility matrix](compatibility/horizon/HORIZON_COMPATIBILITY_MATRIX.md)
- [RPC API compatibility matrix](compatibility/rpc/RPC_COMPATIBILITY_MATRIX.md)
- [SEP support matrices](compatibility/sep/)


## Common tasks

Short, self-contained snippets for frequent jobs. The [SDK usage guide](documentation/sdk-usage.md) has the full detail behind each one.

### Load an account and read its balances

```dart
StellarSDK sdk = StellarSDK.TESTNET;
AccountResponse account = await sdk.accounts.account(accountId);
for (Balance balance in account.balances) {
  print('${balance.assetType} ${balance.balance}');
}
```

### Create a new account

```dart
CreateAccountOperation createOp =
    CreateAccountOperationBuilder(newAccountId, '10').build();
```

### Trust an asset

```dart
Asset usd = AssetTypeCreditAlphaNum4('USD', issuerAccountId);
ChangeTrustOperation trustOp = ChangeTrustOperationBuilder(usd, '10000').build();
```

### Store data on an account

```dart
import 'dart:convert';
import 'dart:typed_data';

ManageDataOperation setData = ManageDataOperationBuilder(
  'config',
  Uint8List.fromList(utf8.encode('production')),
).build();
ManageDataOperation deleteData = ManageDataOperationBuilder('config', null).build();
```

### Stream incoming payments

```dart
import 'dart:async';

StreamSubscription<OperationResponse> sub = sdk.payments
    .forAccount(accountId)
    .cursor('now')
    .stream()
    .listen((OperationResponse op) {
  if (op is PaymentOperationResponse) {
    print('${op.amount} from ${op.from}');
  }
});
```

### Call a Soroban contract

```dart
SorobanClient client = await SorobanClient.forClientOptions(
  options: ClientOptions(
    sourceAccountKeyPair: keyPair,
    contractId: contractId,
    network: Network.TESTNET,
    rpcUrl: 'https://soroban-testnet.stellar.org',
  ),
);
XdrSCVal result = await client.invokeMethod(
  name: 'hello',
  args: [XdrSCVal.forSymbol('World')],
);
```

## FAQ

**Does the SDK support mainnet, testnet, and futurenet?**
Yes. Use `StellarSDK.PUBLIC` with `Network.PUBLIC`, `StellarSDK.TESTNET` with `Network.TESTNET`, or `StellarSDK.FUTURENET` with `Network.FUTURENET`. Always sign with the passphrase of the network you submit to.

**How do I fund a testnet account?**
Call `FriendBot.fundTestAccount(accountId)`. It only works on testnet; on the public network an existing funded account creates new accounts with `CreateAccountOperationBuilder`.

**Why must I load the account before building a transaction?**
The `AccountResponse` holds the current sequence number that `TransactionBuilder` reads. A stale sequence number fails with `tx_bad_seq`, so reload the account and rebuild.

**Does the SDK work on Flutter web?**
Yes, since version 3.0.0. 64-bit integers are `BigInt`, so values stay exact on the web. See [Web Support](#web-support).

**Where is the API reference?**
The generated [API reference](https://soneso.github.io/stellar_flutter_sdk/) documents every public declaration. The guides under [documentation/](documentation/) cover tasks end to end.

## Troubleshooting

Most failures surface as a result code on the submission response. See [error handling](documentation/sdk-usage.md#error-handling) for the full flow.

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `tx_bad_seq` | The account sequence number changed since you loaded it. | Reload the account with `sdk.accounts.account()` and rebuild the transaction. |
| `tx_insufficient_fee` | The fee is below the current network minimum. | Raise the fee for the current network load. |
| `tx_insufficient_balance` | Not enough XLM to cover the fee and reserves. | Fund the account and keep the minimum reserve available. |
| `op_no_trust` | The destination has no trustline for the asset. | Create the trustline on the destination first. |
| `op_underfunded` | The source lacks the asset amount. | Check the source balance against the amount sent. |
| `op_low_reserve` | The operation would drop the account below the minimum reserve. | Leave enough XLM for the base reserve and open trustlines. |
| A valid signature is rejected | Signed with the wrong network passphrase. | Sign with the passphrase of the target network. |

For HTTP errors when querying Horizon, catch `ErrorResponse` and read its `code` and `body`. For a failed submission, read `response.extras?.resultCodes` for the transaction and operation result codes.

## Development

- Install dependencies with `flutter pub get`.
- Analyze with `dart analyze lib/ --fatal-warnings` and run the unit suite with `flutter test test/unit/`.
- Check formatting with `dart format --output=none --set-exit-if-changed lib test example/lib tool`.
- Read [CONTRIBUTING.md](CONTRIBUTING.md) for setup details and [AGENTS.md](AGENTS.md) for the definition of done.

## Security

Please report suspected vulnerabilities privately instead of opening a public issue. See [SECURITY.md](SECURITY.md) for the disclosure process and the supported versions. Do not include secret seeds or signed transaction envelopes in public reports.

## Community and support

If you are using this SDK, feedback helps improve it:

- [Report a bug](https://github.com/Soneso/stellar_flutter_sdk/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/Soneso/stellar_flutter_sdk/issues/new?template=feature_request.yml)
- [Ask a question or start a discussion](https://github.com/Soneso/stellar_flutter_sdk/discussions)
- Read [SUPPORT.md](SUPPORT.md) for the available support channels

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Versioning

This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html). See [CHANGELOG.md](CHANGELOG.md) and the [migration guide](v3_migration_guide.md) for released changes.

## Related SDKs

The same capabilities are available for other platforms:

- [Stellar SDK for PHP](https://github.com/Soneso/stellar-php-sdk)
- Other Stellar SDKs are listed in the [Stellar developer documentation](https://developers.stellar.org/docs/tools/sdks)

## License

MIT. See [LICENSE](LICENSE).

## Acknowledgements

This SDK is developed and maintained by [Soneso](https://soneso.com/) together with the Stellar community. It builds on the Stellar protocol and the work of the [Stellar Development Foundation](https://stellar.org/).
