# IBKR Client (`@huskly/ibkr-client`)

A reusable TypeScript client for the **Interactive Brokers Web API**,
authenticating over **OAuth 1.0a** without the Client Portal Gateway. This
package contains no command-line interface; terminal commands and presentation
belong exclusively in [huskly/cli](https://github.com/huskly/cli).

The package performs the OAuth 1.0a live-session-token handshake itself with
`node:crypto` (adapted from [`ibkr-client`](https://github.com/art1c0/ibkr-client),
MIT). It requires Node.js 22 or later. See the
[`ibind` OAuth 1.0a wiki](https://github.com/Voyz/ibind/wiki/OAuth-1.0a) for how
the keys below are generated and registered in the IBKR self-service portal.

## Layout

The repository contains only the reusable client library:

| Path                             | Purpose                                                                     |
| -------------------------------- | --------------------------------------------------------------------------- |
| `src/types.ts`                   | Broker-neutral `BrokerClient` interface and normalized domain types         |
| `src/ibkr/ibkrClient.ts`         | `IbkrClient` — typed IBKR client implementing `BrokerClient`                |
| `src/ibkr/oauthSession.ts`       | OAuth 1.0a live-session-token handshake and signed HTTP requests            |
| `src/ibkr/oauthConfig.ts`        | Builds the OAuth config from `.pem` files + env vars                        |
| `src/ibkr/dhPrime.ts`            | Extracts the DH prime (hex) from `dhparam.pem`                              |
| `src/ibkr/optionContract.ts`     | Canonical OSI parsing and formatting for IBKR option contracts              |
| `src/ibkr/derivativeContract.ts` | Normalizes OPT/FOP identity and market-data availability                    |

The `*.pem` files (`private_signature.pem`, `private_encryption.pem`,
`dhparam.pem`, plus the public keys) are the cryptographic material from the
wiki setup step and are git-ignored.

## Setup

This project uses Yarn 4 through Corepack. Enable Corepack once, then install:

```bash
corepack enable
yarn install --immutable
```

Provide the account-specific secrets, either by copying the template:

```bash
cp .env.example .env
# then edit .env
```

or by exporting them in your shell:

```bash
export IBIND_OAUTH1A_CONSUMER_KEY=...        # 9-char consumer key from IBKR
export IBIND_OAUTH1A_ACCESS_TOKEN=...        # access token from the portal
export IBIND_OAUTH1A_ACCESS_TOKEN_SECRET=... # access token secret from the portal
```

Optional environment variables:

- `IBIND_OAUTH1A_REALM` — OAuth realm (defaults to `limited_poa` for the
  individual self-service flow).
- `IBKR_KEYS_DIR` — directory holding the `.pem` files (defaults to the current
  working directory).
- `IBKR_ACCOUNT_ID` — target a specific account (otherwise the first is used).
- `IBKR_TRANSACTION_CURRENCY` — transaction-query currency (defaults to `USD`).

## Version 2 migration

Version 2.1.1 makes the four top-level `getAccountBalances()` amounts nullable. Missing, invalid, and
non-finite broker values are `null`, not a financial zero. Numeric zero remains `0`.

Version 2.0.0 makes session and write safety evidence explicit:

- Use `initializeBrokerageSession(...)` and the other explicit lifecycle methods instead of `init()`.
- Handle nullable `AuthStatus` and `TradingDiagnostics` fields, including `connected`. A successful
  What-If result still has a non-null environment because its safety gate requires that evidence.
- Pass an exact `accountId` to legacy warning acknowledgements and keep it in contingent warning
  continuations.
- Handle both `requested` and `recovery_required` cancellation results. Only an unambiguous broker
  acknowledgement returns `requested`. A null cancellation `account` is not stated, like an absent
  account key. A null or safe non-positive integer cancellation `conid` is also not stated. Combo
  (BAG) replies can use these placeholders. Other stated conids must be safe integers. Non-null
  malformed or conflicting accounts still require recovery. A stated `order_id` must match the
  requested order. These placeholders do not bypass identity checks, the `Request was submitted`
  acknowledgement, or checks for error and unknown fields.

## Flex statement evidence

`FlexClient` is a separate, read-only client for the
[IBKR Flex Web Service](https://www.interactivebrokers.com/docs/web-api/flex-web-service/introduction).
It does not use OAuth brokerage credentials or create a brokerage session.

```typescript
import { FlexClient } from "@huskly/ibkr-client";

// Obtain these values from private deployment settings, not a tracked file.
const flex = new FlexClient(flexToken);
const referenceCode = await flex.requestReport(
  {
    queryId,
    fromDate: "20260901",
    toDate: "20260902",
  },
  abortSignal
);

// Schedule this call after generation. A report can still be pending.
const result = await flex.readStatement(referenceCode, abortSignal);
if (result.status === "pending") {
  // Schedule another read of this reference code. Do not request a new report.
} else {
  consumeStatementEvidence(result.statements, result.observedAtEpochMillis);
}
```

Create a Flex Web Service token and an Activity Flex Query in Client Portal first.
Select the sections for the evidence that your consumer needs. For cash-flow coverage,
include detailed Cash Transactions and Transfers, all cash-transaction types, account
identity, transaction identity, source amount, currency, date/time, and the statement
date range. For option expiration, assignment, and exercise evidence, include Trades
at the execution level of detail and Option Exercises, Assignments and Expirations.
Retain the query's time-zone and date/time format settings. A section that the saved
query does not include is `null`. The client does not inspect the saved query's
configuration or certify completeness.

Each method makes one GET request to the fixed documented HTTPS host. It ignores
any URL returned by generation, refuses redirects, and uses a 30-second deadline
plus optional caller cancellation. There is no automatic retry or polling loop.
The caller must obey IBKR's generation limits: at most one request per second and
10 per minute. `requestReport()` returns the reference code, not statement data.
`readStatement()` returns `pending` only for error code `1019`. Other service
refusals throw `FlexServiceError` with a validated four-digit code or `null`.
Errors omit private response text and token-bearing URLs, including error causes.
Never log tokens, request URLs, reference codes, or raw statement evidence.

`parseFlexStatement(xml)` is also exported for an already retrieved XML report.
Each result preserves statement attributes and CashTransaction, Transfer, Trade, and
OptionEAE attributes as strings. Missing sections are `null`; explicitly empty
sections are `[]`. The client does not normalize or infer trade or option-event data.
Missing currency or time fields are not inferred. XML entities such as `&amp;`
are decoded, but DTD and entity declarations are refused. Malformed structures,
repeated target sections, unexpected target rows, and inconsistent stated counts
are refused rather than silently discarded. Other statement sections are not
part of this focused result. Input is limited to 8 MiB of UTF-8 data and 32 nested
tags. XML parser diagnostics are not exposed because they can contain private data.

A ready report can lag current balances. Validate report identity, source dates,
query configuration, currencies, event classification, and corrections before
using it for performance. Date-only or ambiguous local times do not establish an
intraday flow time. The returned observation time is when this client parsed the
report, not when its financial data became effective. The existing contract-filtered
`fetchTransactionHistory()` is unchanged and is not an account-wide cash-flow feed.

## Library API

`IbkrClient` owns IBKR authentication, requests, raw response types, and
normalization. Consumers such as huskly-cli provide presentation, command
routing, and caching. Public request types are the caller contract: this package assumes consumers
use TypeScript and pass values accepted by those types. Provider responses remain untrusted and are
validated at runtime. Its broker-neutral account API includes:

- `getAccountBalances()` and `getPositions()` for account state. Each position carries its current
  session's broker contract ID for exact follow-up reads. Account balances include typed
  `margin.total`, `margin.securities`, and `margin.commodities` snapshots with IBKR's available
  funds, buying power, excess liquidity, cushion, SMA, equity-with-loan, Reg-T, initial- and
  maintenance-margin, full, look-ahead, and leverage values. `cushion` is a decimal ratio,
  `leverage` is a ratio, and `lookAheadNextChange` is a Unix time in seconds. IBKR states these
  three values as strings in the summary `value` field, and the client reads them from that
  field. The client removes valid comma
  separators from numeric provider strings, such as day P/L field `78` and account summary amounts.
  The top-level net liquidation, available funds, buying power, and cash balance values and all
  margin values are `null` when IBKR omits or returns an invalid or non-finite value. Numeric zero
  remains `0`. A positions snapshot that repeats a conid within one page or across pages throws
  `IbkrInconsistentPositionsError` with code `DUPLICATE_CONID`. The client refuses the complete
  snapshot before symbol filtering or market-data requests. It never sums or silently removes
  duplicate rows. The caller can retry on a later read; the client does not retry the snapshot.
  This check also applies to the positions read used by `fetchTransactionHistory()`.
- `getCashBalances(): Promise<CashBalance[]>` reads `GET portfolio/{accountId}/ledger`.
  Each row has an uppercase `currency` from the ledger key, `cashBalance` in that currency,
  and `exchangeRate` in base-currency units per unit of that currency. It includes the base
  currency row but not the `BASE` aggregate. Missing, invalid, and non-finite numbers remain
  `null`; zero remains `0`. It does not infer a balance or an exchange rate. An invalid ledger
  response throws. This read does not change positions or place orders.
- `getAccountSettlementEvidence()` for one settled-cash observation of the account. It reads the
  same account summary endpoint as `getAccountBalances()` and returns the account id, one
  client-minted `observedAtEpochMillis`, and the `settledCash`, `availableFunds`, `totalCashValue`,
  `accruedCash`, `excessLiquidity`, `buyingPower`, and `netLiquidation` figures. Each figure is an
  `{ amount, currency }` pair that states the currency IBKR gave for that figure. An amount that is
  absent, null, non-finite, or not convertible is `null`, and a missing currency is `null`. The
  client never infers a currency and never defaults one to `"USD"`, and one missing field never
  makes the read throw. `presentSummaryFieldNames` lists the sorted key NAMES present in the
  summary response, names only and never values, so an operator can confirm the live schema
  without seeing amounts. This method remains a separate read from `getAccountBalances()`.
- `getContractTransactionEvidence({ conids, currency, days, accountId? })` for the transaction
  activity IBKR states about NAMED contracts. This read never consults held positions, so it
  reaches a contract the account no longer holds - the shape an assigned, exercised, or expired
  option leaves behind. `fetchTransactionHistory()` cannot do this: it loops over held conids only,
  so a gone contract is unreachable through it. The caller states the currency and this read never
  supplies a default, because IBKR converts every figure into the requested currency and a wrong
  currency returns a converted number that looks exactly like a real one. It returns the account
  id, one client-minted `observedAtEpochMillis`, the requested conids, currency, and window, and
  one record for each row IBKR returned. Each record echoes `conid`, `accountId`, `date`,
  `rawDate`, `type`, `description`, `currency`, `amount`, `quantity`, `price`, and `fxRate` exactly
  as the broker stated them. Provider text is verbatim: `type` and `description` keep their own
  case AND their own padding, because they are the only place IBKR names an assignment, and
  trimming them would change what a consumer classifies. A field the broker did not state is
  `null`, a stated zero remains `0`, and a stated whitespace-only string stays that string; a value
  that is not a string reads `null`. `presentFieldNames` lists the sorted key NAMES the row
  carried, names only and never values. The read refuses an empty conid list, a conid that is not a
  positive safe integer, a blank currency, and a window outside 1 through 90 days; it also refuses
  a response that states no transaction ARRAY, because an error envelope, an empty object, or an
  explicit `null` is an unknown broker state and must never reach a consumer looking exactly like a
  completed read that found nothing. A stated empty array is a real answer and is reported as one.
  IBKR also states a window with no rows as a response with no `transactions` key and the warning
  `"No matches found"`. The read reports that response as an empty list. Any other warning still
  makes the read refuse the response.
  A missing field inside a row never makes it throw. It proves no event and infers nothing: an empty list
  is not proof that nothing happened, and the CONSUMER decides whether a row states an assignment,
  an exercise, or an expiration.
- `getOptionSeriesReference(conid)` for one reference read of ONE exact option contract, and
  `getUnderlyingInstrumentReference(conid)` for the same read of an underlying contract. Both read
  `iserver/contract/{conid}/info`. Use this endpoint, not the conid-only `iserver/secdef/info`
  re-read: that re-read drops `multiplier` and `tradingClass`, so it cannot state the contract size
  or the listing class. The option read reports `con_id`, `symbol`, `local_symbol` (the OSI symbol),
  `instrument_type`, `right`, `strike`, `maturity_date`, `expiry_full`, `contract_month`,
  `multiplier`, `trading_class`, `underlying_con_id`, `company_name`, `currency`, `exchange`,
  `listing_exchange`, `valid_exchanges`, `cfi_code`, `contract_clarification_type`, `classifier`,
  `underlying_issuer`, and `text`. The underlying read reports the same facts minus the option
  terms, so a consumer can resolve `underlying_con_id` to `instrument_type` (`STK` for an equity or
  an ETF, `IND` for an index) and to the venue (`exchange` and `valid_exchanges` read `BASKET` for
  the pseudo-underlying of an adjusted class). Both reads state raw evidence and one client-minted
  `observedAtEpochMillis`. A field the broker did not state reads `null`, no field is inferred, no
  currency is defaulted, and one missing field never makes the read throw. A stated
  `underlying_con_id` of `0` stays `0`, because a stated zero and an unstated field are different
  facts. An explicit broker error still throws `IbkrBrokerResponseError`, because a refusal is not a
  missing field. `presentFieldNames` lists the sorted key NAMES present in the response, names only
  and never values, so an operator can confirm the live schema without seeing the contract terms.
  These reads prove no deliverable: IBKR states no deliverable list, no adjusted flag, and no
  settlement style on this endpoint, and a known adjusted class (`TLRY1`) reports the same
  `multiplier` `"100"` and the same `cfi_code` `"OPXXXS"` as a standard class (`SPY`). The CONSUMER
  decides what the facts qualify.
- `resolveEquityContract(symbol)` returns one exact SMART-routed US `STK` identity. It requires
  one IBKR `isUS` listing and verifies the conid, symbol, security type, USD currency, and SMART
  routing against `iserver/contract/{conid}/info`. Empty, ambiguous, incomplete, or conflicting
  evidence fails closed.
- `resolveForexContract(pair)` returns one exact IDEALPRO spot FX (`CASH`) identity for a
  `BASE.QUOTE` pair, for example `USD.JPY`. It takes the conid from `iserver/currency/pairs` and
  verifies the conid, base currency, quote currency, pair name, security type, and IDEALPRO routing
  against `iserver/contract/{conid}/info`. Empty, ambiguous, incomplete, or conflicting evidence
  fails closed. `parseForexPair(...)` and `normalizeForexContract(...)` apply the same rules.
- `getQuotes()` and `searchInstruments()` for equity/ETF discovery and quotes. Quote requests accept
  a symbol and an optional broker ID. A broker ID reads that exact contract without symbol
  discovery. A request without one can also resolve a complete OSI option symbol without loading
  its option chain. By default, `getQuotes()` adds five days of price history to each snapshot. Pass
  `{ includeHistory: false }` as the second argument to get snapshot data without a request to
  `iserver/marketdata/history`. Snapshot warm-up, market-data availability, and timestamps do not
  change. Without history, `reference.description`, `quote.lastPrice`, `quote.highPrice`,
  `quote.lowPrice`, `quote.netChange`, `quote.netPercentChange`, and `quote.totalVolume` are present
  only if contract or snapshot data supplies them. `quote.openPrice` is not present.
  `quote.lastPrice` is a last traded price only. When a contract has not traded in the current
  session, IBKR sends the previous close on snapshot field `31` with a `C` prefix. The client then
  leaves `quote.lastPrice` absent, so a caller cannot read a close as a trade. The client requests
  snapshot field `7741` (Prior Close) and uses a finite, non-negative value for `quote.closePrice`.
  If that field is unavailable, it uses the `C`-prefixed field `31`. For a real last trade, it can
  instead calculate prior close as field `31` minus field `82` (Change). Both numbers and the result
  must be finite, and the result must be non-negative. A zero close is valid. Missing close data
  does not delay or remove a quote. Price history keeps priority: `quote.closePrice` is the close
  of the previous daily bar when that bar is present. A symbol request resolves the contract from
  `iserver/secdef/search`, and it selects the one contract of that exact symbol which lists options on SMART. This is the same rule the
  price-history path uses, so an index root such as `SPX` reads the CBOE index. `trsrv/stocks` is
  equity-only and answers index roots with unrelated foreign stocks that share the ticker, so stock
  search serves only symbols with no SMART options, and only if it names exactly one contract.
  Non-stock roots without SMART options, such as futures roots, use the same
  `iserver/secdef/search` result. A symbol that stays ambiguous gets no contract, and `getQuotes()`
  omits it instead of reporting a wrong price under the requested symbol.
  That search validates the HTTP payload at one shared boundary. A success array continues. An IBKR
  error object throws `IbkrBrokerResponseError` and keeps the broker detail. Any other shape fails
  closed as a malformed response. An error object is never an empty successful search.
- `fetchTransactionHistory()` for normalized portfolio transactions.
- `fetchOrders()` for normalized live orders, including aggregate `WORKING`
  matching across IBKR's active order states. Each leg keeps its broker contract ID,
  signed ratio, and broker-stated asset class when available. A combo leg has no
  asset class until the caller resolves its exact contract ID.
- `getOrderContractQuotes(brokerIds)` reads bounded market snapshots by exact
  contract ID. It returns nullable bid, ask, and mark prices with market-data
  availability and last-change time. A missing snapshot has an unavailable result.
  Do not treat a quote for an underlying symbol as a quote for an option contract.

### Brokerage session lifecycle

Use the explicit session lifecycle API for gateways and long-running processes:

```ts
await client.initializeBrokerageSession({ compete: false, publish: true });
const evidence = await client.getSessionEvidence();
const tickleEvidence = await client.tickle();
await client.renewBrokerageSession({ compete: false, publish: true });
await client.logout();
await client.close();
```

Initialization and renewal pass both flags to IBKR once. Both flags must be exact booleans, and
renewal only accepts `compete: false`. Invalid or missing flags fail before raw client access.
`tickle()` is a safe read and can use the read scheduler retry policy. It returns the authentication,
connection, and competition evidence from the tickle response. Missing or malformed evidence stays
`null`. `logout()` makes at most one broker request for each client, including when that request
fails. `close()` only closes local
admission. It does not invent a transport close operation and does not log out implicitly. After
`close()`, the client rejects new lifecycle operations and broker requests.

`getSessionEvidence()` returns authentication, connection, competition, account, selected-account,
and paper-account evidence. `getAuthStatus()` returns the authentication, connection, and
competition subset. Missing or malformed evidence stays `null`. An explicit empty account list stays
an empty list. `getTradingDiagnostics()` also returns `null` for an unknown environment,
authentication state, connection state, or competition state. Mutation gates require
`authenticated === true`,
`connected === true`, `competingSession === false`, and a known environment.

The deprecated `init()` method remains for compatibility. It uses `compete: true` and
`publish: true`, and it stays idempotent. New code must use `initializeBrokerageSession()` with
explicit flags.

### Strategy market data

The reusable `IbkrClient` also exposes typed, read-only strategy data:

- `getPriceHistory(...)` returns normalized OHLCV bars and the validated IBKR contract context.
  A symbol-only request selects the only exact `STK` or `IND` contract that also has `SMART` option
  routing. It rejects the result when this rule does not identify one contract. Use `contract.conid`
  for an exceptional explicit selection.
  You can also set `contract.assetClass` and `contract.exchange` as validation constraints. The
  history request includes the validated exchange. IBKR uses the primary exchange when the exchange
  parameter is absent.

```ts
const history = await client.getPriceHistory({
  symbol: "SPX",
  days: 220,
});
console.log(history.contract, history.request, history.bars);
```

Set `onPriceHistoryTelemetry` in `IbkrClient` options to receive safe request metadata. The event
contains the requested symbol, resolved conid, security type, exchange, period, and bar size. The
client does not put account data, credentials, or URLs in this event.

Give a positive `days` value, or give `startDate` and `endDate` as epoch milliseconds. The client
uses inclusive UTC calendar dates for daily-bar filtering. The shared request scheduler makes the
only transport retries: it retries a price-history 5xx response with bounded backoff. The client
does not add a second retry loop. If the structured HTTP 500 `Chart data unavailable` error stays
after those retries, the client requests one covering `1y` period or at most 12 overlapping 90-day
windows. Each window must have data in the seven calendar days at both edges. Adjacent windows must
have overlapping data ranges. This rule does not assume a Monday-to-Friday trading week or require
data on an exchange holiday. Bars are in time order and duplicate timestamps are removed.
Conflicting duplicates fail closed.

The client throws `IbkrInsufficientHistoryError` if the response does not cover the interval. The
error contains the requested interval and all available boundaries from completed windows.
`onRequestTelemetry` reports the `SERVER_RETRY`, `HISTORY_PERIOD_FALLBACK`, and
`HISTORY_WINDOW_FALLBACK` event, attempt, and delay. These events do not contain the contract or
interval. Authentication, entitlement, invalid contract, and ambiguous contract errors do not start
recovery.

- `getOptionExpiries(...)` discovers weekly and monthly maturities across month buckets. It requests
  only the months that the `secdef/search` option section lists. A month that IBKR does not list
  gives no expiries. Many series list only the near months and a quarterly cycle.
- `getOptionChain(symbol, expiry, right?)` is the strict strategy-ready path. It returns only
  exact-expiry contracts that have bid, ask, and delta values. It fails if no contract has all three
  values. Set `right` to `C` or `P` to skip definition and quote requests for the unused side.
- `getOptionChainSnapshot(symbol, expiry, right)` returns every qualified contract for one exact
  expiry and option side. It preserves canonical OSI symbols and conids. Missing bid, ask, mid,
  delta, volume, open interest, availability, and timestamp values are `null`. The result includes
  qualified, returned, malformed-definition, and missing-field counts. These diagnostics contain no
  account IDs or credentials. If a warmed snapshot stays sparse, the method returns the fields that
  IBKR supplied and keeps the other fields as `null`.
- `getOptionQuote(...)` resolves and prices one exact contract with the strict market-data shape.
  It serializes the session search with one exact security-definition request. It caches an
  identical exact request and does not load the complete option chain. When an exact ticker has listings in more than one market, option
  discovery selects the one listing with `SMART` option routing. It rejects the result if `SMART`
  does not identify one listing.
- `getOptionContract(conid)` maps a broker conid back to durable OSI identity.

The `timestamp` on an option quote is IBKR's `_updated` snapshot field. It is a last-change time,
not an observation time: it moves only when IBKR's record for that contract changes, and a repeated
request does not move it. A quiet contract on a `live` feed can hold one `timestamp` for several
minutes while it reports the same bid and ask. Measure how recently you read the market with your
own receipt time, and use `availability` to find a feed that is `frozen` or delayed. The age of
`timestamp` measures how long the contract did not reprice, and it has no upper bound.

#### Option listing classes

One underlying can list the same expiry, strike, and right in more than one class. SPX quotes
`SPX` (AM-settled) and `SPXW` (PM-settled) on some dates, and they are different products.

`OptionContract.tradingClass` holds that class, and it is the root of the OSI `symbol`, so `SPXW`
contracts never collide with `SPX` contracts. `underlying` stays the index for both.

A definition that states no class reports `tradingClass: null`, and the OSI root then falls back to
the underlying. The absence is reported, never filled in with a guess. Discovery refuses any month
in which two conids reach one symbol, so an unstated class cannot hide a collision behind a
plausible identity.

An OSI symbol carries a root, not an underlying. `parseOsiOptionSymbol` therefore reports `root`.
`getQuotes` passes that root to IBKR as both the search root and the listing class, which resolves
a class-rooted symbol when IBKR lists the class as a searchable root. A caller that holds a
class-rooted symbol IBKR does not resolve that way should quote by `brokerId` (the conid), which
skips symbol resolution.

`getOptionQuote` accepts an optional `tradingClass` to name the listing it wants:

```ts
const weekly = await client.getOptionQuote({
  symbol: "SPX",
  expiry: "2026-09-17",
  strike: 7000,
  right: "P",
  tradingClass: "SPXW",
});
```

Without it, a request that matches more than one class is refused and the message names the classes
that answered. Two contracts inside one class stay a refusal as well: that is a collision the client
cannot resolve, and it never guesses.

The option discovery methods submit at most eight `secdef/info` definitions at one time. The next
chunk starts only after the current chunk succeeds. Multi-month expiry discovery completes one month
before it starts the next month. A terminal failure cancels queued definitions that belong to that
operation. It does not cancel definitions that belong to another operation. HTTP requests that
started before cancellation can settle normally.

Pass an `OptionDiscoveryOptions` value as the last argument to stop one operation with a standard
`AbortSignal`:

```ts
const controller = new AbortController();
const expiries = client.getOptionExpiries("SPX", "C", from, to, {
  signal: controller.signal,
});
controller.abort();
await expiries;
```

`getOptionChain` and `getOptionChainSnapshot` accept the same final options argument. Their signal
applies to definition discovery and market-data snapshots. An aborted operation rejects with the
signal reason when it is an `Error`. A non-error custom reason is retained as the `cause` of an
`Error`. An `AbortController` without a custom reason uses the standard `AbortError`.

#### Bounded strike discovery

One security definition costs one paced `secdef/info` request, so the cost of discovery is
proportional to the number of strikes the month lists. A broad index lists thousands of strikes, and
a caller usually uses only a small band of them. Give `strikeRange` to resolve only that band:

```ts
const chain = await client.getOptionChain("SPX", expiry, "P", {
  strikeRange: { min: 6800, max: 7400 },
});
```

- Both bounds are inclusive, and each bound is optional. An open bound keeps every strike on that
  side. No `strikeRange` keeps every listed strike, which is the behavior of earlier versions.
- A bound that is not a finite number, and a `min` above the `max`, are refused with a `TypeError`
  before any request.
- A band that keeps none of the listed strikes fails with an error. It does not report an empty
  chain, because an empty chain looks like an unlisted expiry.
- Discovery memoizes each band separately, so a narrow result can never answer a request for a
  different band.
- The `STRIKES` and `DEFINITIONS` telemetry phases report `listedStrikeCount` and
  `selectedStrikeCount`, so you can measure what the band removed.

#### Security-definition cache

A security definition is identity: conid, symbol, underlying, expiry, strike, and right. It holds no
price, no greek, and no availability, and it does not change for a listed contract. Give an
`optionDefinitionCache` to keep those definitions between runs and remove their requests:

```ts
const client = new IbkrClient(config, {
  optionDefinitionCache: {
    get: (keys) => store.read(keys), // aligned to `keys` by index; `null` is a miss
    set: (entries) => store.write(entries),
  },
});
```

- The key is the underlying conid, the month token, the right, and the strike.
- An empty array is a hit that records a strike IBKR does not list. `null` is a miss.
- The cache is an accelerator, never an authority. A rejected read, a result of the wrong length, or
  a record that is not a whole contract for its key is treated as a miss, and the broker answers.
- A partial or malformed broker answer is never stored.
- Each batch of definitions is stored when it completes. If discovery stops later, the next run
  requests only the remaining definitions.
- A failed write never fails discovery.
- The `DEFINITIONS` telemetry phase reports `cachedDefinitionCount` beside `definitionRequestCount`.

### Broker-neutral derivative discovery

`IbkrClient` implements the capability-specific `DerivativeDiscoveryClient` without adding
derivative operations to the smaller account-oriented `BrokerClient`:

- `getDerivativeExpiries(...)` lists exact series identity over a calendar range.
- `getDerivativeContracts(...)` discovers all matching contracts for one expiration.
- `resolveDerivativeContract(...)` returns exactly one contract and rejects ambiguous trading
  classes.
- `getDerivativeChain(...)` prices one exact expiration and fails when no usable bid/ask exists.
- `getDerivativeReferenceQuote(...)` follows IBKR's `undConid` to quote the actual linked
  underlying contract, such as the September NQ future behind an August QN3 option.

Derivative quotes and derivative reference quotes carry `last` and `close` as separate values.
`last` holds a traded price of the current session, and it is `null` when the contract has not
traded. `close` uses the same snapshot sources as `quote.closePrice`: field `7741`, then a
`C`-prefixed field `31`, then a finite, non-negative result from last minus field `82`.
It is `null` when none of those sources supplies a usable close.

Both `OPT` and `FOP` use the stateful `secdef/search` -> `secdef/strikes` -> `secdef/info`
sequence. Derivative discovery selects the underlying listing the same way option discovery and
quote resolution do: it keeps each distinct listing of the exact symbol that has a section of the
requested asset class, then narrows to the listing which routes options on `SMART`. This is
necessary because IBKR answers a plain ticker with every listing that carries it, and a ticker
such as `UNH` or `NFLX` also names a Canadian Depositary Receipt on Toronto whose options trade on
`CDE`. A symbol that keeps more than one listing after this rule fails closed, and the error names
each competing listing with its conid, description, and exchanges, so a caller can supply an
explicit `tradingClass`. Series that never advertise `SMART`, such as futures options, keep every
listing and stay unaffected. FOP discovery derives a unique exchange such as CME from the search
result when the caller does not provide one. Index-option callers can select a venue explicitly, such as SMART.
Every `secdef/search` consumer shares the same response validation: success arrays, typed broker
errors for documented error objects, and fail-closed malformed-response errors.

```ts
const nq = await client.resolveDerivativeContract({
  assetClass: "FOP",
  underlying: "NQ",
  expiration: "2026-08-21",
  strike: 26600,
  right: "P",
  tradingClass: "QN3",
});
// nq.multiplier === 20; nq.exchange === "CME"

const ndxp = await client.resolveDerivativeContract({
  assetClass: "OPT",
  underlying: "NDX",
  expiration: "2026-08-20",
  strike: 26600,
  right: "P",
  tradingClass: "NDXP",
  exchange: "SMART",
});
```

Semantic identity consists of asset class, underlying, expiration, strike, right, trading class,
exchange, and multiplier. `conid` is returned only because this package is the IBKR boundary; it
is broker-local, can change, and must not be persisted as durable strategy identity. Optional
settlement and exercise-style fields are preserved when IBKR supplies them.

Derivative quotes use nullable values for missing prices and Greeks and normalize field `6509`
to `live`, `delayed`, `frozen`, `frozen-delayed`, or `unavailable`. A missing subscription is
never reported as live data. All discovery APIs are read-only and do not call preview, order,
warning-reply, or cancellation endpoints.

Full-chain contract discovery always calls `secdef/search` before `secdef/strikes`, because IBKR
keeps that priming state in the authenticated session. The client serializes the complete priming
transaction with all other security-definition searches. An exact OSI lookup runs its search and
one `secdef/info` request in the same serialized transaction. The client caches an identical exact
lookup, but a different lookup primes the session again. A month that the search lists but that has
empty post-prime strikes throws. Empty post-prime strikes and incomplete
bid/ask/delta snapshots throw instead of looking like a valid chain with no candidates.
Request shaping is resilient by design: option discovery normalizes the requested symbol,
applies bounded batching for secondary-definition and market-data calls, and retries read-only
requests on transient `429` responses with capped exponential backoff (including `Retry-After`
headers when available). If every returned contract is unusable (missing bid/ask/delta), the
client now fails noisily so callers can handle that condition explicitly.
Option volume and open interest are required nullable fields: numeric zero remains zero, while
missing, unsupported, or non-finite provider values are returned as `null`.
Conids are broker-boundary identifiers; consumers should persist the returned OSI `symbol`.

### Explicit derivative What-If previews

`IbkrClient` also implements `DerivativePreviewClient`, a deliberately narrow capability with
no placement, reply-confirmation, modification, or cancellation method. Callers must provide an
exact account ID; the client never selects the first account for preview work.

- `getTradingDiagnostics(accountId)` reports authentication, selected account, paper/live state,
  market-data access, and advisory asset permissions. It does not switch accounts or preview an
  order.
- `previewDerivativeCombo(...)` accepts two exact contracts with signed ratios and a positive
  user-facing credit/debit. It requests the required market-data snapshot, constructs one atomic
  `conidex`, and calls only `/orders/whatif`.

For a BUY-oriented combo, IBKR encodes a net credit as a negative limit price. That provider
detail remains inside this package: callers send `{ priceEffect: "CREDIT", limit: 39 }`. The
normalized result includes paper/live environment, commission, initial and maintenance margin,
warnings, rejection reasons, and `submitted: false`. An incomplete nominal success fails closed.
Permission metadata is diagnostic only; the What-If response remains authoritative.

### Guarded US equity order execution

`resolveEquityContract(symbol)` must produce the exact contract before an order can be previewed.
`previewEquityOrder(...)` sends one What-If request and always returns `submitted: false`.
`submitEquityOrder(...)` accepts only BUY or SELL LIMIT or STOP orders for positive whole-share
quantities and requires a stable client order ID. `modifyEquityOrder(...)` takes an existing IBKR
order ID and the full equity ticket. It does not send a client order ID or run a What-If preview.
`cancelEquityOrder(...)` sends one cancellation request. These broker writes never retry
automatically. Warning, lifecycle, and recovery evidence use the same strict normalization as
single derivative orders. Use `listActiveDerivativeOrders(accountId)` to read the broker-stated
asset class, ticker, conid, side, quantities, prices, TIF, session, and graph links. Missing terms
stay null. Verify the ticker with `resolveEquityContract` and check the conid before a modification.

LIMIT and STOP requests are discriminated by `orderType`. A `LMT` request requires only a positive
`limit`. A `STP` request requires only a positive `stopPrice`, and IBKR places it as a native
stop-market order. A request that carries the other price field, a zero, negative, or non-finite
price, or an unknown order type is rejected before any broker request.

```ts
const contract = await client.resolveEquityContract("AAPL");
const preview = await client.previewEquityOrder({
  accountId: "U123",
  contract,
  side: "SELL",
  quantity: 10,
  orderType: "STP",
  stopPrice: 240,
  tif: "GTC",
  session: "REGULAR",
});
```

### Guarded spot FX order execution

`resolveForexContract(pair)` must produce the exact contract before an FX order can be previewed.
`previewForexOrder(...)` sends one What-If request and always returns `submitted: false`.
`submitForexOrder(...)` accepts only BUY or SELL LIMIT orders. The quantity is a positive whole
number of base-currency units, and the limit is the quote-currency price of one base unit. The
request has no `session` field, because FX trades 24/5. `cancelForexOrder(...)` sends one
cancellation request. These broker writes never retry automatically. Warning, lifecycle, and
recovery evidence use the same strict normalization as equity orders.

The ticket goes to IDEALPRO as a normal FX trade (`isCcyConv: false`), not as a currency
conversion. IBKR checks the price increment and the minimum size. The preview keeps IBKR warnings
verbatim, for example an odd-lot route for a small order. The preview result also states
`commissionCurrency` and `marginCurrency`. `marginCurrency` is the account base currency that IBKR
states for the account margin figures. If IBKR does not state one of the two currencies, the
preview is not accepted.

```ts
const contract = await client.resolveForexContract("USD.JPY");
const preview = await client.previewForexOrder({
  accountId: "U123",
  contract,
  side: "BUY",
  quantity: 25000,
  orderType: "LMT",
  limit: 147.25,
  tif: "DAY",
});
```

### Guarded derivative order execution

`IbkrClient` implements a separate `DerivativeExecutionClient` capability for callers that have
already enforced their own reviewed-preview workflow. It does not persist previews or decide
whether live execution is allowed.

Submission rejection is authoritative only when IBKR returns its documented top-level error object
with a meaningful message, code, or failure status. Array-contained or non-diagnostic error fields
return `recovery_required`, because they do not prove that every submitted ticket failed.

- `submitDerivativeSingleOrder(...)` places one single-leg LIMIT or STOP option order with exact
  contract, side, quantity, TIF, and session. Standalone orders require a unique client order ID;
  sequentially attached child orders instead require the parent's exact ID and omit their own
  `cOID`, as required by IBKR. LIMIT and STOP requests are discriminated: LIMIT orders require only
  a positive `limit`, while STOP orders require only a positive `stopPrice`. Equity-option (`OPT`)
  orders omit CME-only fields; futures-option (`FOP`) orders require the caller's exact `extOperator`
  and `manualIndicator`. Mixed, multiple, unknown, or malformed response evidence returns
  `recovery_required`; pending-cancel acknowledgements also require recovery. Callers must reconcile
  the retained broker order IDs before another write.
- `submitDerivativeCombo(...)` places one atomic combo with the exact legs, signed ratios,
  quantity, price effect, limit, TIF, and session supplied by the caller. The request requires a
  unique client order ID. Futures-option (`FOP`) writes also require the caller's exact CME
  `extOperator` and manual/automated-origin `manualIndicator`; equity-option (`OPT`) writes omit
  both CME-only fields. As with single orders, ambiguous response evidence returns
  `recovery_required` and must block blind resubmission.
- `submitDerivativeContingentOrders(...)` places a general parent/child LIMIT-or-STOP pair in one
  bracket request. The parent carries the caller's unique client order ID; the client derives the
  child's `parentId` from it and deliberately omits a child `cOID`. Parent and child must target the
  same account, but may reference the same or different contracts. IBKR does not promise an
  all-or-none response: `accepted` therefore requires exactly two non-failure acknowledgements,
  while mixed, incomplete, pending-cancel, canceled, rejected, unknown, or malformed evidence is
  returned as `recovery_required` with every observed broker order ID retained.
- `acknowledgeOrderWarning(...)` requires an exact account ID and replies once to an exact broker
  warning ID. Warnings with a non-empty array of string message IDs are marked `known`; callers must
  still approve exact IDs, and malformed or missing IDs remain unknown.
- A warning from `submitDerivativeContingentOrders(...)` includes a typed `continuation` containing
  the exact account ID, reply ID, and parent client ID. Pass that object unchanged to
  `acknowledgeContingentOrderWarning(...)`; its result retains both broker acknowledgements or
  returns all partial evidence as `recovery_required`. Do not route contingent warnings through the
  single-order acknowledgement method.
- `getDerivativeOrderStatus(...)` uses IBKR's exact order-ID status endpoint so fast terminal
  orders remain visible after live-list eviction. It normalizes pending, working, partial-fill,
  fill, canceled, and rejected lifecycle states with leg ratios and order economics, and fails
  closed on identity mismatch or unknown status. Each unavailable or invalid aggregate quantity
  is `null`, not a guessed zero. A zero total size on a cancelled order does not state its original
  quantity, so `quantity` stays `null`. A valid zero fill stays `0`. A missing remainder is derived
  only when the total and filled quantities are known. Callers must treat any null quantity as
  incomplete evidence. This nullable contract also applies to equity order-status reads. Combo legs come
  from `conidex`; a single leg comes from the broker-stated scalar `conid` and `side`. Invalid or
  missing identity remains an empty leg list. The result also carries `orderType` and `stopPrice`,
  normalized from the same broker fields as the active-order
  snapshot, so an exact read describes a resting stop by its trigger. Both stay `null` when IBKR
  sends no value.
- `findDerivativeOrder(...)` accepts exactly one broker order ID or caller-supplied customer order
  ID (`cOID`/`order_ref`). Broker IDs go directly to the exact endpoint; a customer ID is resolved
  through the live list and then read by exact broker ID.
- `listActiveDerivativeOrders(accountId)` is the pre-placement risk view for one exact account. It
  reads the normal IBKR order snapshot endpoint without the unreliable cache-clearing flag. It
  preserves every signed USD `conidex` member, including exchange-qualified spreads, and applies
  the outer order side to each ratio (or preserves a single conid/side). Caller and broker IDs,
  including echoed client `parentId` ownership, remain distinct alongside graph role, quantities,
  lifecycle, pricing, TIF, session, timestamps, and unambiguous single-leg OSI option identity.
  Combo identities are not inferred from description order without a conid correlation. Malformed legs,
  aggregate-only rows, unknown statuses or directions, missing or
  ambiguous parents, and duplicate graph members are returned with explicit `uncertainty` rather
  than silently discarded. An account mismatch or an incomplete IBKR snapshot rejects the entire
  read, preventing a partial collection from being used as the pre-placement risk view. This active
  collection is not terminal history: after an order leaves it, use
  `getDerivativeOrderStatus(...)` with its broker ID as the authoritative exact lookup.
- `getDerivativeExecutions(...)` reads up to seven calendar days from IBKR's trade history and
  returns individual leg fills with execution ID, conid, side, quantity, price, commission,
  commission currency, net amount, venue, and execution time. Customer order IDs allow fills to be
  reconciled back to the atomic combo. Missing provider values remain `null` rather than estimated.
- `reconcileDerivativeComboExecution(...)` polls delayed trade publication to a bounded deadline,
  correlates by the unique client order reference, rejects duplicate or mismatched evidence, and
  validates each expected leg's side and ratio-derived quantity. Its sanitized result separates
  gross option points, multiplier-adjusted gross dollars, commission, and net dollars without
  exposing account or execution IDs. Incomplete aggregate quantities return `RECOVERY_REQUIRED`
  with null economics. Its filled and remaining quantities can be null and are never defaulted to zero.
- `cancelDerivativeOrder(...)` uses its exact account ID and sends one exact cancellation request.
  It returns `requested` only for the exact documented success shape with no conflicting identity
  or error evidence. Other 2xx payloads return `recovery_required` with bounded, sanitized complete
  JSON evidence and a reason. Its required `assetClass` lets the client apply the same product-aware
  CME metadata rule without guessing from an order ID. Callers remain responsible for reading until
  a terminal state and verifying that cancellation reached `CANCELED`.

Placement, warning replies, and cancellation use one common fail-closed session and exact-account
check. One FIFO gate keeps account preparation and the related outbound request in one critical
section. They deliberately use single-attempt HTTP writes so a transport retry cannot duplicate a
broker action. A BUY-oriented net credit remains negative at
the IBKR boundary, matching the What-If ticket exactly. Every write requires the exact account ID;
the library never falls back to the first account. Broker-declared order rejections retain their
structured response in `BrokerErrorDetail.details`; transport exceptions are rethrown intact.

### Selected-account safety and concurrent reads

One `IbkrClient` must own selected-account changes for its brokerage session. Do not share the
same session with another client that can switch accounts. The broker has one selected account,
not one selected account per request.

The first account-scoped operation verifies the account with IBKR. Later operations reuse only
an exact confirmed account. Account switches, session initialization, renewal, logout, close,
unsafe or unknown session evidence, and ambiguous account-scoped failures clear that confirmation.
A 429 alone does not clear it. A not-found result or parse failure after a successful request
does not clear it. Definite object-level HTTP 400/404 responses do not clear it unless their
body reports an account or session problem. Account-identity failures, transport failures,
401/403, 5xx, temporary blocks, and other unknown HTTP failures clear it.
Missing account or switch evidence fails closed. If an account
request fails ambiguously, follow-up requests in that operation stop. Graph recovery retains
its observed evidence and can return `recovery_required` instead of treating earlier identity
evidence as permission to continue under an unknown account selection.

Reads for the same selected account can run together. A switch or trading operation waits for
all prior reads and excludes later reads. Trading operations keep their arrival order and their
single-attempt write policy. A request for another account uses the same exclusive boundary.
Paced reads hold account access until they finish, including retries. Thus a trading operation
can wait behind a read for up to one short pacing interval (5 s), plus request and retry time.
The client does not switch accounts under a queued or active read.

### Request pacing and temporary blocks

Client-managed requests use one priority scheduler per `IbkrClient`. Requests start at least
100 ms apart, with at most ten requests in flight by default. The vendor `raw.init` handshake
is outside this scheduler. With OAuth, it sends one live-session-token POST and then one
brokerage-initialization POST. The client does not retry or wrap those calls.

The scheduler also enforces these intervals between request starts:

| Endpoint | Minimum interval |
| --- | --- |
| GET orders, GET trades, GET portfolio accounts | 5 s each |
| GET secdef/strikes | 1 s (client policy) |
| GET market-data snapshot | 100 ms |
| GET market-data history | 1.2 s (at most 50 starts per minute) |
| POST tickle | 1 s (conservative use of the documented GET limit) |
| POST portfolio-analysis transactions | 15 minutes |

After a 429 on `secdef/strikes`, all strike requests on this client wait at least 5 s or the
retry delay, whichever is longer. This applies even with retries disabled. Other endpoints
can continue unless IBKR blocks the client.

Short intervals wait in the scheduler. A request that is too early for the 15-minute interval
fails immediately with `IbkrRequestSchedulerError`, code `IBKR_THROTTLED`, and the remaining
`retryAfterMs`. The caller decides when to try again. A request is eligible at the exact interval
boundary. Endpoint limits apply across accounts and to retries. The order-read limit does not
apply to order writes. See the [IBKR pacing limits](https://www.interactivebrokers.com/docs/web-api/trading/usage-and-availability/pacing-limitations).

Stateful security-definition discovery stays at one
request at a time. Read-only `iserver/secdef/info` expansion defaults to one concurrent request and
at least 250 ms between request starts. Configure these limits with `maxSecdefInfoConcurrent` and
`secdefInfoMinStartIntervalMs`; concurrency cannot exceed the global limit. Order preview, status,
warning, cancellation, and immediate-trade requests take priority over queued discovery, including
while definition work waits for its next allowed start. Multi-month derivative discovery also primes
each month serially. A session-level
transaction guard keeps each stateful security-definition search with its dependent strike request.
For option-chain discovery, independent definition reads run outside this guard after search and
strikes finish. An exact expiry/strike/right request expands only the requested contracts.

A `secdef/info` 429 extends one endpoint-wide wait and raises the effective minimum start interval.
It honors `Retry-After` and does not block execution requests. A 429 from another endpoint pauses the
shared queue behind one `Retry-After`-aware exponential backoff with jitter. Individual queued reads
do not start independent retry loops, and the retry count does not increase. Exhausted throttling
throws `IbkrRequestSchedulerError` with code `IBKR_THROTTLED`. A broker temporary-block response
opens a bounded circuit, rejects queued work, and throws code `IBKR_TEMPORARILY_BLOCKED` without a
retry.

A price-history read retries a 5xx response with bounded exponential backoff and jitter. No other
request retries a 5xx response. An explicit `Retry-After` value replaces the local backoff delay
and is not reduced to the local exponential-backoff limit. Safe reads can retry a 429 even when the
IBKR endpoint uses POST. Order placement, warning replies, cancellation, account selection, and
all other writes have one HTTP attempt, including for 429 and 5xx responses.

Public HTTP failures, including initialization failures, use `IbkrHttpError`. Its `status`,
`statusCode`, and `response` fields keep the final numeric status, a bounded response body, and the
safe `Retry-After` value when it is available. Callers do not have to parse the error message.

`IbkrClient` accepts optional scheduler limits and an `onRequestTelemetry` callback. Scheduler
options also accept `now`, `sleep`, and `random` functions for controlled runtimes and tests.
Request telemetry contains only a sanitized endpoint category, event, attempt, applied delay, and
the effective `secdef/info` minimum start interval when it applies. It contains no parameters,
payloads, or account data. `onOptionDiscoveryTelemetry` reports search, strikes, definitions, and
snapshot phases. It includes the symbol, month, optional right, duration, definition request count,
and snapshot batch count. It
does not contain account IDs, order IDs, credentials, request payloads, or full URLs. A telemetry
observer failure does not change request scheduling or request settlement.

### Authorized read-only smoke test

Run this only after the account owner authorizes a read-only brokerage request and the OAuth
environment from Setup is present. Supply an explicit calendar window; the client does not
source strategy time from IBKR. This calls account, security-definition, history, and
market-data endpoints only—never preview, placement, reply-confirmation, or cancellation.

```bash
IBKR_SMOKE_SYMBOL=MSTR \
IBKR_SMOKE_FROM=2026-08-01 \
IBKR_SMOKE_TO=2026-08-31 \
node --input-type=module <<'NODE'
import { IbkrClient, buildOauthConfig } from "./dist/index.js";

const client = new IbkrClient(buildOauthConfig());
await client.initializeBrokerageSession({ compete: false, publish: true });
const symbol = process.env.IBKR_SMOKE_SYMBOL;
const from = process.env.IBKR_SMOKE_FROM;
const to = process.env.IBKR_SMOKE_TO;
if (!symbol || !from || !to) throw new Error("Smoke symbol/from/to are required");

const [balances, history, expiries] = await Promise.all([
  client.getAccountBalances(),
  client.getPriceHistory({ symbol, days: 5 }),
  client.getOptionExpiries(symbol, "C", from, to),
]);
const expiry = expiries[0];
if (!expiry) throw new Error(`No listed expiries for ${symbol} in ${from}..${to}`);
const chain = await client.getOptionChain(symbol, expiry, "C");
console.log({ equityRead: Number.isFinite(balances.netLiquidation), historyBars: history.bars.length,
  expiry, contracts: chain.length, first: chain[0]?.symbol });
NODE
```

### Live SPX history drill

Run this read-only drill in a session that has CBOE index market-data permission. The drill is not
part of the automated test suite.

```bash
node --input-type=module <<'NODE'
import { IbkrClient, buildOauthConfig } from "./dist/index.js";

const client = new IbkrClient(buildOauthConfig(), {
  onPriceHistoryTelemetry: (event) => console.log(event),
});
await client.initializeBrokerageSession({ compete: false, publish: true });
const result = await client.getPriceHistory({
  symbol: "SPX",
  contract: { conid: 416904, assetClass: "IND", exchange: "CBOE" },
  days: 220,
});
if (result.bars.length === 0) throw new Error("IBKR returned no SPX history bars");
console.log({ contract: result.contract, bars: result.bars.length });
NODE
```

## Development

```bash
yarn lint       # eslint
yarn format     # prettier --write
yarn typecheck  # tsc --noEmit
yarn test       # typecheck + native node:test suite
yarn build      # tsc -> dist/
yarn run check  # lint + format:check + typecheck
```

CI (`.github/workflows/ci.yml`) runs lint, format check, typecheck, tests, and build on
every push and pull request, plus [gitleaks](https://github.com/gitleaks/gitleaks)
to guard against committed secrets.

## Security notes

- The private keys and `.env` are git-ignored — do not commit them.
- Credentials are read from the environment, never hardcoded.
- CI scans every change with gitleaks to catch accidentally committed secrets.

#### Resumable derivative order graphs

`submitDerivativeOrderGraph(...)` is the bounded (one through eight member) bracket API for
broker-hosted derivative protection. A graph may combine atomic two-leg LIMIT combos with
single-option LIMIT, STOP, and MARKET members.

Each node has a caller-stable `memberId`. `clientOrderId` is optional on each node. When you set
it, the value is the exact IBKR `cOID`. It must be trimmed, non-empty, and at most 64 characters.
The effective identity must be unique across the graph. The root node's explicit `clientOrderId`
must match `rootClientOrderId`. When you omit `clientOrderId`, the client keeps the fallback:
`rootClientOrderId` for the root, and `rootClientOrderId:memberId` for later nodes.

Explicit values flow unchanged through tickets, warning evidence, and recovery. The client keeps
the exact request and the exact identities it used. Accepted and fail-closed results retain each
node's immutable request evidence, stable depth role, parent member/broker IDs, and every broker
order ID. Conids remain correlation evidence only; callers still own durable semantic option
identity.

Warnings are never acknowledged automatically. A warning result contains a JSON-safe
`continuation` with the exact reply ID, full graph request, and all correlation accumulated so far;
persist it before calling `acknowledgeDerivativeOrderGraphWarning(...)`. Each placement or reply is
attempted once after revalidating the account's authentication and competing-session safety;
chained and unknown warnings remain pending for the caller, and mixed, partial, duplicated,
terminal, malformed, or ambiguous acknowledgements return `recovery_required`. Broker IDs from
ambiguous acknowledgements are retained as uncorrelated responses rather than assigned to nodes by
position. Submission acknowledgements are correlated only by the echoed `local_order_id` or
`cOID`. Nested child acknowledgements under `children` or `childOrders` are flattened before
correlation, so a parent-only top-level array does not hide live child broker IDs.
`accepted` requires one distinct non-null broker order ID for every requested graph member. If any
member still has a null order ID after correlation, the result is `recovery_required` and the reason
names those member IDs. Partial evidence never looks like full acceptance. If IBKR does not echo a
complete and consistent identity for each member, the result is `recovery_required`, and the client
does not assign uncorrelated broker IDs to graph members by position.
A failed synchronous response retains a readable `text` or `warning_message` in
`errors` and recovery reasons when IBKR supplies one.
`recoverDerivativeOrderGraph(...)` reconstructs the exact graph from its root client ID, any
known member broker ID, and terminal evidence keyed by the durable root client ID. It searches
normal active and filtered filled, canceled, and inactive order snapshots before it uses recent
execution evidence. It queries an exact broker ID even if execution history is unavailable. When the
caller supplies a durable broker ID, the exact status read can identify only that member without a
client order ID. The account and broker ID must match, and the complete ticket must match exactly
one requested node. Conflicting identity or listing evidence still fails closed.
It requires complete active and filtered terminal snapshot markers, traverses both nested child
collection aliases, and rejects contradictory aliases within a broker response before correlation.
It correlates the root by the transmitted client ID and its complete ticket. It correlates each
descendant by the deterministic client order ID of its exact parent, plus the contract or complete
combo legs, order type, side, quantity, applicable signed limit or stop price, TIF, and
regular/overnight session. IBKR can report combo legs in a different order on each endpoint, so
recovery compares the complete signed `(conid, ratio)` multiset without using response order.
Recovery accepts terminal members when the evidence is non-ambiguous and complete, preserves broker
terminal states for each member, and fails closed when evidence is partial, duplicated, ambiguous,
unknown, includes an unexpected attached order, or cannot prove required account, broker ID, or
parent identity links.
No recoveries involve writes.
Failed terminal snapshot lookups force `recovery_required`; trade-linked members whose exact status
lookup fails remain preserved as uncorrelated evidence instead of being discarded.
This recovery API is the safety boundary: consumers should not bypass it with the private raw request
client.

When exact graph recovery returns `recovery_required`, `reasons` keeps the existing summary and
adds a stable ID for each failed check. Multiple IDs can occur in one result. Use
`result.reasons.includes(id)` to check an ID; do not parse the summary or use array positions.

| Reason ID | Failed check |
| --- | --- |
| `recovery-member-evidence-incomplete` | Not every requested member has one selected broker row. Evidence can be absent, duplicated, or ambiguous. |
| `recovery-member-order-ids-not-distinct` | The members do not have one distinct broker ID each. Missing IDs also fail this check. |
| `recovery-linked-order-missing-broker-id` | A linked order has no usable broker ID, or its attachment aliases conflict. |
| `recovery-unselected-linked-order` | A linked broker ID is not in the selected graph. |
| `recovery-requested-order-id-missing` | The caller's exact broker ID is not in the selected graph. |
| `recovery-active-snapshot-incomplete` | The active order response is not a complete, valid snapshot. |
| `recovery-active-account-evidence-invalid` | An active row does not prove the exact requested account. |
| `recovery-nested-active-evidence-invalid` | A child nested under a graph order does not have valid graph attachment evidence. |
| `recovery-known-active-order-conflict` | An active row for the caller's exact broker ID conflicts with the graph attachment. |
| `recovery-known-active-ticket-conflict` | Active and terminal tickets for the caller's exact broker ID conflict. |
| `recovery-terminal-attached-evidence-invalid` | Attached terminal evidence is invalid or conflicts with other evidence. |
| `recovery-terminal-snapshot-lookup-failed` | A terminal snapshot read failed or returned an incomplete or invalid snapshot. |
| `recovery-member-status-unresolved` | A member has status `UNKNOWN` or `WARNING_PENDING`. Check `members` for its ID and status. |

These IDs describe the failed checks, not permission to submit an order again. A snapshot failure
does not prove that an order is absent. Keep all member and raw broker evidence. Resolve every failed
check before you treat the graph as accepted. Recovery does not retry broker writes.

Build the request with every identity in place before submission:

```ts
const request = {
  accountId,
  rootClientOrderId: "hg-root",
  nodes: [
    { ...entry, memberId: "entry", clientOrderId: "hg-root" },
    {
      ...profit,
      memberId: "profit",
      parentMemberId: "entry",
      clientOrderId: "hg-profit",
    },
  ],
};
```

## Releasing

Publishing a stable GitHub Release publishes the matching package version to npm through trusted
publishing. See [RELEASING.md](RELEASING.md) for the required tag format and release steps.

### Plain STOP recovery

Graph recovery treats a numeric zero `limitPrice` or `limit_price` on a plain STOP order as an unused limit placeholder. This rule applies to terminal ticket comparison and the sparse status overlay. Nonzero limits, malformed values, conflicting order types, and other price alias conflicts still require recovery. Raw broker responses remain in the recovery evidence.
