<div align="center">

# Arbify

**Cross-exchange crypto arbitrage — the spreads that are actually real.**

[Live dashboard](https://app.arbify.io) · [arbify.io](https://arbify.io) · [Telegram](https://t.me/arbifyalert_bot)

</div>

---

Most tools show you spreads. **Arbify shows you which ones you can actually trade.**

A big number on a screen usually isn't an opportunity — it's a mirage: a wrong-token match, a
frozen/stale quote, a book too thin to fill, or a last-price transient that vanishes the moment
you try to trade it. Arbify monitors spot/futures spreads across ~11 exchanges and does the hard
part — deciding whether a spread is **executable right now** (bid/ask verified, deep enough to
fill, net of fees) and **flagging the traps** (thin books, mirages, frozen markets, delist risk,
duplicate tickers).

We don't hold your keys and we don't trade for you. **Arbify is signal only** — you decide how
to act, 100% on your own.

## What's here

| | |
|---|---|
| 🛰️ **Live opportunity feed** | Executable, fillable, net-positive spreads over WebSocket (`wss://app.arbify.io/ws/opportunities`), authenticated with a feed-only API key. |
| 🧩 **[arbify-feed-sample](https://github.com/Arbify-IO/arbify-feed-sample)** | Tiny reference consumer — connects to the feed and prints opportunities to the console. Copy it, build your own. |
| 🖥️ **Dashboard** | Spread Sniffer, Opportunities, Funding Carry, Listings, Events, DEX↔CEX — with the trap checklist baked in. [app.arbify.io](https://app.arbify.io) |
| 🔔 **Alerts** | Delist/monitoring warnings and reopen alerts via the [Telegram bot](https://t.me/arbifyalert_bot). |

## Consume the feed

Mint a **feed-only** API key at [app.arbify.io/apikeys.html](https://app.arbify.io/apikeys.html)
(it's read-only — it can't trade, touch config, or move funds), then:

```js
const ws = new WebSocket('wss://app.arbify.io/ws/opportunities?key=YOUR_KEY');
ws.onmessage = e => {
  for (const o of JSON.parse(e.data)) {
    // o.coin, o.source_exchange → o.target_exchange, o.current_spread,
    // o.net_edge_pct, o.suggested_amount_usdt, o.stale, o.trap_class
    if (!o.stale && o.net_edge_pct > 0) act(o);   // your logic, your keys, your call
  }
};
```

See **[arbify-feed-sample](https://github.com/Arbify-IO/arbify-feed-sample)** for a complete,
runnable example.

## The honest finding

Liquid coins price ~0% apart — the **efficiency wall**. Real, durable arbitrage edges are rare
and small; the giant spreads are almost always uncapturable. Arbify's value isn't promising you
easy money — it's telling you the truth about which of the thousands of spreads on screen you
could actually have traded, and getting out of your way on the rest.

---

<div align="center">
<sub>Not financial advice. The feed is informational; any trading you build on it is your own decision and risk.</sub>
</div>
