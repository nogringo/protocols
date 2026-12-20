NIP Promotion Labels
======

`draft` `optional`

## Abstract

This NIP defines a [NIP-32](nostr:naddr1qqrxu6ts95enyq3q9vumfllx9yeal9cwrymxcgkpuzf0j5lc8l876a2wpuzdtga5t8usxpqqqpuxz7u53kd) vocabulary to disclose that an event is promotional, either by its author or by someone else.

## Labels

The namespace is `promotion`. It has two labels:

- `paid`: the author receives money or any other benefit for the promotion. This includes sponsorships, free products and affiliate links.
- `self`: the author promotes their own product, service or project.

## Disclosure by the author

The author adds the label to the event itself. Since many clients will not display it, the author SHOULD also disclose a paid promotion in the content.

```json
{
  "kind": 1,
  "tags": [
    ["L", "promotion"],
    ["l", "paid", "promotion"]
  ],
  "content": "Sponsored by Acme: I have been using their hardware wallet for a month..."
}
```

## Labeling someone else's event

Anyone can report an undisclosed promotion with a `kind:1985` event.

```json
{
  "kind": 1985,
  "tags": [
    ["L", "promotion"],
    ["l", "paid", "promotion"],
    ["e", "<event-id>", "<relay-url>"]
  ],
  "content": "The link is an affiliate link"
}
```

## Client Behavior

1. Clients SHOULD show a label next to a disclosed event, and SHOULD NOT hide it by default: hiding would punish the authors who disclose.
2. Clients MAY show labels published by pubkeys the user follows, and MUST distinguish them from a disclosure by the author.
3. Clients MUST NOT present an unlabeled event as free of promotion.
