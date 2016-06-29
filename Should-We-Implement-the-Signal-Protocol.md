# Motivation

Signal is famously user-friendly and has great legibility as an end-to-end encrypted service. __But__ it uses a server layer to mediate both key negotiation and message dispatch. Where@ has gone to great lengths in its design to avoid having a server to protect against state-level actors whom we assume could either (1) compromise it or (2) compel us to hand over information mantained on it without telling anyone.

The purpose of this page is to collaboratively evaluate the trade-off between (1) usability and impecable security for the *contents* of communications offered by the Signal protocol as implemented by WhisperSystems and (2) the potential exposure of user's metadata that emulating this implementation might ential. In particular we will seek to evaluate whether the very feature that makes Signal so useable (tying users' identities to their phone numbers and basing encrypted messaging off of keys associated with these phone numbers as their unique identifiers) renders it impossible to imagine a server implementation that is truly coercision resistant with respect to an attacker who wishes to construct a social network diagram of where@'s user base.

Since this is not an area Signal has claimed to optimize around, we don't expect the implementation as written to meet all of our needs. But we hope that by diving into it, we can understand a bit more about how it works, and arrive at suitable evaluation criteria for what a modified approach might look like. In particular, we think that investigating the Noise Protocol Framework -- a generalization of some of the core protocols used in Signal (see links below) -- might prove fruitful.


# Signal Overview

## Security/Usability Properties

* __deniability__
  * through use of shared secrets (derrived from ephemeral keys) to authenticate message
  * ie: Alice knows that a message signed by Bob comes from Bob, but cannot prove to an outside observer that it was not written by her and not Bob
* __forward & backward secrecy__
  * through double ratchet algorithm
  * ie: if either Alice or Bob's keys are compromised at any point in time, they cannot be used to decrypt past or future messages, because the encryption scheme changes ("ratchets") with every message
* __asynchronicity__
  * through keyserver with buffer of prekeys
  * ie: Alice leaves 100 copies of *half* of the key material necessary to generate a shared secret with her (called a "pre-key")on the server. Whenever Bob wants to send a message to Alice, he may request a pre-key from the server and use it along with his half of the key material to generate a shared secret to encrypt a message to Alice. Win: Alice doesn't need to be communicating with Bob for him to do this!
* __usability__
  * through eliminating need for key exchange
  * ie: with PGP or other methods, users have to exchange keys beforehand on a safe channel. They don't tend to do this. And so encryption tools tend to not be used. (See "Why Jonny doesn't encrypt")

## Possible Vulnerabilities

* metadata about volume, time, and frequency of communications between users exposed to server (which could be compromised through attack or inspected/altered via state-level coercion)
* messages transported over Google Cloud Messaging or APN (what is "APN" exactly)?

## Questions

__For now:__

* Is it possible to implement a server for the Signal Protocol that is coercion resistant and provides adequate privacy guarantees for metadata?)
* If not, is it possible to augment the Signal Protocol to provide adequate guarantees?
* If not, do the usability wins from using Signal Protocol outweigh the privacy costs?
* A lot of Signal's design considerations favor asynchronous messaging. Where@ doesn't necessarily need this, and in fact might perhaps be better served by a syncronous "fire and forget" model. Could we recover some security guauratnees by relaxing some of the constrains on asyncronicity? Do these constraints serve us?

__For later:__

* If we implement the Signal protocol, what interfaces are we responsible for implementing on the client? The server?
* What "gotchas" should we be aware of when implementing these interfaces?


# How Signal Works (high level)

Alice and Bob wish to exchange secure, private messages via Signal.

First Alice must register with the server. (Let's assume Bob has already registered.) To register, she must: (1) request a verification code from the server, (2) confirm the verification code, (3) publish N "pre-keys" to the server (by convention N=100), (4) discover contacts in her contact list that are already registered with the server.

To send a message to Bob for the first time (or after a disrupted session), Alice must (1) request a pre-key for Bob from the server. Then she (2) uses this pre-key along with her own set of key material to negotiate a shared secret to use to encrypt messages to Bob, and for him to use to decrypt them. That negotiation is complicated, but is roughly akin to a Diffie Helman key exchange (see links below). Finally, she (3) submits the encrypted message to the TextSecure server, which uses Bob's phone number to retrieve a unique identifier with a push-notification service (either GCM or APN -- see links) and relay the message directly to Bob's phone as a push notification.

Every subsequent time that Alice sends a message to or receives a message from Bob, they will agree to a new shared secret to use to encrypt/decrypt subsequent messages. This is accomplished by the "double ratchet" algorithm at the heart of the Signal Protocol (see links for details).

There are a lot of intricate cryptographic operations at play in the message-sending step, but they all happen at the client layer, and so are outside the scope of this analysis, which concerns whether the necessity of a server for key management and message routing is a dealbreaker. As far as we are concerned: a blob of gibberish shows up as a message and the server faithfully relays it to Bob, based on his phone number.

The primary causes for concern are (1) the use of any unique ID for Bob, (2) the fact that this ID is his phone number, and (3) the fact that services like Google Cloud Messenger are used as the transport layer for actually sending the push notifications.

# How Signal Server Works (step-by-step)

The entry point for all of the API calls listed below is [org.whispersystems.textsecuregcm.WhisperServerService](https://github.com/WhisperSystems/TextSecure-Server/blob/master/src/main/java/org/whispersystems/textsecuregcm/WhisperServerService.java). The controllers for the various endpoints can be found at [org.whispersystems.textsecuregcm.controllers](https://github.com/WhisperSystems/TextSecure-Server/tree/master/src/main/java/org/whispersystems/textsecuregcm/controllers). The persistence layer is at [org.whispersystems.textsecuregcm.storage](https://github.com/WhisperSystems/TextSecure-Server/tree/master/src/main/java/org/whispersystems/textsecuregcm/storage)

## Registration

### Verification

Alice requests a verification code from the TextSecureServer with this request:

```
GET /v1/accounts/{transport}/code/{number}
```

* `number` is Alice's "PTSN" (think of it as a global fully-qualified phone number)

Alice confirms her code with this request:

```
PUT /v1/acccounts/code/{verification_code}
Authorization: Basic {basic_auth}
{
  "signalingKey" : "{base64_encoded_52_byte_key}",
  "supportsSms" : false,
  "registrationId" : "{14-bit number}"
}
```

__Definitions:__

* `verification_code` is the code received in the last step
* `basic_auth` are the authorization credentials the client would like to create.
  * These are in the form of `Base64({number}:{password})` where `number` is the client's verified PSTN number and `password` is a randomly generated 16 byte ASCII string
* the rest of the stuff is out of scope for this writeup! ;)

__Observation about phone number persistence:__

Upon requesting a verification code, the user's phone number is stored in plaintext in the `Accounts` store.

Execution path:

* HTTP request handler calls [AccountController#createAccount](https://github.com/WhisperSystems/TextSecure-Server/blob/804d4320d757b8c57ffb1beb1f34328d24af4d0c/src/main/java/org/whispersystems/textsecuregcm/controllers/AccountController.java#L115)
* which calls [PendingAccountsManager#store](https://github.com/WhisperSystems/TextSecure-Server/blob/804d4320d757b8c57ffb1beb1f34328d24af4d0c/src/main/java/org/whispersystems/textsecuregcm/storage/PendingAccountsManager.java#L37) on [line 137](https://github.com/WhisperSystems/TextSecure-Server/blob/804d4320d757b8c57ffb1beb1f34328d24af4d0c/src/main/java/org/whispersystems/textsecuregcm/controllers/AccountController.java#L137)
* which calls [PendingAccounts#insert](https://github.com/WhisperSystems/TextSecure-Server/blob/804d4320d757b8c57ffb1beb1f34328d24af4d0c/src/main/java/org/whispersystems/textsecuregcm/storage/PendingAccounts.java#L27)
* which inserts the original `number` string in the clear into a SQL table

Upon confirming a verification code, the number is cleared from the `PendingAccounts` store and persisted to the `Accounts` store.

Execution path:

* HTTP request handler calls[AccountController#verifyAccount](https://github.com/WhisperSystems/TextSecure-Server/blob/804d4320d757b8c57ffb1beb1f34328d24af4d0c/src/main/java/org/whispersystems/textsecuregcm/controllers/AccountController.java#L154)
* which calls the private method [#createAccount](https://github.com/WhisperSystems/TextSecure-Server/blob/804d4320d757b8c57ffb1beb1f34328d24af4d0c/src/main/java/org/whispersystems/textsecuregcm/controllers/AccountController.java#L313) on [line 179](https://github.com/WhisperSystems/TextSecure-Server/blob/804d4320d757b8c57ffb1beb1f34328d24af4d0c/src/main/java/org/whispersystems/textsecuregcm/controllers/AccountController.java#L179)
* which calls [AccountsManager#create](https://github.com/WhisperSystems/TextSecure-Server/blob/804d4320d757b8c57ffb1beb1f34328d24af4d0c/src/main/java/org/whispersystems/textsecuregcm/storage/AccountsManager.java#L67) on [line 330](https://github.com/WhisperSystems/TextSecure-Server/blob/804d4320d757b8c57ffb1beb1f34328d24af4d0c/src/main/java/org/whispersystems/textsecuregcm/controllers/AccountController.java#L330)
* which calls [Accounts#create](https://github.com/WhisperSystems/TextSecure-Server/blob/804d4320d757b8c57ffb1beb1f34328d24af4d0c/src/main/java/org/whispersystems/textsecuregcm/storage/Accounts.java#L89)
* which calls [Accounts#insertStep](https://github.com/WhisperSystems/TextSecure-Server/blob/804d4320d757b8c57ffb1beb1f34328d24af4d0c/src/main/java/org/whispersystems/textsecuregcm/storage/Accounts.java#L56)
* which inserts the `number` string in the clear into a SQL table

__Questions:__

* Should we be worried about persisting users' phone numbers in plaintext?

On its own, the persistence observed above doesn't seem that damaging (besides providing an attacker who controls the server with evidence of who has used the service). However, since users' phone numbers are (presumably) used below to retrieve pre-keys when other users seek to retrieve pre-keys for them, there appears to be an opening for an attacker who controls the server to connect users' phone numbers to each other.

To wit: if an attacker who controls the server was able to tie Alice's phone number to an IP address (or other identifying characteristics about her request) at the verification step, then later, even though Alice doesn't provide her phone number when retrieving a pre-key for Bob (she only provides Bob's phone number), if any identifying information is present in that request (for example Alice's IP address), then an attacker could infer that Alice is talking to Bob, even if the contents of their communication remain confidential.

Extrapolated over all of Alice's pre-key requests, an attacker could construct a social network diagram connecting Alice to everyone for whom she requests prekeys, likewise for Bob, and so-on for all users of the service. This seems potentially quite troubling given the centrality of social network analysis to the surveilance and repression of social movements.

* Would using Tor buy us any extended guarantees for protection of metadata? For example, by obscuring Alice's IP address when she requests a pre-key for Bob? Would it merit the performance hit?

* Perhaps I'm missing something about the security of the persistence layer? [This is the Database Accessor Object for Accounts](https://github.com/WhisperSystems/TextSecure-Server/blob/804d4320d757b8c57ffb1beb1f34328d24af4d0c/src/main/java/org/whispersystems/textsecuregcm/storage/Accounts.java#L21-L33). It uses [JDBI](http://jdbi.org/), which doesn't seem to provide any special security guarantees (Unlike SQLCipher, for example). We can imagine the DB to be password restricted to an admin account owned by the process running the application, but this hardly seems coercion-resistant, no?

### Registering with APN or GCM

Assuming she wishes to use push notifications as the transport layer for her messages to Bob, Alice registers her id on those services with either:

```
PUT /v1/accounts/apn/
Authorization: Basic {basic_auth}
{
  apnRegistrationId: "{apn_registration_id}"
}
```
or

```
PUT /v1/accounts/gcm/
Authorization: Basic {basic_auth}
{
  gcmRegistrationId: "{gcm_registration_id}"
}
```

__Definitions:__

* `gcm` stands for Google Cloud Messaging, a topic-based push notification service that interoperates with both Android and iOS (see links section)
* `apn` stands for Access Point Name (i think???), an interface between service providers and the internet, responsible for assigning an IP address to which push notifications can be sent (see links section). BUT HOW??? (Not at all clear from either Signal documentation or source code -- which refers to APN as a "fallback")
* `basic_auth` are the credentials created in the first two steps (hash of phone # w/ random #)

__Observations:__



__Questions:__

Need to research this more, but storing a unique identifier for Alice with a Google data store that will be used to route messages to her seems like a potentially quite bad idea? Granted: the messages will only appear to be coming from the Signal server, and not from their original sender, it still seems like an unnecessary expansion of the attack surface... Could we imagine a self-hosted alternative? Could it scale?

Would the original dumb websocket relay server suffice? Perhaps with geographic partitioning? Perhaps we could have one server cluster that handled pre-key registration and one that handled message routing?

## Registering Pre-keys (WIP)

```
PUT /v1/keys/
Authorization: Basic {basic_auth}
{
  lastResortKey : {
                   keyId: 0xFFFFFF
                   publicKey: "{public_key}"
                   identityKey: "{identity_key}"
                  },
   keys: [
         {
          keyId: {key_id},
          publicKey: "{public_key}",
          identityKey: "{identity_key}"
         },
         ...]
}
```
* `public_key` is a randomly generated Curve25519 public key with a leading byte of 0x05 to indicate its type. This is a total of 33 bytes, base64 encoded without padding (no ==).
* `identity_key` is a Curve25519 public key with a leading byte of 0x05 to indicate its type. This is a total of 33 bytes, base64 encoded without padding (no ==). Each client should have a single identity key generated at install time.
* `key_id` each prekey has a unique 24bit identifier. The last resort key is always 0xFFFFFF.

## Finding Contacts (WIP)

```
PUT /v1/directory/tokens
Authorization: Basic {basic_auth}
{
  "contacts": [ "{token}", "{token}", ..., "{token}" ]
}
```

* `token` is `Base64(SHA1(E164number)[0:10])` without Base64 padding.
* `E164number` is another kind of fully-qualified phone number (see links at bottom)

Returns:

```
{
  contacts: [{token="{token}", relay="{relay}", supportsSms="true"},
             {token="{token}"},
             ...,
             {token="tokenN", relay="{relay}"}]
}
```

* `token` is Base64(SHA1(E164number)[0:10]) without Base64 padding.
* `relay` is the name of a federated node which this contact is associated with.
* `supportsSms` indicates that the contact supports the SMS transport.


__Questions:__

* What does the `[0:10]` notation mean?
* What is a "federated node?"
* What is the business logic for retrieving contacts from hashes of phone numbers?

# Sending Messages (WIP)

## Getting a pre-key (WIP)

```
GET /v1/keys/{number}/{device_id}?relay={relay}
Authorization: Basic {basic_auth}
```
* `number` is the number of the recipient.
* `device_id` is the device id of the recipient, or * for all devices.
* `relay` (optional) is the federated relay the recipient is associated with. The relay param should only be included if the destination is at a federated node other than the sender.

Returns:

```
{
  "keys" : [
    {
      "deviceId": {device_id},
      "keyId": {key_id},
      "publicKey": "{public_key}",
      "identityKey": "{public_key}"
    },
    ...
  ]
}
```

__Observations:__

* This endpoint consumes a sender (Alice)'s authorization token and a target recipient (Bob)'s phone number (in PTSN format). Given that Alice's authorization token will be constant across every request, an attacker controlling the server could observe all contacts for whome Alice requests pre-keys, thus constructing a graph of her social network, and, by extension a social network graph of all of Alice's users.

* To my (Austin's) understanding, this endpoint is only used to initiate key material for a messaging session between Alice and Bob, and not to generate keys for each message within an established session. If that understanding is correct, the endpoint would only ever be used the first time Alice talks to Bob, or when she wishes to talk to  him again after losing a connection. As such, an attacker controlling the server could not gain information as to the volume and frequency of contacts between various users by observing this endpoint.

* All of the observervations above assume an attacker controlling the server. If we assume an observer actively observing traffic, but without access to the server, this endpoint appears to adequately protect metadata, assuming the HTTP transport layer uses a TLS connection properly secured with HTTP public key pinning.

* Out of scope for this analysis, but for the curious (like me!(Austin)) the execution flow for retrieving pre-keys (assuming no "federated client manager" -- what is that?) is as follows:
  * API endpoint triggered with call to `KeysControllerV1#getDeviceKey` (KeysControllerV1 line 81)
  * registerd pre-keys for Bob retrieved with call to `KeysController#getLocalKeys` (KeysControllerV1 line 96). this method does a LOT of stuff, including:
    * __Bob's phone number is used to retrieve his Account record from the DB__ with a call to `AccountsManager#get` (KeysController line 74)
      * Bob's `Account` record has fields for `devices` (a `HashSet<Device>`), `identityKey` (a `String`), and `authenticatedDevice` (a `Device`)
      * The `Device` object has a TON of fields, including `gcmId`, `apnId`, `regisrationId`, etc... Ie: all the identifying information necessary to identify Bob's physical device and contact it through service providers is stored in this `Device` object (see `textsecuregcm.util.Util.Device` for more details)
    * Bob's registered prekeys are retrieved with a call to `Keys#get` using either his phone number (if all devices requested in API call) or his phone number and device id (if a device specified in API call) -- (KeysController line 82 or 95 depending if all devices or specific device requested, respectively)
      * both calls return an `Optional<List<KeyRecord>>`
      * `KeyRecord` is an object with String and long fields for `id`, `number`, `deviceId`, `keyId` and `publicKey` (a superset of the fields that will be returned by the ultimate HTTP response)
      * :. depending on whether the request specified all or one device, a list of many`KeyRecord` objects will be returned (or null, if none present)
      * finally: prekeys are wrapped in a `TargetKeys` object with `Account` and `Optional<List<KeyRecord>>>` fields and returned (line 83 or line 96)
  *

__Questions:__

* Is it concerning that given any user's phone number and control of the server, I can retrieve all of the information necessary to identify them in Google Cloud Services by retrieving the `Device` object associated with their `Account`?



## Submitting A Message (WIP)

```
PUT /v1/messages/{destination_number}
Authorization Basic {basic_auth}
{
  relay: "{relay}",
  messages: [{
               type: {type},
               destinationDeviceId: {destination_device_id},
               destinationRegistrationId: {destination_registration_id},
               body: "{base64_encoded_message_body}", // Encrypted PushMessageContent
               timestamp: "{time_sent_millis_since_epoc}"
              },
             ...,
             ]
}
```

* `destination_number` is the PSTN number of the message recipient.
* `relay` (optional) is the relay the message recipient is registered with.
* `type` is the type of message. Supported types are enumerated below.
* `destination`_device_id is the target device the message corresponds to for the destination_number.
* `body` is the Base64 encoded (without padding) and encrypted PushMessageContent (above).
* `timestamp_sent_millis_since_epoch` is the timestamp of the message in millis since the epoch.


## Double Ratchet (WIP)

_(AG NOTE: This happens completely on the client, but is at worth at least glossing here, as the guarantees of forward secrecy, deniability, etc... are one of the main reasons why the Signal protocol is so attractive...)_


# Random Notes...

* What is the difference btw/ `libsignal-protocol` and `libsignal-service`?
* How does client refresh list of prekeys?
* How do I import all the dependencies into a Maven project in IntelliJ? :P

* Assuming compromised server:
  * can record of communication between Alice and Bob be reconstructed from info transmitted to server?
  * if I can infer Alice is sending these requests b/c of IP address
  * and I can discover Bob's phone number by inspecting memory or logs of server
  * THEN: can i construct a history of contact between Alice and Bob, even if I can't inspect its contacts?

# Links

## Signal Protocol documentation

* [Specification for double ratchet algo](https://github.com/trevp/double_ratchet/wiki)
* [Blog on double ratchet algo](https://www.whispersystems.org/blog/advanced-ratcheting/)
* [Blog on simplified deniability](https://www.whispersystems.org/blog/simplifying-otr-deniability/)
* [Blog on async forward secrecy](https://whispersystems.org/blog/asynchronous-security/)
* [Blog on group messaging](https://www.whispersystems.org/blog/private-groups/)

## Signal Server Code

* [TextSecureServer](https://github.com/WhisperSystems/TextSecure-Server)
* [TextSecureSever API](https://github.com/WhisperSystems/TextSecure-Server/wiki/API-Protocol)
* [Async Google Cloud Message Sender](https://github.com/WhisperSystems/gcm-sender-async)
* [PushServer](https://github.com/WhisperSystems/PushServer)

## Signal Client Code

* [Signal for Android](https://github.com/WhisperSystems/Signal-Android)
* [Signal Protocol Library for Java](https://github.com/WhisperSystems/libsignal-protocol-java)
* [Signal Protocol Service for Android](https://github.com/WhisperSystems/libsignal-service-java)

## Telephone Number Standards

* [E164 Number](https://en.wikipedia.org/wiki/E.164)
* [PTSN number](https://en.wikipedia.org/wiki/Public_switched_telephone_network)

## Transport Layer Specifications

* [Protocol Buffers](https://developers.google.com/protocol-buffers/)
* [Google Cloud Messaging](https://developers.google.com/cloud-messaging/)
* [Access Point Name](https://en.wikipedia.org/wiki/Access_Point_Name)

## Relevant Concepts from Crypto

* [Diffie Helman Key Exchange](https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange)
* [Method Authentication Code](https://en.wikipedia.org/wiki/Message_authentication_code)
* [Key Derivation Function](https://en.wikipedia.org/wiki/Key_derivation_function)

## General Crypto Resources

* [Dan Boneh's Coursera Crypto Course](https://www.coursera.org/learn/crypto/)
* [Noise Protocol Framework](http://noiseprotocol.org/noise.html)
  (^-- made by Trevor Perrin, who designed Signal's double-ratchet algorithm)
