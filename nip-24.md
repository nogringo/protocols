NIP-24
======

Extra metadata fields and tags
------------------------------

`draft` `optional`

This NIP keeps track of extra optional fields that can added to events which are not defined anywhere else but have become _de facto_ standards and other minor implementation possibilities that do not deserve their own NIP and do not have a place in other NIPs.

### kind 0

These are extra fields not specified in NIP-01 that may be present in the stringified JSON of metadata events:

  - `display_name`: an alternative, bigger name with richer characters than `name`. `name` should always be set regardless of the presence of `display_name` in the metadata.
  - `website`: a web URL related in any way to the event author.
  - `banner`: an URL to a wide (~1024x768) picture to be optionally displayed in the background of a profile screen. It MAY be described by an `imeta` tag as in [NIP-92](nostr:naddr1qqrxu6ts95unyq3q9vumfllx9yeal9cwrymxcgkpuzf0j5lc8l876a2wpuzdtga5t8usxpqqqpuxzvvsd0y).
  - `bot`: a boolean to clarify that the content is entirely or partially the result of automation, such as with chatbots or newsfeeds.
  - `birthday`: an object representing the author's birth date. The format is { "year": number, "month": number, "day": number }. Each field MAY be omitted.
  - `languages`: an array of strings representing the author's preferred languages (in order of preference), each in the format defined by [IETF BCP 47](https://tools.ietf.org/html/bcp47) (e.g., `["en", "ja"]`, `["es-AR", "en-US"]`). The first element is the primary language.

#### Deprecated fields

These are fields that should be ignored or removed when found in the wild:

  - `displayName`: use `display_name` instead.
  - `username`: use `name` instead.

### kind 3

These are extra fields not specified in NIP-02 that may be present in the stringified JSON of follow events:

#### Deprecated fields

  - `{<relay-url>: {"read": <true|false>, "write": <true|false>}, ...}`: an object of relays used by a user to read/write. [NIP-65](nostr:naddr1qqrxu6ts95mr2q3q9vumfllx9yeal9cwrymxcgkpuzf0j5lc8l876a2wpuzdtga5t8usxpqqqpuxzh6n870) should be used instead.

### tags

These tags may be present in multiple event kinds. Whenever a different meaning is not specified by some more specific NIP, they have the following meanings:

  - `r`: a web URL the event is referring to in some way.
  - `i`: an external id the event is referring to in some way - see [NIP-73](nostr:naddr1qqrxu6ts95mnxq3q9vumfllx9yeal9cwrymxcgkpuzf0j5lc8l876a2wpuzdtga5t8usxpqqqpuxzne34kw).
  - `title`: name of [NIP-51](nostr:naddr1qqrxu6ts956nzq3q9vumfllx9yeal9cwrymxcgkpuzf0j5lc8l876a2wpuzdtga5t8usxpqqqpuxzmrlp0p) sets, [NIP-52](nostr:naddr1qqrxu6ts956nyq3q9vumfllx9yeal9cwrymxcgkpuzf0j5lc8l876a2wpuzdtga5t8usxpqqqpuxzst0zx2) calendar event, [NIP-53](nostr:naddr1qqrxu6ts956nxq3q9vumfllx9yeal9cwrymxcgkpuzf0j5lc8l876a2wpuzdtga5t8usxpqqqpuxzw5crp5) live event or [NIP-99](nostr:naddr1qqrxu6ts95unjq3q9vumfllx9yeal9cwrymxcgkpuzf0j5lc8l876a2wpuzdtga5t8usxpqqqpuxzp2uxhf) listing.
  - `t`: a hashtag. The value MUST be a lowercase string.
