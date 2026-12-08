# Values and object model

Load before implementing observers, reading parameters or navigating banks.
Sources: `Value`, `Subscribable`, `ObjectProxy`, `Bank`, `Cursor`, `RangedValue`,
`SettableRangedValue`, `Parameter` and the concrete object's parents.

## BW-VAL-01 — Register interest before reading (MUST)

`Value.markInterested()` is called once during `init` for values the driver
reads with `get`. Adding an observer marks interest automatically. Reading an
uninterested value is an API error. This is a host-maintained view of state,
not an arbitrary synchronous query into the DAW.

```javascript
// During init, with transport already created:
const playing = transport.isPlaying();
playing.markInterested();
// Later, in a handler: playing.get()
```

For feedback, `addValueObserver` reports updates through the documented callback.
Do not assume every property is an immediate JavaScript primitive; many methods
return another value interface. Read the exact return type before chaining.

## BW-VAL-02 — Subscription is counter based (MUST)

`Subscribable` starts subscribed, and `subscribe`/`unsubscribe` alter a counter.
Do not repeatedly subscribe on every refresh. Balance mode transitions so a
temporarily hidden meter can resume correctly. The older `setIsSubscribed`
method is deprecated; treat its presence in examples as historical context.

## BW-VAL-03 — Treat proxies and bank slots as views (MUST)

`ObjectProxy.exists()` returns a BooleanValue indicating whether its target
exists/has content. Mark or observe that value too. A bank has a fixed visible
window while scrolling changes which targets its slots represent. A cursor
tracks a target under its own following/pinning semantics. JavaScript reference
identity does not prove that two proxies refer to the same DAW object;
`createEqualsValue` exists for the documented comparison.

Do not conflate `getItemAt(0)` with project track zero after scrolling, or a
cursor device with a permanently fixed plug-in. Re-evaluate mode feedback when
selection, existence, bank position or the following policy changes.

## BW-VAL-04 — Preserve units and control semantics (MUST)

Check each overload's units: normalized ranges, explicit resolutions, beat time,
raw values and formatted display text are not interchangeable. Java numeric
types collapsing to TS `number` lose this information. `Parameter` adds
automation touch, reset and indication behavior over ranged values; wrapper
functions should retain those capabilities rather than expose only a number.

When unsure whether a stale display is a read or feedback issue, inspect
interest registration, subscription state, proxy existence and observer firing
before changing conversion formulas.
