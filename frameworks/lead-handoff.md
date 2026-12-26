# Where did the lead go?

Use a test account and synthetic contact in a sandbox with external sends disabled. Record a test ID and the expected owner. Keep personal data and credentials out of shared notes.

## Before the click

Choose one placement. Write down the audience, offer, campaign code, landing page, and expected follow-up. For a podcast or print placement, test the spoken or printed address. For a banner, video, or newsletter, follow the actual destination link.

## Follow the request

| Check | What should happen | Who can investigate |
| --- | --- | --- |
| Consent | Optional tags respect the test choice. Check acceptance, refusal, and withdrawal separately. | Analytics and engineering |
| Form | The requested offer and source survive redirects. One successful request produces one submission. | Web team |
| Measurement | For browser and server-to-server reporting, use the same event ID for one permitted action. Test both destinations for duplicate counts. | Engineering |
| HubSpot | The workflow keeps the campaign code, contact history, and subscription status. | Marketing operations |
| Salesforce | A rep gets the right lead or contact, campaign, and follow-up task. A repeat request preserves ownership. | Sales operations |
| Email | Preview the series. Check sender authentication, bounces, suppression, and exit rules before a live send. | Email owner |
| Sales | The rep can see what the buyer asked for and record a reason to accept or decline. | Sales lead |

Repeat with an existing contact, a suppressed address, and a duplicate submission. A CRM sync alone should never count as a new buyer request.

## Decide what to change

Record the first mismatch, expected behavior, actual behavior, owner, and retest result. If a request never reaches sales, repair the handoff before judging the audience. If reporting counts it twice, correct the report before changing the bid.

[Check a worked example](https://github.com/silvermanjared-web/growth-architecture-os/blob/main/07-data-dictionaries/lead-and-event-checks.md) · [Return to the playbooks](../README.md)
