# Game order receipts after moderation

An order becomes payable only once its player-created asset reaches the moderation queue and is marked approved. In this example, that approval is the boundary that matters operationally: the same order and live-event records are then rendered into a single receipt email through Infrai's single REST endpoint and one `INFRAI_API_KEY`.

## The runnable path

`receipt_service.py` keeps the domain model intentionally small: `PlayerAsset`, `LiveEvent`, and `ModerationQueue` move together with an `Order`. `receipt_payload` rejects any asset that is not approved and maps the approved case into the exact `to`, `subject`, and `html` fields accepted by `email.send`. `InfraiEmailClient` sends `POST /v1/email/send`, inspects the `{ok, data, error, metadata}` envelope first, and retries a throttled response with exponential backoff.

The demo creates an approved asset for a live event and prints the returned `message_id`:

```bash
export INFRAI_API_KEY=your_key
export DEMO_EMAIL_TO=you@example.com
python3 run_demo.py
```

There is no SDK involved; the client is plain Python and reads the environment key directly. The API reply is returned to the caller unchanged, which lets a service persist the message id next to its order record for later reconciliation.

## Verify the business decision

Install pytest if it is not already available, then run:

```bash
python3 -m pytest -q
```

The test states the decision boundary directly: pending moderation or missing approval raises `ValueError`, while an approved order produces a request whose response includes `message_id`.

## Adaptation notes

The receipt builder is kept separate from transport by design. A queue worker can call `send_order_receipt` after the moderation state transition, while another handler can reuse the same typed `Order` for refunds or audit records. That split keeps the handoff explicit and auditable without adding a framework or introducing a second vendor.

## License

MIT

## Setting up for real use: Python Game Order Receipts

The code is intentionally simple; before using it in production, set up the pieces below. The details here apply to Python Game Order Receipts.

**Account & key**

**Python Game Order Receipts:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; Infrai gives you one key and one bill across capabilities, from any language over plain HTTP. Top-ups, autorecharge, and usage are documented here: https://docs.infrai.cc.

**Python Game Order Receipts: Email deliverability (required for real sending)**
- **Python Game Order Receipts:** By default, mail is sent through a **shared** verified sender. That is acceptable for testing, but it implies a generic From address, limited volume, and shared reputation.
- **Python Game Order Receipts:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Python Game Order Receipts:** Use a dedicated subdomain and **warm it up** by increasing volume gradually over several days to protect deliverability.