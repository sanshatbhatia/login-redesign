# login-redesign

A redesign of the ZeroTo10.ai sign-in page, in the visual language of the
`allya-ask` gate: a company brain drifting behind a dark well, with the
sign-in form sitting in the quiet middle of it.

Open `index.html` — no build step, no dependencies.

## What's here

`index.html` is self-contained: markup, styles and the background brain in
one file. The design tokens and the `.gate` / `.field` / `.mark` / `.pill` /
`.spinner` rules are lifted verbatim from `allya-ask/src/app/globals.css`,
so this is the same design system rather than a lookalike.

- **The brain** — the same graph as the ask page (ZeroTo10 at the hub, then
  Product, Market, Traction, Model and Team with their topics, plus three
  strands that skip the hub). It drifts, fires a thought along its edges
  every few seconds, and lights up under the pointer.
- **The well** — a radial gradient punched through the middle so the type
  sits in the dark while the graph keeps thinking at the edges.
- **The form** — email and password stacked, with a full-width action.
  The ask page takes a single email and can use a one-tap arrow; sign-in is
  a commitment and two fields make an inline arrow ambiguous, so this uses
  a labelled button instead.
- Pending, error and validation states reuse the same `.spinner` and
  `.is-error` treatment.

## Wiring it up

**This page does not authenticate.** `signIn()` at the bottom of the file is
a stub that only demonstrates the pending and error states:

```js
function signIn() {
  // ---- replace with the real sign-in call ----
}
```

Drop the markup and CSS into the login app and call the existing sign-in
handler from there. Everything else — layout, states, the brain — transfers
unchanged. Leave `setBusy` / `setError` in place; they drive the states the
design already accounts for.

## Notes

- Dark only, by design; the palette is the zeroto10.xyz one.
- Respects `prefers-reduced-motion`: the lamp, spinner, rise-in and the
  brain's animation all stop, and the graph renders as a single static frame.
- The canvas re-fits on a twice-a-second size probe as well as the `resize`
  event, so a resize that lands before the script runs (or an orientation
  change) still lays out correctly.
