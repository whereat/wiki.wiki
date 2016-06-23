# Understanding Signal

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


# How Signal Works (High Level)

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
* messages transported over Google Cloud Messaging or Android Push Notifications (sender )

## Questions

__For now:__

* Is it possible to implement a server for the Signal Protocol that is coercion resistant and provides adequate privacy guarantees for metadata?)
* If not, is it possible to augment the Signal Protocol to provide adequate guarantees?
* If not, do the usability wins from using Signal Protocol outweigh the privacy costs?
* A lot of Signal's design considerations favor asynchronous messaging. Where@ doesn't necessarily need this, and in fact might perhaps be better served by a syncronous "fire and forget" model. Could we recover some security guauratnees by relaxing some of the constrains on asyncronicity? Do these constraints serve us?

__For later:__

* If we implement the Signal protocol, what interfaces are we responsible for implementing on the client? The server?
* What "gotchas" should we be aware of when implementing these interfaces?


# How Signal Works (step-by-step)

Alice and Bob wish to exchange secure, private messages via Signal.

First Alice must register with the server. (Let's assume Bob has already registered.) To register, she must: (1) request a verification code from the server, (2) confirm the verification code, (3) publish 100 "pre-keys" to the server, (4) discover contacts registered with the server.

Possible vulnerabilities: Alice uses her phone number to register

To send a message to Bob for the first time (or after a disrupted session), Alice must (1) request a pre-key for Bob from the server, ...


## Registration

### Verification

Alice requests a verification code from the TextSecureServer with this request:

```
GET /v1/accounts/{transport}/code/{number}
```

* `number` is Alice's  (think of it as a fully-qualified phone number)
* CONCERN: an attacker controlling the server could combine this with Alice's IP address to gain knowledge of the identity of future requests coming from this IP address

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

* `verification_code` is the code received in the last step
* `basic_auth` are the authorization credentials the client would like to create. These are in the form of `Base64({number}:{password})`, where `number` is the client's verified PSTN number and `password` is a randomly generated 16 byte ASCII string
* the rest of the stuff is out of scope for this writeup! ;)

### Registering with APN or GCM

Assuming she wishes to use Android Push Notifications or Google Cloud Messaging as the transport layer for her messages to Bob, Alice registers her id on those services with either:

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
* `basic_auth` are the credentials created in the first two steps



* where a "pre-key" is half of the material needed to negotiate a shared secret through Diffie-Hellman key exchange
* Alice sends a message to Bob:
  * Alice sends



# Notes...

* What is the difference btw/ `libsignal-protocol` and `libsignal-service`?
* Both server API  and both `libsignal` libraries call for

* Server: Alice trying to talk to Bob
  * must transmit `number` * `device_id` to retrieve pre-keys for Bob (where number is PSTN)
  * must transmit `destination_number`, `destination_device_id` and `destination_registration_id` to send a message

* Assuming compromised server:
  * can record of communication between Alice and Bob be reconstructed from info transmitted to server?
  * if I can infer Alice is sending these requests b/c of IP address
  * and I can discover Bob's phone number by inspecting memory or logs of server
  * THEN: can i construct a history of contact between Alice and Bob, even if I can't inspect its contacts?

* How does client refresh list of prekeys?
