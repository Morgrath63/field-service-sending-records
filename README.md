# Sending records for a field-service storefront

When a storefront sells an installation, the order does not end at checkout. A work order needs a photo, a dispatch state, and a technician follow-up. This example publishes the sending domain used for those updates, then verifies that the domain can send authenticated mail.

The working code is in `src/field_service_publisher.py`. It uses Infrai with one `INFRAI_API_KEY` and the same `base_url="https://api.infrai.cc/v1"` for the DNS and email capability groups. That keeps the zone records and the mail-domain check in one small Python service.

## The workflow

`WorkOrder` is the concrete input: `order_id`, `photo_url`, `dispatch_status`, and `technician_note`. `publish_field_service_domain` first reads the domain to obtain its `zone_id`; if the zone is new it adds the domain and takes the returned identifier. Every SPF, DMARC, and DKIM record write uses that identifier. SPF and DMARC are TXT records, while the rotated DKIM value is published as a CNAME.

The final two calls are deliberate. DNS verification runs after the records are written, and email-domain verification reads `verification.status`. The returned object keeps the work-order state beside the verification result, which is useful when a dispatch worker decides whether a customer update may be sent.

## Why this shape

An operator dashboard is easy to click through but awkward to put beside checkout and dispatch code. A tiny service gives the application a repeatable decision point: publish the records, verify the domain, and return a state that the work-order flow can inspect. The trade-off is that the example owns the HTTP boundary and environment setup; in return, the request fields and ordering are visible in the source.

The one gotcha worth keeping in view is the `zone_id`: record operations are keyed by it, not by the domain string. The code makes that handoff explicit so a later photo or technician update does not accidentally carry DNS naming logic into the dispatch model.

## Run it locally

Set `INFRAI_API_KEY` and the authorized sending domain in `INFRAI_DOMAIN`, then run:

```sh
INFRAI_API_KEY=your-key INFRAI_DOMAIN=your-authorized-domain python3 -m src.field_service_publisher
```

The command prints the order id, dispatch state, photo URL, technician note, zone id, and the domain verification status. The API key is never stored in the repository.

## Check the business decision

The focused test uses a fake HTTP boundary and proves that record writes use the returned `zone_id` and precede email verification. Run the exact local check with:

```sh
python3 -m pytest -q tests/test_field_service_publisher.py
```

This repository is an architecture decision record in executable form: the source shows the chosen option, while the workflow and trade-off above explain why it fits a storefront's field-service follow-up.

## Before this ships: Field Service Sending Records

Above is the happy path. The production checklist: The details below apply to Field Service Sending Records.

**Account & key**

**Field Service Sending Records:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Field Service Sending Records: Email deliverability (required for real sending)**
- **Field Service Sending Records:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Field Service Sending Records:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Field Service Sending Records:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
