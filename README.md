![Where did the lead go?](assets/cover.svg)

# Marketing ops playbooks

A paid campaign can report a conversion while sales has no one to call. I start with a test submission, follow it through the CRM, and find the first point where the records disagree.

**[Run the lead handoff checklist](frameworks/lead-handoff.md)** to check consent, campaign codes, HubSpot, Salesforce, and email follow-up. This is a manual review that works alongside the scripts below.

## Check a campaign link

~~~bash
python3 skills/utm-taxonomy-validator/validate.py --url "https://example.com/?utm_source=google&utm_medium=cpc&utm_campaign=brand-search"
~~~

A valid URL is the first check. Make sure the same source and campaign reach the sales record.

## Checks and planning tools

| What to inspect | Where to start |
| --- | --- |
| Source, medium, and campaign names | [UTM validator](skills/utm-taxonomy-validator/) |
| Conversion stages across sources | [Funnel validator](skills/funnel-data-validator/) |
| Missing values, duplicates, and unusual changes | [Data quality checks](skills/data-sanity-checker/) |
| Search queries that waste spend | [Negative keywords](skills/negative-keyword-builder/) |
| Changes in reported performance | [Media diagnostics](skills/performance-media-diagnostics/) |
| A landing page hypothesis | [Conversion test plan](frameworks/cro-test-planning.md) |
| Customer value and acquisition cost | [Unit economics](frameworks/ltv-cac-audit.md) |
| Alternatives a buyer might choose | [Competitive analysis](frameworks/competitive-analysis.md) |
| What should change in the next brief | [Growth planning cycle](frameworks/full-cycle-growth-loop.md) |

[Learning brief](templates/full-cycle-learning-brief.md) · [Example output](examples/example-output.md) · [Worked media renewal](https://github.com/silvermanjared-web/growth-architecture-os/blob/main/scenarios/publisher-renewal.md)

[Growth Architecture OS](https://github.com/silvermanjared-web/growth-architecture-os) · [Jared Silverman](https://github.com/silvermanjared-web) · [Repository relationships](FEDERATION.md) · [Security](SECURITY.md) · [Usage terms](USAGE.md)
