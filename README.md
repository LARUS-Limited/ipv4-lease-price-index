# LARUS IPv4 lease price index

Base-lease prices LARUS quotes for IPv4 address blocks per month, before Continuity, read from the live LARUS price source; recorded months are first-party observations.

| File | What it holds |
|---|---|
| `ipv4-lease-price-index.csv` | The price table: series, month, block size, blocks, addresses, term in months, price per address per month (USD), monthly total (USD). |
| `ipv4-lease-price-index.json` | The full dataset: its description, source, and both series (the live rates and the recorded months). |

The files are the ones LARUS publishes at <https://larus.net/data/ipv4-lease-price-index.csv> and <https://larus.net/data/ipv4-lease-price-index.json> with the article [What a Month of IPv4 Leasing Costs](https://larus.net/blog/what-a-month-of-ipv4-leasing-costs/). They are refreshed every month from LARUS's own price source (`https://larus.net/ipv4/api/price/continuity-quote`); currency USD, location US.

## Use and citation

The data and this description are published under the Creative Commons Attribution 4.0 International licence ([CC BY 4.0](LICENSE)). Use them in research, articles, tools and models; name LARUS as the source and link to <https://larus.net/>.

Cite as: LARUS Limited, *LARUS IPv4 lease price index*, <https://github.com/LARUS-Limited/ipv4-lease-price-index> (the month you read it). `CITATION.cff` carries the same reference for citation tools.

Related data: [IPv4 transfer statistics](https://github.com/LARUS-Limited/ipv4-transfer-statistics) · [IPv4 remaining statistics](https://github.com/LARUS-Limited/ipv4-remaining-statistics)

## LARUS

IPv4 Leasing with Guaranteed Renewal. Your business runs on its IPs. Lease them from the first-party operator whose court-recognized rights foundation, direct operations and Continuity Critical keep them renewing with you. Lease IPv4 You’ll Never Lose.

For ISPs, hosting platforms, data centres and network operators. From your first /24 to Unlimited IPv4, your plan grows with your services.

- [Lease IPv4 addresses from LARUS](https://larus.net/ip-leasing-continuity-assurance/)
- [Global IPv4 pricing and market statistics](https://larus.net/global-ipv4-pricing-market-statistics/)
- [IPv4 leasing: your questions answered](https://larus.net/blog/ipv4-leasing-questions-answered/)
- Tools: [lease-or-buy calculator](https://larus.net/ipv4-lease-or-buy-calculator/) · [IPv4 address lookup](https://larus.net/ip-lookup/) · [transfer checker](https://larus.net/ipv4-transfer-checker/) · [transfer statistics](https://larus.net/ipv4-transfer-statistics/) · [remaining IPv4 statistics](https://larus.net/ipv4-remaining-statistics/) · [subnet calculator](https://larus.net/ipv4-subnet-calculator/)
