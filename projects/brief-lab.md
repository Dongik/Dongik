# Brief Lab

[Run a review](https://ryan-lee-workbench.dochsuri-remoteswitch.workers.dev/studio) · [All projects](../README.md)

A customer taps **Pay** twice on a slow connection. What should the app display while the order is pending? What should the server do if the first request succeeded but the response never reached the phone?

I built Brief Lab to compare three answers to one brief. Three AI agents read the same input in parallel. The interface displays each plan as it arrives.

## Review the checkout example

| Perspective | Question to check |
| --- | --- |
| Product | Can the buyer recover a pending order without restarting payment? |
| Engineering | Do retries reuse the same checkout ID? |
| QA | Does the test cover both a double tap and a reload after a timeout? |

I look for gaps between the plans. For example, if the UI promises recovery after a reload, the implementation needs a way to find the original order and the tests need to verify it.

The demo generates plans. It does not run a checkout or test a payment provider. Use fictional examples only. Briefs go to Cloudflare Workers AI.
