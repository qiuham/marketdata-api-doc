---
api_type: reference
source_type: llms_txt
version: ''
scope: crypto
asset_class: prediction_market
domain: exchanges
provider: polymarket
provider_name: Polymarket
product: api
product_id: polymarket
source_url: 'https://docs.polymarket.com/nex/market-feed-sequencing'
updated_at: 2026-12-09
---

# Market Feed Sequencing

> Detect missed order-book updates on the market channel with epoch and seq, which replace the deprecated book hash.

From the NEX cutover on December 14, 2026, the market channel (`/ws/market`)
adds two keys to its order-book messages: `epoch` and `seq`. The current CLOB
feed doesn't change before then. The keys tell your client when it has missed an update,
so it knows when its local book is stale and when to fetch a fresh one. They
replace the book `hash`, which is deprecated. NEX keeps sending `hash`, computed
as today, until the **December 29, 2026 maintenance window, 10:00–11:00 am ET
(15:00–16:00 UTC)**. During that window, `hash` becomes an empty string; the
key stays so existing parsers keep working.

If you keep a local order book from `book` and `price_change` messages, read
this page before the NEX cutover. If you only read `best_bid_ask`,
`last_trade_price` or `tick_size_change`, nothing changes for you.

## What's Changing and When

| Phase | Starts | `epoch` | `seq` | `hash` | What to do |
| - | - | - | - | - | - |
| Now | — | Absent | Absent | As today | Accept the new keys and add the sequencing rule |
| NEX cutover | December 14, 2026 | A UUID | A counter | As today | Apply the sequencing rule; `hash` is deprecated |
| Empty hash | December 29, 2026, 15:00–16:00 UTC | A UUID | A counter | `""` | Rely on `epoch` and `seq`; skip hash checks |

> [!WARNING]
>
> If your parser rejects unknown keys, allow `epoch` and `seq` on `book`
> messages and on `price_changes[]` entries before the NEX cutover on
> December 14, 2026.

A message without `epoch`, or with an empty `epoch`, isn't sequenced. Write your
client to handle both cases now: keep today's behavior while `epoch` is missing
or `""`, and apply the sequencing rule once it has a value. Then the same
release works before and after the cutover.

These don't change: `best_bid_ask`, `tick_size_change`, `last_trade_price`,
`new_market`, `market_resolved`, the user channel, and the names and order of existing keys. The new keys come last
in each object.

> [!NOTE]
>
> You can test the sequenced feed before the cutover on the NEX preprod
> environment ([NEX Sandbox](https://docs.polymarket.com/nex/overview.md)) at
> `wss://nex-ws.preprod.defi.euw2.polymarket.sh/ws/market`. See [Connect to
> NEX](https://docs.polymarket.com/nex/connect.md) and [WebSocket Feeds](https://docs.polymarket.com/nex/websocket-feeds.md) for access and
> connection details.

## Field Reference

`epoch` and `seq` appear on every `book` message, including each book in the
subscribe snapshot, and on every entry of `price_changes[]` in a `price_change`
message.

| Key | Type | Meaning |
| - | - | - |
| `epoch` | string | A UUID that identifies the publisher instance. A new value means the publisher restarted and every counter reset. `""` means the feed isn't sequenced. |
| `seq` | integer (u64) | On a `price_changes[]` entry, the sequence number of that level change. On a `book`, the latest sequence number the book includes. |

`seq` is a JSON integer. It stays far below 2^53, so a standard JSON parser
(including JavaScript's) reads it exactly.

### How `seq` Counts

* Each market has one counter, shared by both of its outcome tokens.
* The counter starts at `1` in each epoch and goes up by exactly `1` for each
  published level change.
* Each changed price level gets the next `seq`. A YES level change and its
  mirrored NO level change carry the **same** `seq`, so a client subscribed to
  only one token still sees contiguous numbers.
* A `book` carries the latest `seq`, or `0` if nothing has been published for
  that market yet in this epoch.
* Closing and recreating a market keeps its counter within an epoch.
* NEX sends a full `book` for each outcome after trades, and when a market is
  created, cleared or closed.

## Examples

These examples follow one market from its subscribe snapshot through a new bid
and a trade. The client subscribed to both outcome tokens:

* YES: `76043073756653678226373981964075571318267289248134717369284518995922789326425`
* NO: `31690934263385727664202099278545688007799199447969475608906331829650099442770`

Each block shows the message today and after the NEX cutover. The NEX cutover
messages show the grace period; from December 29, 2026, each `hash` in them is
`""`.

### Subscribe Snapshot

After you subscribe, the first message is a JSON array with one `book` per
token. Both books carry the market's latest `seq`, here `41`.

```json Today theme={null}
[
  {
    "market": "0x311d0c4b6671ab54af4970c06fcf58662516f5168997bdda209ec3db5aa6b0c1",
    "asset_id": "76043073756653678226373981964075571318267289248134717369284518995922789326425",
    "bids": [
      { "price": "0.47", "size": "1250" },
      { "price": "0.48", "size": "800" },
      { "price": "0.49", "size": "310.5" }
    ],
    "asks": [
      { "price": "0.53", "size": "400" },
      { "price": "0.52", "size": "900" },
      { "price": "0.51", "size": "220" }
    ],
    "hash": "da5a6c73c20c14b841b3e23535e8d8fbf09e4eec",
    "timestamp": "1797250000123",
    "event_type": "book"
  },
  {
    "market": "0x311d0c4b6671ab54af4970c06fcf58662516f5168997bdda209ec3db5aa6b0c1",
    "asset_id": "31690934263385727664202099278545688007799199447969475608906331829650099442770",
    "bids": [
      { "price": "0.47", "size": "400" },
      { "price": "0.48", "size": "900" },
      { "price": "0.49", "size": "220" }
    ],
    "asks": [
      { "price": "0.53", "size": "1250" },
      { "price": "0.52", "size": "800" },
      { "price": "0.51", "size": "310.5" }
    ],
    "hash": "62294e5186a6c63f77b04036427246f0c8210c32",
    "timestamp": "1797250000123",
    "event_type": "book"
  }
]
```

```json NEX Cutover theme={null}
[
  {
    "market": "0x311d0c4b6671ab54af4970c06fcf58662516f5168997bdda209ec3db5aa6b0c1",
    "asset_id": "76043073756653678226373981964075571318267289248134717369284518995922789326425",
    "bids": [
      { "price": "0.47", "size": "1250" },
      { "price": "0.48", "size": "800" },
      { "price": "0.49", "size": "310.5" }
    ],
    "asks": [
      { "price": "0.53", "size": "400" },
      { "price": "0.52", "size": "900" },
      { "price": "0.51", "size": "220" }
    ],
    "hash": "da5a6c73c20c14b841b3e23535e8d8fbf09e4eec",
    "timestamp": "1797250000123",
    "event_type": "book",
    "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
    "seq": 41
  },
  {
    "market": "0x311d0c4b6671ab54af4970c06fcf58662516f5168997bdda209ec3db5aa6b0c1",
    "asset_id": "31690934263385727664202099278545688007799199447969475608906331829650099442770",
    "bids": [
      { "price": "0.47", "size": "400" },
      { "price": "0.48", "size": "900" },
      { "price": "0.49", "size": "220" }
    ],
    "asks": [
      { "price": "0.53", "size": "1250" },
      { "price": "0.52", "size": "800" },
      { "price": "0.51", "size": "310.5" }
    ],
    "hash": "62294e5186a6c63f77b04036427246f0c8210c32",
    "timestamp": "1797250000123",
    "event_type": "book",
    "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
    "seq": 41
  }
]
```

### One Level Change

A new YES bid of 150 at `0.50` is one level change. It appears once for each
token: as a YES `BUY` level at `0.50` and as the mirrored NO `SELL` level at
the complementary price `1 - 0.50 = 0.50`. Both entries carry `seq` `42`.

```json Today theme={null}
{
  "market": "0x311d0c4b6671ab54af4970c06fcf58662516f5168997bdda209ec3db5aa6b0c1",
  "price_changes": [
    {
      "asset_id": "76043073756653678226373981964075571318267289248134717369284518995922789326425",
      "price": "0.50",
      "size": "150",
      "side": "BUY",
      "hash": "9c8375f3c8736780c42b07dcf3ac0fce3a2985fb",
      "best_bid": "0.50",
      "best_ask": "0.51"
    },
    {
      "asset_id": "31690934263385727664202099278545688007799199447969475608906331829650099442770",
      "price": "0.50",
      "size": "150",
      "side": "SELL",
      "hash": "3cd59d4e1599b6f568526a4e03499875eab652ff",
      "best_bid": "0.49",
      "best_ask": "0.50"
    }
  ],
  "timestamp": "1797250001450",
  "event_type": "price_change"
}
```

```json NEX Cutover theme={null}
{
  "market": "0x311d0c4b6671ab54af4970c06fcf58662516f5168997bdda209ec3db5aa6b0c1",
  "price_changes": [
    {
      "asset_id": "76043073756653678226373981964075571318267289248134717369284518995922789326425",
      "price": "0.50",
      "size": "150",
      "side": "BUY",
      "hash": "9c8375f3c8736780c42b07dcf3ac0fce3a2985fb",
      "best_bid": "0.50",
      "best_ask": "0.51",
      "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
      "seq": 42
    },
    {
      "asset_id": "31690934263385727664202099278545688007799199447969475608906331829650099442770",
      "price": "0.50",
      "size": "150",
      "side": "SELL",
      "hash": "3cd59d4e1599b6f568526a4e03499875eab652ff",
      "best_bid": "0.49",
      "best_ask": "0.50",
      "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
      "seq": 42
    }
  ],
  "timestamp": "1797250001450",
  "event_type": "price_change"
}
```

A client subscribed only to YES receives just the first entry, still with
`seq` `42`.

During the grace period on NEX, each entry's `hash` is the hash of that token's
book after the whole update. When one message changes several levels of the same token, as in the
trade below, its entries for that token share one hash, and the `book` that
follows carries it too. If you verify the hash, do it after applying all of a
message's entries for the token.

### A Trade Across Two Levels

A YES buy of 720 takes all 220 at `0.51` and 500 of the 900 at `0.52`. That
changes two levels, which get consecutive numbers: `43` empties the `0.51` ask,
and `44` reduces the `0.52` ask to 400. Each change appears for both tokens.

```json Today theme={null}
{
  "market": "0x311d0c4b6671ab54af4970c06fcf58662516f5168997bdda209ec3db5aa6b0c1",
  "price_changes": [
    {
      "asset_id": "76043073756653678226373981964075571318267289248134717369284518995922789326425",
      "price": "0.51",
      "size": "0",
      "side": "SELL",
      "hash": "604a6c3c545c629d7d5c271d23b5f005ccba04f1",
      "best_bid": "0.50",
      "best_ask": "0.52"
    },
    {
      "asset_id": "31690934263385727664202099278545688007799199447969475608906331829650099442770",
      "price": "0.49",
      "size": "0",
      "side": "BUY",
      "hash": "d600f5e70583c7b4b0e19c4b0474bd51de657b07",
      "best_bid": "0.48",
      "best_ask": "0.50"
    },
    {
      "asset_id": "76043073756653678226373981964075571318267289248134717369284518995922789326425",
      "price": "0.52",
      "size": "400",
      "side": "SELL",
      "hash": "4c04a1aaa659cd3eae5ce04c6dd5ced800709318",
      "best_bid": "0.50",
      "best_ask": "0.52"
    },
    {
      "asset_id": "31690934263385727664202099278545688007799199447969475608906331829650099442770",
      "price": "0.48",
      "size": "400",
      "side": "BUY",
      "hash": "e3ab7f7b7ce2e244d45a444efff19412178571cd",
      "best_bid": "0.48",
      "best_ask": "0.50"
    }
  ],
  "timestamp": "1797250002871",
  "event_type": "price_change"
}
```

```json NEX Cutover theme={null}
{
  "market": "0x311d0c4b6671ab54af4970c06fcf58662516f5168997bdda209ec3db5aa6b0c1",
  "price_changes": [
    {
      "asset_id": "76043073756653678226373981964075571318267289248134717369284518995922789326425",
      "price": "0.51",
      "size": "0",
      "side": "SELL",
      "hash": "4c04a1aaa659cd3eae5ce04c6dd5ced800709318",
      "best_bid": "0.50",
      "best_ask": "0.52",
      "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
      "seq": 43
    },
    {
      "asset_id": "31690934263385727664202099278545688007799199447969475608906331829650099442770",
      "price": "0.49",
      "size": "0",
      "side": "BUY",
      "hash": "e3ab7f7b7ce2e244d45a444efff19412178571cd",
      "best_bid": "0.48",
      "best_ask": "0.50",
      "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
      "seq": 43
    },
    {
      "asset_id": "76043073756653678226373981964075571318267289248134717369284518995922789326425",
      "price": "0.52",
      "size": "400",
      "side": "SELL",
      "hash": "4c04a1aaa659cd3eae5ce04c6dd5ced800709318",
      "best_bid": "0.50",
      "best_ask": "0.52",
      "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
      "seq": 44
    },
    {
      "asset_id": "31690934263385727664202099278545688007799199447969475608906331829650099442770",
      "price": "0.48",
      "size": "400",
      "side": "BUY",
      "hash": "e3ab7f7b7ce2e244d45a444efff19412178571cd",
      "best_bid": "0.48",
      "best_ask": "0.50",
      "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
      "seq": 44
    }
  ],
  "timestamp": "1797250002871",
  "event_type": "price_change"
}
```

From the NEX cutover, a full `book` for each token follows the trade, as two
separate messages. Both carry `seq` `44`, the same as your cursor after the
trade, so your client replaces its book with an identical one.

```json YES Book After the Trade theme={null}
{
  "market": "0x311d0c4b6671ab54af4970c06fcf58662516f5168997bdda209ec3db5aa6b0c1",
  "asset_id": "76043073756653678226373981964075571318267289248134717369284518995922789326425",
  "bids": [
    { "price": "0.47", "size": "1250" },
    { "price": "0.48", "size": "800" },
    { "price": "0.49", "size": "310.5" },
    { "price": "0.50", "size": "150" }
  ],
  "asks": [
    { "price": "0.53", "size": "400" },
    { "price": "0.52", "size": "400" }
  ],
  "hash": "4c04a1aaa659cd3eae5ce04c6dd5ced800709318",
  "timestamp": "1797250002871",
  "event_type": "book",
  "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
  "seq": 44
}
```

```json NO Book After the Trade theme={null}
{
  "market": "0x311d0c4b6671ab54af4970c06fcf58662516f5168997bdda209ec3db5aa6b0c1",
  "asset_id": "31690934263385727664202099278545688007799199447969475608906331829650099442770",
  "bids": [
    { "price": "0.47", "size": "400" },
    { "price": "0.48", "size": "400" }
  ],
  "asks": [
    { "price": "0.53", "size": "1250" },
    { "price": "0.52", "size": "800" },
    { "price": "0.51", "size": "310.5" },
    { "price": "0.50", "size": "150" }
  ],
  "hash": "e3ab7f7b7ce2e244d45a444efff19412178571cd",
  "timestamp": "1797250002871",
  "event_type": "book",
  "epoch": "019b1a6e-4c2f-7a3d-8e51-3f9c0b7d2a64",
  "seq": 44
}
```

The trade also produces `last_trade_price` messages. They carry no `epoch` or
`seq`; handle them as you do today.

## Keep Your Book in Sync

Track a cursor `(epoch, seq)` for each asset you subscribe to. Two outcome
tokens of one market share a counter, but each keeps its own cursor, so the
same `seq` on a YES entry and a NO entry is not a duplicate.

1. **Unsequenced feed.** If a message's `epoch` is `""` (or missing), keep your
   current logic: a `book` replaces your book and sets the cursor to `("", 0)`,
   and a `price_changes[]` entry sets that level's size.
2. **On a `book`:** if its `epoch` differs from your cursor's, or the `epoch`
   matches and its `seq` is greater than or equal to your cursor's, replace your
   local book for that asset and set the cursor to the book's `(epoch, seq)`. If
   the `epoch` matches and its `seq` is lower, ignore the book: it is older than
   what you have.
3. **On a `price_change`:** process its `price_changes[]` entries in order.
   For each entry, using that entry's `asset_id`:
   1. If there is no book for the asset yet, drop the entry. The book will
      arrive.
   2. If the entry's `epoch` differs from the cursor's, resync the asset.
   3. If its `seq` is less than or equal to the cursor's, it is a duplicate:
      drop it.
   4. If its `seq` is the cursor's plus 1, apply it (a size of `0` removes the
      level) and set the cursor's `seq` to it.
   5. If its `seq` is more than the cursor's plus 1, you missed an update:
      resync the asset.
4. **Resync** an asset by unsubscribing and resubscribing it on the same
   connection, or by reconnecting. Drop that asset's `price_changes[]` entries
   until a `book` for it arrives, then rebuild from that book.
5. **Hash.** `hash` is deprecated. Until December 29, 2026, it works as today,
   so existing hash checks keep running. If `hash` is `""`, skip the check, and
   don't fetch a REST book because the hash doesn't match. From December 29,
   2026, every `hash` is `""`.

To resync one asset on an open connection, send:

```json theme={null}
{ "operation": "unsubscribe", "assets_ids": ["<asset_id>"] }
```

```json theme={null}
{ "operation": "subscribe", "assets_ids": ["<asset_id>"] }
```

### Reference Code

These clients read the raw `/ws/market` JSON and implement the rule above for
both today's feed and the NEX cutover. Use them as a starting point or
as a spec for your own client.

> [tab] TypeScript
>
> `MarketBooks` keeps one book per asset. Pass every text frame to `onFrame`,
> and give it a callback that resubscribes an asset. Requires Node.js 22 or
> later for the global `WebSocket`.
>
> ```typescript theme={null}
> type Level = { price: string; size: string };
>
> type BookMessage = {
>   event_type: "book";
>   market: string;
>   asset_id: string;
>   bids: Level[];
>   asks: Level[];
>   hash: string;
>   timestamp: string;
>   epoch?: string; // missing before the NEX cutover
>   seq?: number;
> };
>
> type PriceChangeEntry = {
>   asset_id: string;
>   price: string;
>   size: string;
>   side: "BUY" | "SELL";
>   hash: string;
>   best_bid: string;
>   best_ask: string;
>   epoch?: string;
>   seq?: number;
> };
>
> type AssetBook = {
>   epoch: string; // "" while the feed is unsequenced
>   seq: number;
>   bids: Map<string, string>; // normalized price -> size
>   asks: Map<string, string>;
>   resyncing: boolean;
> };
>
> // "0.50" and "0.5" are the same level.
> const priceKey = (price: string) =>
>   price.includes(".") ? price.replace(/0+$/, "").replace(/\.$/, "") : price;
>
> const toSide = (levels: Level[]) =>
>   new Map(levels.map((level) => [priceKey(level.price), level.size]));
>
> export class MarketBooks {
>   private readonly assets = new Map<string, AssetBook>();
>
>   constructor(private readonly resync: (assetId: string) => void) {}
>
>   get(assetId: string): AssetBook | undefined {
>     return this.assets.get(assetId);
>   }
>
>   // Call after reconnecting: the new subscribe snapshot rebuilds every book.
>   reset(): void {
>     this.assets.clear();
>   }
>
>   onFrame(text: string): void {
>     if (text === "PONG") return;
>     let parsed: any;
>     try {
>       parsed = JSON.parse(text);
>     } catch {
>       return; // plain-text frames such as error replies
>     }
>     for (const message of Array.isArray(parsed) ? parsed : [parsed]) {
>       if (!message || typeof message !== "object") continue;
>       if (message.event_type === "book") {
>         this.onBook(message as BookMessage);
>       } else if (message.event_type === "price_change") {
>         for (const entry of message.price_changes as PriceChangeEntry[]) {
>           this.onEntry(entry);
>         }
>       }
>       // best_bid_ask, last_trade_price and tick_size_change are unsequenced.
>     }
>   }
>
>   private onBook(book: BookMessage): void {
>     const epoch = book.epoch ?? "";
>     const seq = book.seq ?? 0;
>     const current = this.assets.get(book.asset_id);
>     if (
>       current &&
>       epoch !== "" &&
>       epoch === current.epoch &&
>       seq < current.seq
>     ) {
>       return; // older than the book we have
>     }
>     // hash is deprecated and "" from December 29, 2026; skip checks when empty.
>     this.assets.set(book.asset_id, {
>       epoch,
>       seq,
>       bids: toSide(book.bids),
>       asks: toSide(book.asks),
>       resyncing: false,
>     });
>   }
>
>   private onEntry(entry: PriceChangeEntry): void {
>     const book = this.assets.get(entry.asset_id);
>     if (!book || book.resyncing) return; // wait for a book
>
>     const epoch = entry.epoch ?? "";
>     if (epoch !== book.epoch) {
>       this.startResync(entry.asset_id, book);
>       return;
>     }
>     if (epoch === "") {
>       applyLevel(book, entry); // unsequenced: today's behavior
>       return;
>     }
>
>     const seq = entry.seq ?? 0;
>     if (seq <= book.seq) return; // duplicate
>     if (seq !== book.seq + 1) {
>       this.startResync(entry.asset_id, book); // gap
>       return;
>     }
>     applyLevel(book, entry);
>     book.seq = seq;
>   }
>
>   private startResync(assetId: string, book: AssetBook): void {
>     book.resyncing = true;
>     this.resync(assetId);
>   }
> }
>
> function applyLevel(book: AssetBook, entry: PriceChangeEntry): void {
>   const side = entry.side === "BUY" ? book.bids : book.asks;
>   const key = priceKey(entry.price);
>   if (Number(entry.size) === 0) side.delete(key);
>   else side.set(key, entry.size);
> }
> ```
>
> Connect, subscribe, and wire the resync callback to an unsubscribe and
> resubscribe for that asset:
>
> ```typescript theme={null}
> const MARKET_WS = "wss://ws-subscriptions-clob.polymarket.com/ws/market";
> const assetIds = ["<yes_asset_id>", "<no_asset_id>"];
>
> let ws: WebSocket;
> const books = new MarketBooks((assetId) => {
>   ws.send(JSON.stringify({ operation: "unsubscribe", assets_ids: [assetId] }));
>   ws.send(JSON.stringify({ operation: "subscribe", assets_ids: [assetId] }));
> });
>
> function connect(): void {
>   ws = new WebSocket(MARKET_WS);
>   let ping: ReturnType<typeof setInterval>;
>   ws.addEventListener("open", () => {
>     books.reset();
>     ws.send(JSON.stringify({ type: "market", assets_ids: assetIds }));
>     ping = setInterval(() => ws.send("PING"), 10_000);
>   });
>   ws.addEventListener("message", (event) => books.onFrame(String(event.data)));
>   ws.addEventListener("close", () => {
>     clearInterval(ping);
>     setTimeout(connect, 1_000); // use backoff in production
>   });
> }
>
> connect();
> ```

> [tab] Python
>
> `MarketBooks` keeps one book per asset. Pass every text frame to
> `on_frame`, and give it a callback that queues an asset for
> resubscription.
>
> ```python theme={null}
> import json
> from collections.abc import Callable
> from dataclasses import dataclass, field
> from decimal import Decimal
>
>
> @dataclass
> class AssetBook:
>     epoch: str  # "" while the feed is unsequenced
>     seq: int
>     bids: dict[Decimal, str] = field(default_factory=dict)  # price -> size
>     asks: dict[Decimal, str] = field(default_factory=dict)
>     resyncing: bool = False
>
>
> def _side(levels: list[dict]) -> dict[Decimal, str]:
>     # Decimal keys make "0.50" and "0.5" the same level.
>     return {Decimal(level["price"]): level["size"] for level in levels}
>
>
> def _apply_level(book: AssetBook, entry: dict) -> None:
>     side = book.bids if entry["side"] == "BUY" else book.asks
>     price = Decimal(entry["price"])
>     if Decimal(entry["size"]) == 0:
>         side.pop(price, None)
>     else:
>         side[price] = entry["size"]
>
>
> class MarketBooks:
>     def __init__(self, resync: Callable[[str], None]) -> None:
>         self._resync = resync
>         self.assets: dict[str, AssetBook] = {}
>
>     def reset(self) -> None:
>         """Call after reconnecting: the new subscribe snapshot rebuilds every book."""
>         self.assets.clear()
>
>     def on_frame(self, text: str) -> None:
>         if text == "PONG":
>             return
>         try:
>             parsed = json.loads(text)
>         except json.JSONDecodeError:
>             return  # plain-text frames such as error replies
>         for message in parsed if isinstance(parsed, list) else [parsed]:
>             if not isinstance(message, dict):
>                 continue
>             if message.get("event_type") == "book":
>                 self._on_book(message)
>             elif message.get("event_type") == "price_change":
>                 for entry in message["price_changes"]:
>                     self._on_entry(entry)
>             # best_bid_ask, last_trade_price and tick_size_change are unsequenced.
>
>     def _on_book(self, book: dict) -> None:
>         epoch = book.get("epoch", "")
>         seq = book.get("seq", 0)
>         current = self.assets.get(book["asset_id"])
>         if current and epoch and epoch == current.epoch and seq < current.seq:
>             return  # older than the book we have
>         # hash is deprecated and "" from December 29, 2026; skip checks when empty.
>         self.assets[book["asset_id"]] = AssetBook(
>             epoch=epoch, seq=seq, bids=_side(book["bids"]), asks=_side(book["asks"])
>         )
>
>     def _on_entry(self, entry: dict) -> None:
>         book = self.assets.get(entry["asset_id"])
>         if book is None or book.resyncing:
>             return  # wait for a book
>
>         epoch = entry.get("epoch", "")
>         if epoch != book.epoch:
>             self._start_resync(entry["asset_id"], book)
>             return
>         if not epoch:
>             _apply_level(book, entry)  # unsequenced: today's behavior
>             return
>
>         seq = entry.get("seq", 0)
>         if seq <= book.seq:
>             return  # duplicate
>         if seq != book.seq + 1:
>             self._start_resync(entry["asset_id"], book)  # gap
>             return
>         _apply_level(book, entry)
>         book.seq = seq
>
>     def _start_resync(self, asset_id: str, book: AssetBook) -> None:
>         book.resyncing = True
>         self._resync(asset_id)
> ```
>
> Connect with `websockets`, which reconnects when you iterate over
> `connect()`, and resubscribe queued assets after each frame:
>
> ```python theme={null}
> import asyncio
> import json
>
> import websockets
>
> MARKET_WS = "wss://ws-subscriptions-clob.polymarket.com/ws/market"
>
>
> async def _ping(ws) -> None:
>     try:
>         while True:
>             await asyncio.sleep(10)
>             await ws.send("PING")
>     except websockets.ConnectionClosed:
>         pass  # the receive loop reconnects
>
>
> async def run(asset_ids: list[str]) -> None:
>     pending: list[str] = []
>     books = MarketBooks(pending.append)
>
>     async for ws in websockets.connect(MARKET_WS):
>         books.reset()
>         pending.clear()
>         ping = asyncio.create_task(_ping(ws))
>         try:
>             await ws.send(json.dumps({"type": "market", "assets_ids": asset_ids}))
>             async for text in ws:
>                 books.on_frame(text)
>                 while pending:
>                     asset_id = pending.pop()
>                     for operation in ("unsubscribe", "subscribe"):
>                         await ws.send(
>                             json.dumps({"operation": operation, "assets_ids": [asset_id]})
>                         )
>         except websockets.ConnectionClosed:
>             continue
>         finally:
>             ping.cancel()
>
>
> asyncio.run(run(["<yes_asset_id>", "<no_asset_id>"]))
> ```

## Edge Cases and FAQ

> [accordion] My parser rejects unknown keys.
>
> Allow `epoch` and `seq` on `book` objects and on `price_changes[]` entries
> before the NEX cutover on December 14, 2026. `epoch` is a string and `seq`
> is an integer. No other message gains keys, and existing keys keep their
> names and order.

> [accordion] I subscribe to only one outcome token.
>
> You still see contiguous numbers. Both tokens share the market's counter,
> and every level change appears for both tokens with the same `seq`, so no
> number is skipped on your token's stream.

> [accordion] I subscribe to both tokens and see each seq twice.
>
> That is expected: the YES entry and the mirrored NO entry share a `seq`.
> Keep a cursor per asset. Each entry advances its own asset's cursor, so
> neither is a duplicate.

> [accordion] What should I do after a reconnect?
>
> Clear your books and cursors, resubscribe, and rebuild from the subscribe
> snapshot. Its `book` messages set new cursors.

> [accordion] The epoch changed.
>
> The publisher restarted and every counter reset, so `seq` values from the
> old epoch can't be compared with the new ones. A `book` with the new
> `epoch` replaces your book and sets the cursor. If a `price_changes[]`
> entry with the new `epoch` arrives first, resync the asset.

> [accordion] A book arrived with a lower seq than my cursor.
>
> Ignore it when its `epoch` matches your cursor's: your book already
> includes newer changes. A `book` with a `seq` equal to your cursor's
> replaces your book with the same contents, for example after a trade.

> [accordion] A market closed and reopened.
>
> The counter continues within the epoch. NEX sends a full `book` for each
> outcome when a market is created, cleared or closed; apply it with the same
> rule.

> [accordion] When does the hash go away?
>
> `hash` is deprecated from the NEX cutover. NEX keeps sending it, computed
> as today, for a grace period. From December 29, 2026, `hash` is
> `""` on `book` messages and on `price_changes[]` entries. The key stays so
> existing parsers keep working. During the grace period, the messages sent
> when a market closes already carry an empty `hash`. Skip hash verification
> whenever `hash` is empty. In particular, don't fetch a REST book when the
> hash doesn't match: every message would mismatch, and your client would
> loop. This page covers the market channel only.

> [accordion] Why is the hash going away?
>
> A hash can tell you that your book differs, but not which update you
> missed or when. `epoch` and `seq` show a missed update on the next message
> of the same stream, so you resync only the affected asset and only when
> you need to. Move your checks to `epoch` and `seq` during the grace period.

> [accordion] Are seq values safe as JavaScript numbers?
>
> Yes. `seq` is a JSON integer. It stays far below 2^53, so a standard JSON
> parser (including JavaScript's) reads it exactly.

## Instructions for Your Coding Agent

Copy this into your coding agent along with the path to your market-channel
client.

```text theme={null}
Update our Polymarket market-channel client (/ws/market) to support book
sequencing. Implement and test the following contract.

Contract
- From the NEX cutover (December 14, 2026), every `book` message (including each book in the
  subscribe snapshot, which is a top-level JSON array of `book` objects) and
  every entry of `price_changes[]` in a `price_change` message carries two new
  keys, appended after the existing keys:
  - `epoch`: a UUID identifying the publisher instance. A new value means the
    publisher restarted and all counters reset. `""` means the feed is not
    sequenced.
  - `seq`: a JSON integer (u64), e.g. 42. It stays far below 2^53, so a
    standard JSON parser (including JavaScript's) reads it exactly. Compare it
    numerically.
- Before the cutover: messages have no `epoch` or `seq`; `hash` is unchanged.
- NEX cutover (December 14, 2026): `epoch` and `seq` carry real values.
  `hash` is deprecated but still sent for a grace period. During it,
  every `price_changes[]` entry for a token in one message carries the hash of
  that token's book after the whole message, the same hash as the `book` that
  follows, and messages sent when a market closes carry `hash` "".
- Empty hash (December 29, 2026): `hash` is "" on `book` messages and
  `price_changes[]` entries (the key stays). `epoch` and `seq` are the only
  way to check the book.
- Counters are per market and shared by both outcome tokens. Each changed price
  level gets the next seq, starting at 1 and increasing by exactly 1. A YES
  change and its mirrored NO change carry the same seq, so a one-token
  subscription still sees contiguous seqs. A `book` carries the latest seq (0
  if nothing has been published in this epoch). NEX sends a full `book` per
  outcome after trades and on market create, clear or close.
- `best_bid_ask`, `tick_size_change`, `last_trade_price`, `new_market`,
  `market_resolved` and the user channel are unchanged and unsequenced.

Rule (cursor = (epoch, seq) per asset_id)
1. If a message's `epoch` is "" or missing, keep current behavior: a `book`
   replaces the local book; a `price_changes[]` entry sets the level size.
2. On `book`: if epoch differs from the cursor, or epoch matches and
   seq >= cursor.seq, replace the local book and set the cursor. If epoch
   matches and seq < cursor.seq, ignore it.
3. On `price_change`, process `price_changes[]` entries in order, per entry
   asset_id:
   - no local book for the asset yet: drop the entry;
   - epoch differs from the cursor: resync;
   - seq <= cursor.seq: duplicate, drop;
   - seq == cursor.seq + 1: apply (size "0" removes the level), set cursor.seq;
   - seq > cursor.seq + 1: gap, resync.
4. Resync: send {"operation":"unsubscribe","assets_ids":[id]} then
   {"operation":"subscribe","assets_ids":[id]} (or reconnect), drop that
   asset's entries until a `book` for it arrives, then rebuild from that book.
   Do not trigger a second resync while one is pending.
5. Hash verification is optional during the grace period: run it after
   applying all of a message's entries for a token, skip it when `hash` is "",
   and never fetch a REST book because of a hash mismatch on this feed. Do not
   depend on it; from December 29, 2026, every `hash` is "".
6. On reconnect, clear all books and cursors and rebuild from the subscribe
   snapshot.
7. Accept unknown keys; never reject `epoch` or `seq`.

Tests to add (feed recorded JSON frames through the client)
- Before the cutover: books and entries without epoch or seq (or with epoch
  ""); the book updates exactly as before, and existing hash handling still
  runs.
- Sequenced happy path: snapshot at seq 41, entries 42, 43, 44 apply in order.
- One-token subscription: only YES entries arrive; seqs are contiguous.
- Both tokens: YES and NO entries with the same seq both apply.
- Duplicate: an entry with seq <= cursor is dropped and the book is unchanged.
- Gap: cursor 42, entry 44 triggers exactly one resync; later entries are
  dropped until a book arrives; the book restores normal processing.
- Epoch change: an entry with a new epoch triggers a resync; a book with a new
  epoch replaces the local book even if its seq is lower.
- Stale book: same epoch with seq < cursor is ignored; seq == cursor replaces.
- Hash: a multi-level message whose entries for one token share a hash
  verifies after all its entries apply; a book or entry with hash "" is
  applied, no hash check runs, and no REST request is made.
- Number type: `seq` is read as a JSON integer and compared numerically,
  never as a string (e.g. 100 > 99).
- Strict schema: messages with the new keys parse without error.
- Transition: a sequenced entry after an unsequenced book triggers a resync; a
  sequenced book after unsequenced state is accepted.
```


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
