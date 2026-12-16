# Changelog

## 4.6.2

- Start `secdef/strikes` requests at least one second apart per client. After HTTP 429, wait
  at least five seconds or the longer retry delay before the next strike request. This delay
  applies even when retries are off. Other endpoints can continue.

## 4.6.1

- Skip the months that the `secdef/search` option section does not list in option and derivative
  discovery. `getOptionExpiries` and `getDerivativeExpiries` no longer fail with "empty option
  strikes" when a range includes a month that the series does not list. A listed month with empty
  strikes still throws.
- Store each batch of option definitions in `optionDefinitionCache` when it completes. An aborted or
  failed discovery keeps the definitions that it already resolved.

## 4.6.0

- Do the OAuth 1.0a handshake in this package with `node:crypto`. Remove the `ibkr-client`
  dependency and its transitive `node-forge`, `undici`, `ws`, `rxjs`, and `rxwebsocket`
  dependencies. This removes the node-forge advisory GHSA-86w9-cpqp-85rv from the dependency tree.
- Require Node.js 22 or later. RSA PKCS#1 v1.5 decryption of the access token secret needs
  OpenSSL implicit rejection, which Node.js 20 does not have.

## 4.5.1

- Read account summary `cushion`, `lookaheadnextchange`, and `leverage` from the IBKR `value`
  field. These values were `0` before because IBKR states them as strings with a placeholder
  `amount: 0`.

## 4.5.0

- Add `getCashBalances()` and the exported `CashBalance` type for cash by ledger currency.
- Exclude the `BASE` aggregate and keep missing or invalid amounts as `null`.

## 4.1.6

- Request IBKR field `7741` (Prior Close) for quotes and derivative chain and reference snapshots.
- Use a finite, non-negative prior close when IBKR supplies it. Otherwise, keep a `C`-prefixed
  close or calculate close from a real last trade minus field `82` (Change). The calculation
  requires finite values and a finite, non-negative result. Zero remains valid.
- Keep the previous history bar as the first source for `quote.closePrice`. Missing optional
  snapshot fields do not add warm-up reads or remove quotes.
