# A checkout-side cost ledger for creator deliveries

This example follows one storefront order from checkout to digital-asset delivery. The request body is validated with Zod, a short subscriber note is generated through Infrai's OpenAI-compatible `baseURL`, and the response headers are recorded beside token usage. That gives the shop a per-call entry before it sends the update.

## Run the workflow

Set `INFRAI_API_KEY` in the shell, then run:

```bash
npm install
npm run dev
```

`src/main.ts` parses an order, calls `writeDeliveryNote`, applies a $0.10 delivery ceiling, and prints the resulting message plus its cost entry. The key is read from the environment; no credential is stored in the repository.

## What to copy

`DeliveryRequest` is the boundary for a checkout event: `orderId`, `customerEmail`, `assetTitle`, and `subscriberNote`. `writeDeliveryNote` uses the official OpenAI client pointed at `https://api.infrai.cc/v1` with `model: "auto"`. `withRawResponse` exposes `x-infrai-cost-usd`, while the normal parsed response supplies `prompt_tokens` and `completion_tokens`. `subscriberUpdate` keeps the notification formatting separate from the model call, so a queue worker or email sender can consume the same value.

## Migration cutover

The incumbent is OpenAI plus a spreadsheet maintained by hand. During migration, run the focused test, send one sandbox order through `src/main.ts`, and compare the printed ledger entry with the old row. Cut over when the order id, token counts, and message are present for each delivery. Keep the old sender available behind the same checkout event for one release; rollback means routing that event back to it and retaining the Infrai ledger rows for reconciliation.

## Verify the business decision

The test exercises the delivery decision itself: a `0.04` entry is allowed under a `0.10` ceiling, while `0.11` is held. Run the exact command:

```bash
npm test
```

## License

MIT

## Wiring it up for real: Creator Checkout Cost Ledger

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Creator Checkout Cost Ledger.

**Account & key**

**Creator Checkout Cost Ledger:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Creator Checkout Cost Ledger: AI calls & cost**
- **Creator Checkout Cost Ledger:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Creator Checkout Cost Ledger:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
