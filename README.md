# @fluxpointstudios/aegis-sdk

[![npm](https://img.shields.io/npm/v/@fluxpointstudios/aegis-sdk)](https://www.npmjs.com/package/@fluxpointstudios/aegis-sdk)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![runtime deps: 0](https://img.shields.io/badge/runtime%20deps-0-brightgreen.svg)](./package.json)

Aegis is parametric cover for Cardano DeFi, sold from the **Sovereign Book**.
Underwriters post offers backed by their own capital. A buyer picks a feed, a
strike, a coverage amount and a term, and the Book fills the cover from the
cheapest offers that can carry it. The payout is the coverage amount, fixed and
fully funded at sale, paid in full when the feed reaches the strike within the
term. The premium goes to the underwriters.

This SDK is the Book's TypeScript client. It writes a cover request, asks the
Aegis API for a quote and a sale, and checks the sale against the buyer's own
reads of the chain before the wallet signs anything. It also writes an
underwriter's offers and a buyer's cancel. The main entry has zero runtime
dependencies; the `./node` entry adds a wallet-directory signer and the
`aegis-book` CLI.

Full documentation: [docs.fluxpointstudios.com/aegis](https://docs.fluxpointstudios.com/aegis).

## Status

- The Book client targets **preview**: the ADA instance (`G3_PREVIEW_ADA`) and
  the USDCx instance (`G3_PREVIEW_USDCX`), listed in `G3_INSTANCES`.
- The npm release `1.0.5-v4.0` is the earlier pooled generation and carries none
  of the Book client. Until the next release, build from source:

```bash
git clone https://github.com/Flux-Point-Studios/aegis-sdk.git
cd aegis-sdk && npm ci && npm run build
```

## Buy cover from a CIP-30 wallet

```ts
import {
  G3_PREVIEW_ADA,
  bytesToHex,
  decodeTransaction,
  g3AddressView,
  g3CollateralOf,
  g3CoverRequest,
  g3FundingFor,
  g3PayoutOf,
  g3ReservationPayload,
  koiosProtocolParams,
  outputsNamedBy,
  prepareG3Cover,
  quoteG3Cover,
  readResolvedOutputs,
  readWalletOutputs,
  submitG3Sale,
  verifyG3Sale,
} from '@fluxpointstudios/aegis-sdk';

const inst = G3_PREVIEW_ADA;
const api = { baseUrl: AEGIS_API };
const koios = { network: 'preview' as const };
const params = await koiosProtocolParams(koios);

// The wallet: its bech32 address, its outputs and a collateral UTxO of lovelace alone.
const view = g3AddressView(address);
const { outputs } = await readWalletOutputs(address, koios);
const collateral = g3CollateralOf(outputs);

// 1. The request: a barrier at $0.30 on ADA/USD, 50 ADA of cover for 7 days.
let request = g3CoverRequest(inst,
  { feed: 'ADA/USD', class: 'barrier', strike: 300_000n, coverage: 50n, termDays: 7n, pin: false },
  { insured: (view.payment as { key: string }).key, payout: g3PayoutOf(view), funding: [collateral], collateral },
  params);

// 2. The quote. It reserves nothing and refuses cover the Book cannot sell whole.
const quote = await quoteG3Cover(api, inst, request);

// 3. Fund it, and sign the reservation with CIP-30 signData.
const funding = g3FundingFor(outputs, quote.needs.lovelace + quote.needs.unit, {}, new Set([collateral]));
request = { ...request, premium: quote.premium, funding: Object.keys(funding).sort() };
const payload = bytesToHex(new TextEncoder().encode(g3ReservationPayload(request)));
const signature = await wallet.signData(await wallet.getChangeAddress(), payload);
const prepared = await prepareG3Cover(api, inst, request, { [request.insured]: signature });

// 4. Judge the presented sale on your own chain reads before signing it.
const resolved = await readResolvedOutputs(outputsNamedBy(decodeTransaction(prepared.cbor)), koios);
const problems = verifyG3Sale({ tx: prepared.cbor, request, quote, instance: inst, resolved, params });
if (problems.length) throw new Error(problems.map((p) => `${p.code}: ${p.detail}`).join('; '));

// 5. Sign and submit.
const txId = await submitG3Sale(api, inst, prepared, await wallet.signTx(prepared.cbor, false));
```

Strikes are the feed's integer price as its readings carry it: USD prices are
1e6-scaled (`$0.30` is `300_000n`). Coverage is in whole units of the
instance's unit (ADA or USDCx). For the USDCx instance, fund the unit as a
token: `g3FundingFor(outputs, quote.needs.lovelace, { [inst.unit]: quote.needs.unit }, …)`.

`verifyG3Sale` returns an empty list when every check holds. Each problem names
the check it failed: a sale whose terms differ from the quote, a P-leg away from
the position, another insured, a buyer outflow above the sale, a short protocol
fee, a foreign script purpose or a window off the quote is refused before the
wallet sees it.

## Post an underwriter offer

`g3Offer(instance, ask, owner, nowMs, sheets)` writes an offer from an ask: the
feeds it backs, its size, its depth and term bands, its load over the reference
sheet and its fill limits. It refuses an offer no sale could fill.
`buildG3OfferPost(api, instance, offer, ownerStake, funding)` has the hosted
builder write the posting transaction for the owner to sign. The offer sits at
the Book's script address under the owner's own stake key, so the owner keeps
the staking rewards on capital at risk.

## Cancel a position

`prepareG3BuyerCancel({ instance, position, wallet, koios })` builds the buyer's
cancel of a position inside its cancel window and refunds 90% of the premium to
the buyer.

## The `aegis-book` CLI

The same flows from a wallet directory (`public.json` and `mnemonic.txt`; the key
never leaves the process and no transaction bytes are printed):

```bash
aegis-book whoami --network preview --wallet-dir DIR
aegis-book quote  --network preview --wallet-dir DIR --instance ada --feed ADA/USD \
                  --strike 300000 --coverage 50 --term-days 7 --api URL
aegis-book buy    ...the quote's arguments... [--submit]
aegis-book cancel --network preview --wallet-dir DIR --instance ada --position TX#IX [--submit]
aegis-book post   --network preview --wallet-dir DIR --instance ada --feed ADA/USD \
                  --size 500 --api URL [--submit]
```

Without `--submit` nothing is signed. The Koios token is read from
`AEGIS_KOIOS_API_TOKEN`, never from the command line. `src/node/cli.ts` lists
every flag.

## Borrow and cover in one transaction

`composeFluidBorrowWithCover` puts a FluidTokens V4 borrow and a Book
underwrite on the loan it creates into one transaction: one signature, one fee.
[`examples/fluid-borrow-with-cover.ts`](./examples/fluid-borrow-with-cover.ts)
runs it on preview as a dry run by default.

## Also exported

- `decodeG3PolicyDatum`, `decodeG3LegDatum`, `g3SaleFacts`: read a position and
  its legs back from chain.
- `g3SheetCell`, `g3DepthBps`, `g3LegPremium`, `g3Charges`: the reference-sheet
  lookup and the premium, fee and donation arithmetic the validators enforce.
- `decodeTransaction`, `spliceVkeyWitnesses`, `minFee`, `minUtxo` and the rest
  of `src/tx.ts`: Conway transaction decode, witness and pricing helpers.
- `readFluidSuite`, `readFluidLoans`, `coverFluidLoan`: FluidTokens V4 loan reads
  and the cover a loan asks for.
- `decodeFearDatum`, `classifyFear`: the on-chain AEGIS/FEAR index datum and its
  0-100 bands.

## The pooled generation

Releases up to `1.0.5-v4.0` targeted the earlier pooled generation, where one
shared pool funded every policy. That generation sells no new cover. Its
builders (`quoteForPosition`, `buildUnderwriteParts`, `buildAddLiquidityParts`,
`buildRemoveLiquidityParts`, `buildEventUnderwriteParts`) are still exported
for code written against those releases, and [`PARTNERS.md`](./PARTNERS.md)
describes them. New integrations start from the Book client above.

## Conventions

- Amounts are `bigint`. Lovelace and USDCx are six-decimal units; USD prices
  are 1e6-scaled.
- The premium comes from the Aegis API, which prices it from the reference
  sheets. `verifyG3Sale` checks in integers that the sale charges what the quote
  said.

## License

MIT
