<p align="center">
  <img src=".github/assets/hero.svg" width="100%" alt="MindVerse ($MVERSE) on Ethereum: all-time-high market cap $5.7M. The Trader Mind, Amplified.">
</p>

<p align="center">
  <a href="https://gmgn.ai/eth/token/0xf67366e83cc9b115ef8cca93baed1f03e6d3ca9a"><img src=".github/assets/btn-chart.svg" height="34" alt="MVERSE chart on GMGN"></a>
</p>

**MindVerse** was an AI crypto companion on Telegram. You could ask it about any token, in any
language, and it answered with audits, live prices and gas fees. It could also swap tokens, trade on
centralised exchanges and bridge across chains, with no KYC, no sign-up and no wallet connection.
Its token, $MVERSE, launched on Ethereum on March 7, 2024 and peaked at about a **$5.7M** market cap.

> [!IMPORTANT]
> The source code was lost to a computer failure years ago, and the original repository no longer
> exists. This repository is a record of the project: what it was, when it launched, and an on-chain
> link between the wallet that deployed it and this GitHub account. See
> [Proof of ownership](#proof-of-ownership).

## What it was

- **A Telegram bot.** It lived at `@mindverse_bot`. You talked to it in plain language and it
  replied like a chat.
- **An LLM tuned for crypto.** It pulled data from several sources and summarised it: token
  audits, prices, charts, liquidity, wallet portfolios, social media trends and gas fees. In May 2024
  its engine moved to GPT-4o.
- **Trading with no account.** Swaps, CEX trades and cross-chain transfers ran from the chat, with no
  KYC, no registration and no wallet to connect. Solana trading was added later.
- **The MVERSE token.** Holders got early access to new tools and premium features, and the plan
  was to share revenue from swaps and bridging with them.

## How it worked

<img src=".github/assets/how.svg" width="100%" alt="How MindVerse worked: ask in any language, live data behind it, trade without KYC, swap across chains">

## Features

<img src=".github/assets/features.svg" width="100%" alt="MindVerse features: token audits, real-time prices, token swapping, CEX trading, bridging, portfolio tracking">

## Screens

<img src=".github/assets/screens.svg" width="100%" alt="MindVerse screens: the docs and the Telegram bot answering a gas price question">

## Timeline

| Date | |
| --- | --- |
| Mar 7, 2024 | $MVERSE launches on Uniswap V2; ownership is renounced the same evening |
| Apr 3, 2024 | All-time high, about $0.57 a token |
| Apr 26, 2024 | An all-in-one trending tokens tool is announced |
| Apr 27, 2024 | Partner project Snackbox AI shows what it built for MindVerse |
| May 7, 2024 | Real-time Ethereum gas fees, asked for in any language |
| May 22, 2024 | Solana trading back online |
| May 29, 2024 | The AI engine is upgraded to GPT-4o |

Dates are from [@MindVerseERC20](https://x.com/MindVerseERC20) and the chain.

## Token

| | |
| --- | --- |
| Name | MindVerse |
| Ticker | MVERSE |
| Chain | Ethereum (ERC-20) |
| Contract | [`0xf67366e83cc9b115ef8cca93baed1f03e6d3ca9a`](https://etherscan.io/token/0xf67366e83cc9b115ef8cca93baed1f03e6d3ca9a) |
| Supply | 10,000,000 (18 decimals) |
| Tax | 5% buy, 5% sell |
| Deployed | March 7, 2024, 20:20 UTC, block 19,385,642 |
| Liquidity | Uniswap V2, MVERSE / WETH |
| Ownership | Renounced |
| All-time high | About $5.7M market cap |

## Roadmap, as published

1. **Launch:** research and build on large language models, ship the AI bot, launch the token,
   improve the bot from user feedback.
2. **Q2 2024:** more crypto tools, a bigger analytics suite shaped by user feedback, partnerships
   with other platforms.
3. **Q3 2024:** an API for partners to build on, a revenue-sharing plan for holders, more supported
   chains.
4. **Q4 2024:** listings on new exchanges, and the bot on Discord and WhatsApp.

## Proof of ownership

The contract was deployed by
[`0x045A1C761613415FD6C18467294263B76E578661`](https://etherscan.io/address/0x045A1C761613415FD6C18467294263B76E578661)
in transaction
[`0xba33ce7e…49f0e0`](https://etherscan.io/tx/0xba33ce7ebeec0a67a2db4b108e2b85e9c9702183ca61716aaa423dbf5d49f0e0).
Only the holder of that wallet's key can send a transaction from it, so the wallet sends one to
itself carrying this message:

```text
I deployed MindVerse ($MVERSE, 0xf67366e83cc9b115ef8cca93baed1f03e6d3ca9a) from this wallet on March 7, 2024. My GitHub is github.com/BastianMIllan.
```

**Proof transaction:** pending.

To check it, open the transaction on Etherscan and confirm that **From** is the deployer address
above. Then, under **More details**, set **Input Data** to **View Input As > UTF-8** to read the
message.

## Archive

- The website, as archived on March 10, 2024:
  [mindverse.global on the Wayback Machine](https://web.archive.org/web/20240310091855/https://mindverse.global/)
- The docs, as archived on May 11, 2024:
  [docs.mindverse.global on the Wayback Machine](https://web.archive.org/web/20240511152150/https://docs.mindverse.global/)
- The X account, still up: [@MindVerseERC20](https://x.com/MindVerseERC20)

The logo, banner and feature art are in [`brand/`](brand), and the X banner, avatar and a bot reply
are in [`media/`](media).

<p align="center">
  <img src="media/x-banner.jpg" width="100%" alt="The MindVerse X banner: mindverse, Explore the limitless">
</p>

---

<sub>Built by <a href="https://github.com/BastianMIllan">Bastian Milan</a> · <a href="https://x.com/Kvothe_Web3">@Kvothe_Web3</a></sub>
