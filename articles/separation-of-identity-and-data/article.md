# Separation of Identity and Data

On Nostr, a single key does everything. It signs your profile, your notes and your follows. It also signs every autosaved draft and every change to your app settings.

This model comes from a Nostr that was mostly about publishing notes. In fact, every Nostr app has an identity part and a data part. Social clients such as Jumble, built around public notes, sign an event with your identity key every time you open your notifications, just to record when you last looked. Only you need that event, yet it is published in the clear, signed by the key of your profile. Only the share changes from app to app: a mail client, an ecash wallet or a file drive writes far more for its user than for anyone else.

I think it is time to separate the two: one key for identity, and one or more keys for data.

This article sketches a direction, not a specification. Every solution below is one possibility among others: in the end, whoever implements it decides the protocol.

## The problem with a single key

The first problem is signer fatigue. A signer that asks for confirmation on every event ends up set to accept everything. From then on, it protects nothing.

The more an app writes for its user, the worse it gets. Every visit to the notifications becomes a signing request, which is already poor user experience, and nobody reviews each one. People tick "always allow", and the app gets full power over the identity.

A smart bunker like [Peridot](https://github.com/nogringo/peridot) can soften this, with rules that go down to an event's tags: it can approve the notifications event without asking. But someone has to write those rules, app by app, and they work best for signing. A decryption request carries only a ciphertext and a pubkey. Everything you encrypt for yourself carries your own pubkey, and every gift wrap a random one, so a bunker cannot tell them apart. The permission that lets a mail client read its labels also opens your private messages, your drafts, your private lists and your wallet tokens.

The other problems follow:

- **One leak exposes everything.** A leaked nsec gives away the identity and all the data encrypted with it: messages, private lists, drafts, wallet.
- **No rotation.** The identity is the key. You cannot change keys without losing your identity.
- **Coarse permissions.** An app that only wants to read your drafts uses the same key that signs your profile.
- **A cluttered inbox.** Data stored as gift wraps to yourself arrives alongside private messages. Clients must decrypt everything to sort it, and a push server wakes the phone on every write.

## The proposal

The line between the two keys is who reads the data. What others read stays on the identity. What only you read moves to a data key.

The identity signs everything public: profile, notes, follows, reactions. For the rest of the network, nothing changes. Unlike NIP-26, there is no delegation: only your own apps know your data keys.

The data key signs everything you write for yourself: private lists like mutes and bookmarks, drafts, private settings, the copy of each message you send. In [Nostr Mail](https://openspecs.uid.ovh/spec/npub1kg4sdvz3l4fr99n2jdz2vdxe2mpacva87hkdetv76ywacsfq5leqquw5te/nostr-mail-core), that also covers labels and contacts.

A list that mixes public and private entries can split in two: the public part stays on the identity, the private part moves to the data key. Messages other people send you are a separate question, since their sender chooses which key they are addressed to.

A data key is a full key pair. It can sign its own events, encrypt its own data and authenticate to relays on its own. From the outside, it is a pubkey like any other, with no visible link to your identity.

A good fit for the data is events that look like gift wraps, p-tagged to the data key. They hide the kind, tags and dates of the data, and blend in with other gift wraps. Whether they hold a seal and a rumor is up to each protocol: those exist for deniability, which matters little when you are the only reader.

## How an app finds its data keys

One way: the identity publishes an event encrypted to itself that lists the data keys. An app decrypts it once with the identity. After that, it no longer needs the identity to manage the data.

This event is safer without any nsec in it. Otherwise, any app allowed to decrypt with the identity would get the raw key, and the signer would protect nothing. Each entry can hold a pubkey and, when needed, how to reach the key:

- **NIP-55 (Amber)**: the pubkey is enough. The data key is one more account in the signer, and the app selects it with `current_user` on every request.
- **NIP-07**: same principle, if the extension supports the key selection of [this NIP-07 fork](https://openspecs.uid.ovh/spec/npub1kg4sdvz3l4fr99n2jdz2vdxe2mpacva87hkdetv76ywacsfq5leqquw5te/nip-07): `pubkey` on the event and `current_user` on encryption.
- **NIP-46**: a bunker connection serves a single key. The entry therefore gives the bunker's coordinates (its pubkey and relays), without a secret. The bunker approves this new connection like any other.

The list can hold several keys active at the same time. A retired key can leave the list once a rotation has moved its data to the new key.

Backup stays outside the protocol. Every nsec, data keys included, goes in the password manager. Signers handle daily use, the password manager handles recovery.

## What the split brings

- **Signers that matter again.** The identity signer is left with public events and conversations with others, so it can stay strict. The data signer can approve everything, because a data key cannot speak for you, and one key per scope limits what each app can read.
- **Sharing becomes possible.** Handing over a data key's nsec shares the data it covers, without giving up anything of your identity.
- **A clean inbox.** Marking an email as read in Nostr Mail no longer triggers a notification. The self-copy of NIP-17 private messages can also target the data key, so you stop notifying yourself.
- **Data with no visible owner.** Relays and Blossom servers store events and files signed by a pubkey with no link to your identity.
- **Full management without the identity.** The app can read its data by authenticating (NIP-42) with the data key. It can delete it with a kind 5 signed by that key that targets the gift wrap id. NIP-59 asks relays to delete kind 1059 events whose p-tag matches the key that signs the deletion.

## Rotation without a new protocol

Key rotation has been explored many times on Nostr. Rotating the identity means every client has to follow the change, and an attacker holding a leaked key can announce a rotation of their own. In the end, a rotating identity turns Nostr into a different protocol.

A data key avoids both problems. Nobody but your own apps refers to it, and only the identity can update the list, so a leaked data key cannot announce a rotation. Nostr keeps its simple identity, and the data gets the rotation people wanted.

One way to rotate: create a new key, move all the data to it, update the list, then have the old key send a NIP-62 request to vanish, which also erases the gift wraps p-tagged to it.

## Several keys in parallel

Nothing requires a single data key. Each write can be signed and published twice, under two different keys. If one key is lost or compromised, the other copy remains.

This duplication protects against destruction. With key A, an attacker can delete or overwrite the A copies, but not the B copies. It does not protect against reading: both copies hold the same data, so leaking a single key is enough.

Against reading, the tool is compartmentalization: one key per scope. What I share with someone lives under a key that covers only that. The two approaches combine.

Duplication also works as a detector. If copies A and B diverge, A may be compromised and it is time to rotate. With two keys, the client sees the conflict but cannot settle it; with three, the majority decides.

Finally, it allows rotation without a gap. Two keys are always active, and a rotation replaces the oldest with a new one.

## Limits and costs

- **Interoperability.** An app that does not know the scheme cannot see the data. Yet the cost sits in a single place: finding the list of data keys. The formats themselves do not change.
- **Rotation protects the future, not the past.** Anyone who had the old key and already downloaded the data can still read it. A request to vanish only cleans up what relays still hold: Blossom files need deleting with the old key before it is dropped.
- **Sharing cannot be taken back.** Removing someone's access means rotating, and they keep what they already read.
- **Incoming gift wraps need checking.** Anyone who knows the data pubkey can send it a gift wrap. A client that accepts content not signed by one of the user's data keys, in a seal or in the wrapped event itself, lets anyone inject data.
- **Gift wraps are not replaceable.** Each change to a setting or a list adds a new wrap, and the client deletes the old ones itself, with a kind 5 that targets their wrap ids.
- **False alarms.** A write that succeeds under A and fails under B looks like a malicious overwrite. A client that remembers its failed publications and retries them avoids this.
- **Paid servers.** A relay or Blossom server that filters by pubkey has to accept the data keys too.

## Where to start

Apps where the data part dominates are the natural starting point. Their data is already specific to each app, so they have almost no interoperability to lose. They also produce the most events, and therefore the most fatigue.

The transition needs no breaking change. New apps start directly on data keys. Existing shared formats, like private NIP-51 lists or the NIP-60 wallet, stay on the identity until clients agree on how to find the data keys.

The one thing worth sharing between apps is how to find the data keys. Apps that want to read each other's data will need to agree on that point.

The more Nostr is used to store data, the more it matters that the identity signs only what concerns it.
