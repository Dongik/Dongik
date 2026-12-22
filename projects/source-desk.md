# Source Desk

[Open the support demo](https://ryan-lee-workbench.dochsuri-remoteswitch.workers.dev/desk) · [All projects](../README.md)

A shopper asks for a refund on a personalized item. The store offers a 30-day return window, but the next sentence makes an exception. A support agent needs to see which rule the answer relies on.

## Try three questions

Use the built-in fictional store policy. Each question starts a new conversation.

| Ask | What to check |
| --- | --- |
| Can I return a personalized item after two days? | The returns section says personalized items are final sale. |
| How much is standard shipping for a $59 order? | The free shipping threshold is $60. Smaller orders cost $5 to ship. |
| Do you offer a student discount? | The document gives no student discount policy. An unsupported answer should be flagged. |

## How the citation check works

The browser splits the text into passages, ranks them against the question, and sends up to four passages and the question to a Cloudflare Worker. The model returns an answer, a passage number, and a quotation.

The Worker checks that the quotation occurs in the numbered passage. If that check fails, the interface has no verified quote to show. When it succeeds, the browser highlights the matching words in context.

An exact match proves the words appear in the document. A person still needs to check that the passage supports the answer, especially when a rule has exceptions.

The demo accepts text PDFs, Markdown, and plain text. Use fictional material because selected passages go to the model.
