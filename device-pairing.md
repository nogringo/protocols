# Device Pairing

This document defines how two devices exchange their npubs, so that each has the npub of the other and is sure of it. Device 1 shows a QR code, and device 2 scans it. Without a camera, the user types the start of the npub of device 1 instead.

What the devices say to each other next is up to the application. They can encrypt it with NIP-44, in either direction.

## Keys

Each device makes a random key pair for the pairing: `sk_1` and `pk_1` for device 1, `sk_2` and `pk_2` for device 2. A new pairing takes new keys, and neither is a key the user already has.

## Short npub

The short npub of device 1 is the first 16 characters of its npub after `npub1`, such as `c6p83tfs3rcc7f2e`. The hello of device 2 carries it in a `d` tag, so device 1 subscribes to it on each of its relays before it shows anything:

```json
{ "kinds": [21271], "#d": ["c6p83tfs3rcc7f2e"] }
```

## QR code

Device 1 shows its npub and its relays, at least one, as a NIP-19 `nprofile` after `nostrdevice:`:

```
nostrdevice:nprofile1qqsvdqnc45cg3uv0y4v57frm2x3l5k9y5z7lqnmuuq5kas86gl4d9rgpz4mhxue69uhhyetvv9ujuerfw36x7tnsw43qz9nhwden5te0wfjkccte9ec8y6tdv9kzumn9wswndjm9
```

## Without a camera

Device 1 also shows its short npub, for the user to type on device 2. Case and spaces do not matter:

```
c6p8 3tfs 3rcc 7f2e
```

A short npub does not hold the relays, so the application sets them, the same on every device. They are among the relays of device 1.

## Hello

Device 2 subscribes to the answer of device 1, on the relays of the QR code, or on those of the application if the user typed the short npub:

```json
{ "kinds": [21271], "#p": ["<pk_2>"] }
```

It then gives its own npub with an empty event, published to the same relays:

```jsonc
{
  "kind": 21271,
  "pubkey": "<pk_2>",
  "created_at": 1798279200,
  "tags": [["d", "c6p83tfs3rcc7f2e"]],
  "content": "",
  "sig": "..."
}
```

Device 1 now has an npub, but anyone who saw the QR code or the short npub could have sent it.

## Answer

Device 1 keeps the npub of the first hello it receives, makes a random code of two digits, from `00` to `99`, and sends it the code, published to each of its relays:

```jsonc
{
  "kind": 21271,
  "pubkey": "<pk_1>",
  "created_at": 1798279201,
  "tags": [["p", "<pk_2>"]],
  "content": "<nip44_encrypt(sk_1, pk_2, \"47\")>",
  "sig": "..."
}
```

If the user typed the short npub, device 2 learns `pk_1` from the author of the answer, whose npub starts with it.

## Check

Device 2 shows the code, and the user types it on device 1.

If device 2 shows no code, device 1 forgets the npub it kept and its own key pair, and shows a new QR code and short npub.

## End

When the user has typed the right code, the devices are paired. Device 1 tells device 2 with an empty event, published to each of its relays:

```jsonc
{
  "kind": 21271,
  "pubkey": "<pk_1>",
  "created_at": 1798279215,
  "tags": [["p", "<pk_2>"]],
  "content": "",
  "sig": "..."
}
```

## Rules

Device 1:

- MUST take only the first hello with a valid signature, and neither use nor answer the others, whoever sent them.
- MUST NOT show the code, as the user could then type it without looking at device 2.
- MUST NOT send anything but the code to `pk_2`, or use anything it receives from it, before the user has typed the code.

Device 2:

- MUST scan the QR code with its camera, from the application, or have the user type the short npub. It MUST NOT take either from a pasted text or a link.
- MUST refuse a short npub that does not have 16 characters, and ignore the answers whose author's npub does not start with it.
- MUST ignore the events that `pk_1` did not sign.
- MUST NOT send anything but the hello to `pk_1` before it has received the end, as device 1 would ignore it.

A device that a relay asks to authenticate (NIP-42) MUST do so with its key pair of the pairing.

## Security

**Device 2 is sure of `pk_1`,** because it comes straight from the screen of device 1, through the camera or the user. A QR code or a short npub that travels any other way could be replaced on the way, by someone who would then sit between the two devices.

**A short npub is enough.** It holds 80 bits of `pk_1`, too many for someone to make another key that starts with them.

**Device 1 is sure of `pk_2`,** because the user read on device 2 a code that only `pk_2` could decrypt. Someone who saw the QR code or the short npub, or a relay, can send a hello first. Device 1 then sends the code to them only, device 2 shows none, and the user has nothing to type.

**Seeing the code is of no use.** Device 1 has kept an npub before it makes the code, and ignores the hellos that come after.

**The QR code and the short npub hold no secret.** A picture of them is of no use once the devices are paired.

**Pairing does not say who owns the other device.** A user can be tricked into scanning the QR code of an attacker. An application MUST ask the user before it sends a secret to the paired device.
