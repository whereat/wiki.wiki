# Table of Contents

* [Motivation](#motivation)
* [Findings](#findings)
* [Hypothesis](#hypothesis)
* [Signal Overview](#signal-overview)
  * [Security/Usability Properties](#securityusability-properties)
  * [Possible Vulnerabilities](#possible-vulnerabilities)
  * [Questions](#questions)
* [Server Mechanics (Summary)](#server-mechanics-summary)
* [Server Mechanics (Analysis)](#server-mechanics-analysis)
  * [Registration](#registration)
    * [Verification](#verification)
    * [Registering for Push Notifications](#registering-for-push-notifications)
    * [Publishing Prekeys](#publishing-prekeys)
    * [Finding Contacts](#finding-contacts)
  * [Sending Messages](#sending-messages)
    * [Getting a Pre-key](#getting-a-prekey)
    * [Routing a Message](#routing-a-message)
    * [Negotiating New Keys](#negotiating-new-keys)
  * [Random Questions](#random-questions)
* [Links](#links)

# Motivation

Signal is [famously](http://www.wired.com/2016/04/forget-apple-vs-fbi-whatsapp-just-switched-encryption-billion-people/) user-friendly and has great legibility as an end-to-end encrypted service. __But__ it uses a server layer to mediate both key negotiation and message dispatch. Where@ has gone to great lengths in its [threat-modeling](https://whereat.io/2016/06/29/threat-model-highlights/) and [design](https://docs.google.com/presentation/d/1BBFCQA0FindJi6jEsZVZ9wqFahufrhBZNVGhG1TjRPM/edit?usp=sharing) to avoid having a server to protect against state-level actors whom we assume could either (1) compromise it or (2) compel us to [hand over](https://en.wikipedia.org/wiki/National_security_letter) information mantained on it without telling anyone.

The purpose of this page is to collaboratively evaluate the trade-off between (1) usability and impecable security for the *contents* of communications offered by the Signal protocol as implemented by WhisperSystems and (2) the potential exposure of user's metadata that emulating this implementation might entail. In particular we will seek to evaluate whether the very feature that makes Signal so useable (tying users' identities to their phone numbers and basing encrypted messaging off of keys associated with these phone numbers as their unique identifiers) renders it impossible to imagine a server implementation that is truly coercision resistant with respect to an attacker who wishes to construct a social network diagram of where@'s user base.

Since this is not an area Signal has claimed to optimize around, we don't expect the implementation as written to meet all of our needs. But we hope that by diving into it, we can understand a bit more about how it works, and arrive at suitable evaluation criteria for what a modified approach might look like. In particular, we think that investigating the Noise Protocol Framework -- a generalization of some of the core protocols used in Signal (see links below) -- might prove fruitful.

# Findings

A high-level analysis of WhisperSystems's published implementation of the server side of the Signal protocol and its API contract, it appears that the published implementation:

* stores all users' phone numbers in plaintext in a SQL database
* stores and retrieves all data necessary to generate prekeys and route messages through queries that utilize a user's phone number as a unique identifier
* uses the same authentication token for a given user on every request
* originally submits a users' authentication token in the body of a request whose paramaters include the users' phone number
* subsequently submits a user (Alice)'s authentication token in the body of a request whose paramaters include the phone number of another user (Bob) whenever:
  * Alice seeks to establish an encrypted messaging session with Bob
  * Alice transmits an encrypted message to Bob

If the above observations are correct, then we may safely conclude that an attacker controlling the server could produce:

* a list of the phone numbers of all people using Signal
* a list of the time at which all users sent messages to all other users (along with the phone numbers of each user sending or receiving each message)
* a social network diagram of users messaging each other through signal (weighted, e.g., by frequency of communication between each node)

This would seem to leave us with the questions:

* Is another implementation possible that shields users' metadata? Does one already exist?
* If "no," is the huge gain in usability and confidentiality guarantees that would come from implementing the Signal protocol worth sacrificing an architecture that is coercion-resistant to the level of metadata?
* How is the balance of this trade-off affected by the specificity of our use case? (Ie: realtime communication data being transmmitted during protests and other high-risk situations)

# Hypothesis

It might be possible to salvage confidentiality of metadata about time and frequency of messages passing between users (while still exposing meta-data about who is friends with who) by decoupling the function of providing pre-keys from routing messages -- namely: if the pre-key provision continued to function as written, but we substituted another transport layer for actually passing the messages.

For example: if we substitued a pure relay server that transmits all messages from all users to all other users within a coarse geographic region, and allows all users to try to verify/decrypt every message they see (most of which attempts will fail), then (assuming we could overcome performance hit from attempting to verify/decrypt every message), we could presumably still leverage Signal's protections of message contents of messages, while providing (at least slightly) enhanced protections of their metadata.

Yes? No? Other good plans?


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

* metadata about volume, time, and frequency of communications between users exposed to server; server could be compromised through attack or inspected/altered via state-level coercion (ie: National Security Letter backed by gag order, etc...)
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


# Server Mechanics (Summary)

Alice and Bob wish to exchange secure, private messages via Signal.

First Alice must register with the server. (Let's assume Bob has already registered.) To register, she must: (1) request a verification code from the server, (2) confirm the verification code, (3) publish N "pre-keys" to the server (by convention N=100), (4) discover contacts in her contact list that are already registered with the server.

To send a message to Bob for the first time (or after a disrupted session), Alice must (1) request a pre-key for Bob from the server. Then she (2) uses this pre-key along with her own set of key material to negotiate a shared secret to use to encrypt messages to Bob and for him to use to decrypt them. That negotiation is complicated, but is roughly akin to a Diffie Helman key exchange (see links below). Finally, she (3) submits the encrypted message to the TextSecure server, which uses Bob's phone number to retrieve a unique identifier with a push-notification service (either GCM or APN -- see links) and relay the encrypted message directly to Bob's phone as a push notification. Note: at no point during its transit between Alice's phone and Bob's phone are the contents of their communication visible in unencrypted format. This is what is meant by "end-to-end" encryption

Every subsequent time that Alice sends a message to or receives a message from Bob, they will agree to a new shared secret to use to encrypt/decrypt subsequent messages. This is accomplished by the "double ratchet" algorithm at the heart of the Signal Protocol (see links for details). The public parts of this negotiation are transmitted over the Signal server, but the private key materials necessary to continue it are stored securely (we hope!) on Alice and Bob's phones. Part of Signal's strong security guarantees are that none of the private key material necessary to either (1) decrypt/encrypt messages or (2) negotiate the next private key can be inferred from inspecting messages in transit.

Thus, while there are a lot of intricate cryptographic operations at play in the message-sending step(s), they are centered at the client layer, and so are outside the scope of this analysis, which concerns whether the necessity of a server for key management and message routing is a dealbreaker. As far as we are concerned: a blob of gibberish shows up as a message and the server faithfully relays it to Bob. We trust that Signal's confidentiality guarantees for the contents of this message hold. Again, our primary cause for concern her is not the *content* of messages between Alice and Bob, but rather the record that may be observed or inferred about the time, frequency, and volume of their those messages.

# Server Mechanics (analysis)

## Links to Source Code

All of the code analyzed below was found at the [WhisperSystems/TextSecure-Server](https://github.com/WhisperSystems/TextSecure-Server) github repo, master branch, commit 48888be, accessed on 06-29-2016.

Starting from the path `org.openwhsipersystems`:

* The entry point for all of the API calls listed below is: [textsecuregcm.WhisperServerService](https://github.com/WhisperSystems/TextSecure-Server/blob/master/src/main/java/org/whispersystems/textsecuregcm/WhisperServerService.java).
* The controllers for the various endpoints can be found at [textsecuregcm.controllers](https://github.com/WhisperSystems/TextSecure-Server/tree/master/src/main/java/org/whispersystems/textsecuregcm/controllers).
* The persistence layer is at [textsecuregcm.storage](https://github.com/WhisperSystems/TextSecure-Server/tree/master/src/main/java/org/whispersystems/textsecuregcm/storage)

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

#### Definitions:

* `verification_code` is the code received in the last step
* `basic_auth` are the authorization credentials the client would like to create.
  * These are in the form of `Base64({number}:{password})` where `number` is the client's verified PSTN number and `password` is a randomly generated 16 byte ASCII string
* the rest of the stuff is out of scope for this writeup! ;)

#### Observations:

* Upon requesting a verification code, the user's phone number is stored in plaintext in the `PendingAccounts` table of a SQL DB
* Upon confirming a verification code, the number is cleared from the `PendingAccounts` table and persisted to the `Accounts` table (again in plaintext)

#### Questions:

__(1) Should we be worried about persisting users' phone numbers in plaintext?__

On its own, the persistence observed above doesn't seem that damaging (besides providing an attacker who controls the server with evidence of who has used the service). However, since users' phone numbers are (presumably) used below to retrieve pre-keys when other users seek to retrieve pre-keys for them, there appears to be an opening for an attacker who controls the server to connect users' phone numbers to each other.

To wit: if an attacker who controls the server was able to tie Alice's phone number to an IP address (or other identifying characteristics about her request) at the verification step, then later, even though Alice doesn't provide her phone number when retrieving a pre-key for Bob (she only provides Bob's phone number), if any identifying information is present in that request (for example Alice's IP address, or the authentication token she creates in the registratino step), then an attacker could infer that Alice is talking to Bob, even if the contents of their communication remain confidential.

Extrapolated over all of Alice's pre-key requests, an attacker could construct a social network diagram connecting Alice to everyone for whom she requests prekeys, likewise for Bob, and so-on for all users of the service. This seems potentially quite troubling given the centrality of social network analysis to the surveilance and repression of social movements.

__(2) Would using Tor buy us any extended guarantees for protection of metadata?__

For example, by obscuring Alice's IP address when she requests a pre-key for Bob? Would it merit the performance hit?

__(3) Perhaps I'm missing something about the security of the persistence layer?__

[This is the Database Accessor Object for Accounts](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/storage/Accounts.java#L21-L33). It uses [JDBI](http://jdbi.org/), which doesn't seem to provide any special security guarantees (Unlike SQLCipher, for example). We can imagine the DB to be password restricted to an admin account owned by the process running the application, but this hardly seems coercion-resistant, no?


#### Execution paths:

For `PendingAccounts` DB write:

* HTTP request handler calls [AccountController#createAccount](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/controllers/AccountController.java#L115)
* which calls [PendingAccountsManager#store](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/storage/PendingAccountsManager.java#L37) on [line 137](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/controllers/AccountController.java#L137)
* which calls [PendingAccounts#insert](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/storage/PendingAccounts.java#L27)
* which inserts the original `number` string in the clear into a SQL table

For `Accounts` DB write:

* HTTP request handler calls[AccountController#verifyAccount](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/controllers/AccountController.java#L154)
* which calls the private method [#createAccount](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/controllers/AccountController.java#L313) on [line 179](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/controllers/AccountController.java#L179)
* which calls [AccountsManager#create](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/storage/AccountsManager.java#L67) on [line 330](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/controllers/AccountController.java#L330)
* which calls [Accounts#create](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/storage/Accounts.java#L89)
* which calls [Accounts#insertStep](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/storage/Accounts.java#L56)
* which inserts the `number` string in the clear into a SQL table


### Registering for Push Notifications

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

#### Definitions:

* `gcm` stands for Google Cloud Messaging, a topic-based push notification service that interoperates with both Android and iOS (see links section)
* `apn` stands for Access Point Name (i think???), an interface between service providers and the internet, responsible for assigning an IP address to which push notifications can be sent (see links section). BUT HOW??? (Not at all clear from either Signal documentation or source code -- which refers to APN as a "fallback")
* `basic_auth` are the credentials created in the first two steps (hash of phone # w/ random #)

#### Observations:

* the logic for hanlding these registrations is pretty simple, a string ID is read from the body of the `PUT` request and written to the `Device` record associated with the `Account` record ID'ed by the authorization token
* :. actual generation of the ID and registration of the ID with the appropriate transport provider appear to be relagated to the client (ie: phone)

#### Questions:

* how does GCM/APN id generation and registration work?
* (later) in message transmission phase:
  * are these id's exposed to active or passive observers?
  * what would an attacker have to compromise in order to correlate messages published for these id's to consume with the HTTP request that published them?


### Publishing Pre-keys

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

Returns 200 if registration worked, error codes otherwise;

### Definitions

* `public_key` is a randomly generated Curve25519 public key with a leading byte of 0x05 to indicate its type. This is a total of 33 bytes, base64 encoded without padding (no ==).
* `identity_key` is a Curve25519 public key with a leading byte of 0x05 to indicate its type. This is a total of 33 bytes, base64 encoded without padding (no ==). Each client should have a single identity key generated at install time.
* `key_id` each prekey has a unique 24bit identifier. The last resort key is always 0xFFFFFF.

### Observations

* Alice generates 100 prekeys, then submits them to the server, which stores them in a SQL database, where they are retrievable by her phone number by Bob or other users who want to message her
* The `lastResortKey` is used to generate a baseline identity for the series of prekeys that Alice will generate (TODO: improve upon this hand-wave!)

### Questions

* How exactly are the pre-keys generated on the client?
* What is the difference between the `publicKey` and `identityKey` fields?
* What is the precise purpose of a `lastResortKey`?

### Execution Path

* `KeysControllerV1#setkeys` calls `Keys#store` which performs a batch SQL insert of all the prekeys submitted to the server for a given account
* subsequent calls to `Keys#get` retrieve prekeys from the DB using a user's phone number as the lookup key


### Finding Contacts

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

#### Observations

_[TODO]_

#### Questions:

* What does the `[0:10]` notation mean?
* What is a "federated node?"
* What is the business logic for hashing phone numbers, then retrieving account records from hashes of phone numbers?

#### Execution Path

_[TODO]_

## Sending Messages

### Getting a Pre-key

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

#### Observations:

* This endpoint consumes a sender (Alice)'s authorization token and a target recipient (Bob)'s phone number (in PTSN format). Given that Alice's authorization token will be constant across every request, an attacker controlling the server could observe all contacts for whome Alice requests pre-keys, thus constructing a graph of her social network, and, by extension a social network graph of all of all users connecting to the server.

* To my (Austin's) understanding, this endpoint is only used to initiate key material for a messaging session between Alice and Bob, and not to generate keys for each message within an established session. If that understanding is correct, the endpoint would only ever be used the first time Alice talks to Bob, or when she wishes to talk to him again after a disrupted session. As such, an attacker controlling the server could not gain information as to the volume and frequency of contacts between various users by observing traffic at this endpoint.

* All of the observervations above assume an attacker controlling the server. If we assume an observer actively observing traffic on the wire, but without access to the server, this endpoint appears to adequately protect metadata, assuming the HTTP transport layer uses a TLS connection properly secured with HTTP public key pinning.

#### Questions

* Is the assertion that an attacker controlling the server could reconstruct a social network graph of all users contacting the server correct? If so, how worried should we be about that?
* Is it concerning that given any user's phone number and control of the server, I can retrieve all of the information necessary to identify them in Google Cloud Services by retrieving the `Device` object associated with their `Account` record?
* What is a `FederatedClientManager` and how does it store and retreive keys? (KeysControllerV1 line  93)?

#### Execution Path:

Likely of scope for this analysis, but for the curious (like me, Austin!) the execution flow for retrieving pre-keys (assuming no "federated client manager" -- what is that?) is as follows:

* API endpoint is triggered with call to `KeysControllerV1#getDeviceKey` (KeysControllerV1 [line 81](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/controllers/KeysControllerV1.java#L81))
* registerd pre-keys for Bob are retrieved with call to `KeysController#getLocalKeys` (KeysControllerV1 line 96). this method does a LOT of stuff, including:
  * __Bob's phone number is used to retrieve his Account record from the DB__ with a call to `AccountsManager#get` (KeysController [line 74](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/controllers/KeysController.java#L74))
    * Bob's `Account` record has fields for `devices` (a `HashSet<Device>`), `identityKey` (a `String`), and `authenticatedDevice` (a `Device`)
    * The `Device` object has a TON of fields, including `gcmId`, `apnId`, `regisrationId`, etc... Ie: all the identifying information necessary to identify Bob's physical device and contact it through service providers is stored in this `Device` object (see [textsecuregcm.storage.Device](https://github.com/WhisperSystems/TextSecure-Server/blob/48888be408c9fe5932051fa94a457ec61c7b13f9/src/main/java/org/whispersystems/textsecuregcm/storage/Device.java) for more details)
  * Bob's registered prekeys are retrieved with a call to `Keys#get` using either his phone number (if all devices requested in API call) or his phone number and device id (if a device specified in API call) -- (KeysController line 82 or 95 depending if all devices or specific device requested, respectively)
    * both calls return an `Optional<List<KeyRecord>>`
    * `KeyRecord` is an object with String and long fields for `id`, `number`, `deviceId`, `keyId` and `publicKey` (a superset of the fields that will be returned by the ultimate HTTP response)
    * :. depending on whether the request specified all or one device, a list of many`KeyRecord` objects will be returned (or null, if none present)
    * finally: prekeys are wrapped in a `TargetKeys` object with `Account` and `Optional<List<KeyRecord>>>` fields and returned (KeysController line 83 or line 96)
* The server a response containing a serialized list of prekeys for all of Bob's active devices -- but only active his active devices (KeyControllerV1 lines 102 - 115)
  * a prekey is represented as a `PreKeyV1` object with `deviceId`, `keyId`, `publicKey`, `identityKey`, and `registrationId` fields (see storage.PreKeyV1)


### Routing A Message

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

Returns 200 if OK, various error messages if not.

#### Definitions

* `destination_number` is the PSTN number of the message recipient.
* `relay` (optional) is the relay the message recipient is registered with.
* `type` is the type of message. Supported types are enumerated below.
* `destination`_device_id is the target device the message corresponds to for the destination_number.
* `body` is the Base64 encoded (without padding) and encrypted PushMessageContent (above).
* `timestamp_sent_millis_since_epoch` is the timestamp of the message in millis since the epoch.

#### Observations

* Every request Alice makes to this endpoint will contain both (1) a phone number to which she wishes to send a message and (2) the same authentication token she submitted in the first step of registration (with which she also submitted her phonenumber in plaintext). Thus...
  * Assuming an attacker gains control of the server before Alice registers, then:
    * they would posses a record of the time, frequency, and volume of messages sent between Alice and Bob -- identified by their phone numbers
  * Assuming (1) an attacker gains control of the server after Alice registers, and (2) the attacker has the ability to infer Alice's identity from her IP address, then:
     * the attacker could reconstruct a record of the time, frequency, and volume of messages sent between Alice and Bob (by correlating Alice's IP address with her authentication token)

* The message is passed through a complex set of branching methods (see below) that ultimately either:
  * delegate message sending to a "federated client" OR:
  * publish the message to a Redis store, which is subscribed to by either:
    * a direct websocket connection with a phone
    * a GCM client
    * an APN client
  * verify the message was retrieved from the Reids store and if not, relay it to another server that can send either GCM or APN push notifications directly to phones

#### Questions

* What exactly is a "federated client"? Where can I find one? How can I make one? ;)
* How exactly is routing handled via the Redis layer(s) and direct push notification layers? Is any identifying information exposed on the Redis server? (Reduces to what the format is )

* How exactly does `PubSubManager#publish` (called by WebSocket#sendMessage -- line 77 -- responsible for publishing messages to a Redis store) determine whether `WebSocketSender#sendMessage` will return a success or failure value? (which in turn determines whether or not GCM or APN push notifications will be sent)?

* What is the difference between a GCM/APN message transmitted via Redis, and one transmitted via a notification?
* What is the transport layer for transmitting a push notification?
* What is the difference between a "local message" and a "relay message", ie: between calls `sendLocalMessage` (line 108 and `sendRelayMessage` (line 109)?


#### Execution Path

* __Big branch__ happens at `MessageController:108-109`
  * If message requests have a `relay` field, `sendRelayMessage` (line 224) is called and:
    * the serialized messages are relayed to a `FederatedClient` over a websocket connection (see `textsecuregcm.federation.FederatedClient`)
    * the federated client presumably handles the rest of the message transmission
    * which begs the question(s):
      * what exactly is a federated client and how do they register with the server?
      * how do federated clients handle message routing??
  * If messages don't have a `relay` specified, `sendLocalMessage` (line 165) is called and:
    * retrieves a list of messages queued to be sent to the given recipeient from a SQL DB
    * the server performs basic validation on the JSON fields the request to make sure the message recipient (`destination`) is properly specified (lines 176-177)
    * the server sends a message to every device registered for the recipient (line 183) by call to overloaded `sendLocalMessage` (line 188), which:
      * formats a message in a byte-array-level `Envelop` protocol (extending Google's `protobuf.GeneratedMessage` class -- see links for description of protobuf library)
      * delegates sending of the message to a `PushSender` object (see `textsecuregcm.push.PushSender`)
      * `PushSender#sendMessage` delegates to calls to `PushSender#sendSyncronousMessage` that are either executed immediately or queued to be run later (lines 78-87)
      * `#sendSyncronousMessage` delegates to `#sendGcmMessage`, `#sendApnMessage`, or `#sendWebSocketMessage` (with the latter only being called if the `Device.fetchesMessages` field is set to true) (line )
        * each of these 3 methods in turn delegates to `WebSocket#sendMessage` (with a different enumerable value for the `WebSocketSender.Type` passed as the fourth argument)
        * the first 2 methods will wait (and block?!) to see if the message was succesfully delivered and if not, send (or schedule) a push notification (either GCM or "APN fallback"(??)) with calls to `PushServiceClient#send`(lines 122, 153)
          * `PushServiceClient#send` delegates to `PushServiceClient#sendPush` which actually sends the message to a server whose host and port are specified in the config
        * `WebSocket#sendMessage` publishes the message to a redis store via a series of deeply nested calls that start with `PubSubManager#publish` (line 77) and eventually actually publish something to Redis in `redis.clients.jedis.Connection#sendCommand`
        * then we make some confusing calls to `com.codehale.Metrics.Meter#mark` before either returning a successful delivery status or alerting that we've queued the message delivery
    * -->> I SMELL A RABBIT HOLE!!! Clearly the message transport layer is complicated and fascinating! We can dig back in further if we choose to implement the protocol, but for now, I (AG) hereby declare it more or less out of scope for the purposes of this analysis!


### Negotiating New Keys

The "double ratchet" algorithm through which Alice and Bob negotiate encryption keys for their series of messages is the (by now famous) heart of the Signal protocol. Full analysis of the Double Ratchet algorithm and how to implement it is out of scope for the time being, since we first need to figure out *whether* to implement the Signal protocol before figuring out *how*.

That said, the basic idea is that once Alice has retrieved an original prekey for Bob, she may negotiate a shared secret used to start an encrypted "session" with him. Inside this session, every message is encrypted with a previously agreed-upon key and advertises the next key that should be used. Thus, if Alice starts with a prekey for Bob, she can start a session and encrypt a message to Bob (Message1) with Key1, advertising Key2. Bob then uses Key1 to decrypt  Message1, uses Key2 to encrypt a response to Alice (Message2), and advertises Key3 for use in the next round. Alice uses Key2 to decrypt Message2, Key3 to encrypt Message3, and advertises Key4. Etc... It's actually a bit more complex than that, but that's the gist.

For our purposes (analyzing the attack surface on the server) it's enough to note that (1) the *contents* of all messages are encrypted end-to-end throughout their transit between Alice and Bob's phones, (2) all sensitive key data used to negotiate the "ratcheting" of the secret key is maintained and stored (hopefully securely!) on Alice and Bob's phones. Thus, the *content* of what Alice and Bob are saying to each other may be considered secure from our perspective.

It is the *fact* that they are talking to each other (and how often, how much, etc...) that we are concerned with here. Given that the US Government literally [kills people based on metadata](http://www.nybooks.com/daily/2014/05/10/we-kill-people-based-metadata/), we consider this concern to be justified.

## Random Questions

* How do phones actually get IP addresses? How constant/traceable are they? What does an Access Point Name have to do with it? And how does an APN work anyway?
* How does Google Cloud Messenger work? What medatada does it (not?) retain and share about users? Why does Signal trust GCM?
* How does a client refresh a list of prekeys once the original list of 100 are exhausted? How does the server inform the client it needs to do this?
* [Out of scope]: How does the key ratcheting actually work? What event in a key-ratcheting session would trigger a prekey refresh?
* What is the difference btw/ `libsignal-protocol` and `libsignal-service`?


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
* [Noise Protocol Framework](http://noiseprotocol.org/noise.html) (<-- made by Trevor Perrin, who designed Signal's double-ratchet algorithm)
