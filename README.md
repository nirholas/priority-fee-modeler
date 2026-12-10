# Priority Fee Modeler

Priority Fee Modeler is a static browser tool that records the numbers you type for a transaction (payloadBytes, accounts, instructions, computeUnits, loadedAccountBytes, priorityFeeLamports) in a SHA-256 hashed JSON envelope with a fixed `transactionConfig` block, and shows the envelope size against the 4,096-byte Solana transaction v1 limit.

Open it at https://nirholas.github.io/priority-fee-modeler/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it models no fee. Nothing is multiplied or summed: your `priorityFeeLamports` line is stored as text under `inputs`, while the `transactionConfig.priorityFeeLamports` field is always the constant 5000, whatever you type. A real estimate would need a compute unit price and a compute unit limit, and this tool takes neither as a number.

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   payloadBytes=2800
   accounts=18
   instructions=7
   computeUnits=220000
   loadedAccountBytes=48000
   priorityFeeLamports=5000
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`tooling`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your lines as an `inputs` object, your trimmed text as `source`, and a fixed `transactionConfig` block (`computeUnitLimit` and `loadedAccountsDataSizeLimit` set to the string "simulate", `priorityFeeLamports` 5000). The block does not change with your input.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `priority-fee-modeler-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not calculate a fee, simulate or sign a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/priority-fee-modeler
cd priority-fee-modeler
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Priority Fee Modeler?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that records a transaction's resource numbers as a hashed JSON envelope with a constant `transactionConfig` block and shows its byte size against the v1 and legacy limits.

### Does it calculate a priority fee?

No. There is no fee formula in the code. The only fee value in the output that is not your own text is `transactionConfig.priorityFeeLamports: 5000`, a constant that ignores your input.

### If I change priorityFeeLamports, what changes in the JSON?

Only the text under `inputs` and `source`, and the content hash. The `transactionConfig` block keeps 5000, and `computeUnitLimit` and `loadedAccountsDataSizeLimit` keep the placeholder string "simulate".

### What is the byte meter measuring, then?

The size of the JSON envelope the tool prints (plus a fixed 320-byte allowance for v1). It is not the size of a real transaction and not a fee estimate, so numbers like `payloadBytes` do not move it.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (a URL such as `endpoint: https://host:8443/x` stays whole). Lines with no separator are left out of the `inputs` object (they still count toward the content hash), and a repeated key keeps its last value.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/priority-fee-modeler&type=Date)](https://www.star-history.com/#nirholas/priority-fee-modeler&Date)

<!-- three.ws:growth -->
## Support the project

If priority-fee-modeler saves you time, **[star it on GitHub](https://github.com/nirholas/priority-fee-modeler)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=priority-fee-modeler%3A%20Record%20transaction%20numbers%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpriority-fee-modeler) · [Share on Bluesky](https://bsky.app/intent/compose?text=priority-fee-modeler%3A%20Record%20transaction%20numbers%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fpriority-fee-modeler) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpriority-fee-modeler) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpriority-fee-modeler&t=priority-fee-modeler%3A%20Record%20transaction%20numbers%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fpriority-fee-modeler&title=priority-fee-modeler%3A%20Record%20transaction%20numbers%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/priority-fee-modeler` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/priority-fee-modeler/issues) or [start a discussion](https://github.com/nirholas/priority-fee-modeler/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/priority-fee-modeler)](https://github.com/nirholas/priority-fee-modeler/graphs/contributors)

<!-- /three.ws:growth -->
