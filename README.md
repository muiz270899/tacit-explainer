# Tacit in plain sight

A one-page explainer of the Tacit protocol, built for
[poidh bounty #1578](https://poidh.xyz/base/bounty/1578) — "Build the Definitive
One-Page Tacit Explainer".

**Live site:** https://muiz270899.github.io/tacit-explainer/

Tacit puts confidential assets directly on Bitcoin: amounts are hidden inside
Taproot envelopes as Pedersen commitments, state is validated by indexers, an
immutable confidential pool on Ethereum enables private DeFi, and SP1
zero-knowledge proofs reflect each chain's state to the other — no bridge
signer, no federation, no custodian. A dedicated zk-rollup (the Tacit chain,
settled on Ethereum) carries private TAC payments.

## What is on the page

One self-contained `index.html` (no build step, no framework, no external
scripts, fonts, or analytics) in nine sections:

1. **Four ledgers, one note** — the mental model: Bitcoin, the Ethereum pool,
   reflection, and the rollup, all anchored on one object, the Pedersen
   commitment `C = v·H + r·G`.
2. **What every other design gives up** — how Tacit differs from mixers,
   federated bridges, and wrapped-asset designs.
3. **Architecture on one canvas** — the full system diagram.
4. **Each piece in its own terms** — envelopes, commitments, the pool, the
   proofs, the rollup.
5. **What is hidden, what is not** — amounts and certain linkages are hidden;
   Bitcoin addresses, v1 asset IDs, and entry/exit points stay public.
6. **Four assets, one address** — TAC, cBTC, cUSD and the pool's native assets.
7. **What you can actually do** — the private DeFi surface that exists today.
8. **The honest part** — the protocol's own stated limits, quoted: cBTC
   custody is economic until covenants, and reflection halts rather than
   rewrites history on deep reorgs.
9. **Primary sources and mainnet addresses** — every source linked, and the
   deployment addresses from `docs/DEPLOYMENTS.md`, each linked to Etherscan.

## Sources, in priority order

1. The Tacit repository itself: `whitepaper/WHITEPAPER.md`, `SPEC.md`,
   `README.md`, `docs/DEPLOYMENTS.md`, `docs/TACIT-BLOCKS.md`
   (https://github.com/z0r0z/tacit)
2. https://tacit.finance — used only for fixed facts; live figures (APY,
   wallet counts, points) are deliberately not reproduced because they change.

Where the primary sources disagree, the page shows the disagreement instead of
flattening it — for example the operations multisig is 2-of-4 in the
whitepaper and 2-of-5 in the README; both are printed with a footnote. The
same applies to the cBTC escrow description.

## Design choices

- A single page and a single scroll: the bounty asks for one page, so there
  is no multi-page navigation.
- Two anchors carry the whole page — one object (the Pedersen commitment) and
  one count (three layers, plus the separate rollup) — so a first-time reader always knows where they
  are.
- Dark theme with a gold accent; all CSS and JS inline; the only images are
  the Open Graph card (`og.png`, rendered from the editable `og.svg` so the
  bounty number is pixel-exact).

## Deploy

Static hosting of the repository root is all that is needed (GitHub Pages:
Settings → Pages → deploy from `main`, root). `index.html` already carries
the canonical URL and an absolute `og:image` for the live address above.

## Claim text for poidh bounty #1578 (ready to paste)

> One-page explainer: "Tacit in plain sight" — confidential assets on
> Bitcoin, an immutable secret pool on Ethereum, and zero-knowledge
> reflection between the two chains.
>
> Live site: https://muiz270899.github.io/tacit-explainer/
> Source (MIT): https://github.com/muiz270899/tacit-explainer
>
> Sources were prioritized from the protocol's own repository — whitepaper,
> SPEC, README, DEPLOYMENTS and TACIT-BLOCKS — over the marketing site, and
> disagreements between the sources are shown with footnotes rather than
> hidden. Design: one self-contained page, nine sections, anchored on the
> Pedersen commitment and the three-layer model, with the mainnet deployment
> addresses linked to Etherscan.

## License

MIT — see `LICENSE`.
