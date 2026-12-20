NIP Report Disputes
======

`draft` `optional`

## Abstract

This NIP defines a [NIP-32](nostr:naddr1qqrxu6ts95enyq3q9vumfllx9yeal9cwrymxcgkpuzf0j5lc8l876a2wpuzdtga5t8usxpqqqpuxz7u53kd) label to dispute a [NIP-56](nostr:naddr1qqrxu6ts956nvq3q9vumfllx9yeal9cwrymxcgkpuzf0j5lc8l876a2wpuzdtga5t8usxpqqqpuxznvpx6f) report, so that clients can show the disagreement next to the report.

## Disputing a report

Anyone can dispute a report, including the reported user, with a `kind:1985` event that labels the `kind:1984` event as `disputed` in the `report-review` namespace. The `content` SHOULD explain why.

```json
{
  "kind": 1985,
  "tags": [
    ["L", "report-review"],
    ["l", "disputed", "report-review"],
    ["e", "<report-id>", "<relay-url>"]
  ],
  "content": "This is a photo of a sculpture, not nudity"
}
```

The event MUST NOT have a `p` tag: in NIP-32 it would label the pubkey itself as disputed, not the report.

The dispute SHOULD be published to the relays where the report was found, so that clients reading the report can find it.

## Client Behavior

1. Clients that show a report SHOULD show its disputes next to it, and MUST NOT hide the report because it is disputed.
2. Clients MUST distinguish a dispute by the reported user, whose pubkey is in the `p` tag of the report, from a dispute by someone else.
3. Clients that act on reports automatically, such as blurring a note, MAY ignore a report disputed by pubkeys the user trusts. A dispute by the reported user MUST NOT be enough: a spammer would dispute every report.

A reporter who accepts a dispute can delete the report with [NIP-09](nostr:naddr1qqrxu6ts95crjq3q9vumfllx9yeal9cwrymxcgkpuzf0j5lc8l876a2wpuzdtga5t8usxpqqqpuxzuy6crd).
