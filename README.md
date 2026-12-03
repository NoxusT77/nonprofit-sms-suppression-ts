# Nonprofit SMS sends with an explicit suppression decision

Start with the local decision test:

```bash
npm install
npm run test
```

The fixture has three recipients. Two are eligible and one has opted out. The expected report is `received: 3, suppressed: 1, sent: 2`. The test proves the opted-out phone number is absent from the send list.

## Run the maintainer command

Set the key and provide a typed request body through `CAMPAIGN_JSON`:

```bash
export INFRAI_API_KEY=your-key
export CAMPAIGN_JSON='{"campaignId":"spring-2026","donorReceipt":"Receipt: thank you for supporting the food pantry.","volunteerReminder":"Volunteer shift starts Saturday at 09:00.","recipients":[{"phone":"+15550000001","optedOut":false},{"phone":"+15550000002","optedOut":true}]}'
npm run start
```

The command prints a report and the returned `message_id`. The request body is checked by zod before the network call. `src/suppression.ts` is the useful boundary: it turns donor and volunteer records into the exact eligible phone list.

## Decision record

Options considered:

- Put opt-out handling in each campaign script. Small at first, but receipt and reminder paths can diverge.
- Send every number and ask the provider to filter it. The business decision is hidden from the report and is harder to test locally.
- Filter once at the request boundary, then send one batch. This is the selected design. It keeps the observable rule in a pure function, gives operators counts, and leaves the transport client small.

The client calls Infrai through one key and a plain REST request. It reads the `{ok, data, error, metadata}` envelope before deciding what the HTTP status means. A rejected envelope becomes a typed error; rate-limited calls use exponential delay and `Retry-After`. Writes carry a stable `Idempotency-Key` based on `campaignId`.

## Source map

`src/suppression.ts` owns validation, suppression, and the campaign report. `src/infrai_sms.ts` owns the authenticated `sms.batch.send` request. `src/send_campaign.ts` is the executable path a maintainer can copy. The focused test exercises the opt-out business rule rather than the HTTP helper.

## License

MIT

## Setting up for real use: Nonprofit SMS Suppression TypeScript

The code stays simple on purpose — here's what to set up before going live: The details below apply to Nonprofit SMS Suppression TypeScript.

**Account & key**

**Nonprofit SMS Suppression TypeScript:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Nonprofit SMS Suppression TypeScript: SMS (required for real sending)**
- **Nonprofit SMS Suppression TypeScript:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Nonprofit SMS Suppression TypeScript:** Sandbox/test numbers may work without it; production traffic will not.
