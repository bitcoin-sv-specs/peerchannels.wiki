# Version 2 Proposals

1. Remove requirment for libsodium, add capability to support multiple encryption methods - see also https://github.com/bitcoin-sv-specs/peerchannels/issues/2
2. Extract mobile push notifications into its own spec
3. Extract web-socket implementation into its own spec
4. Specify requirements for parameters, such as "id" - https://github.com/bitcoin-sv-specs/peerchannels/issues/3
5. Add capability discovery

# Extensions
I propose extensions to the base specification. This will keep the specification as lean as possible.

Some examples for extensions:
* Web-socket interface
* SSE interface
* GRPC interface
* Message Acceptance Criteria - capability to specify requirements that must be fulfilled before anonymous message can be posted. Examples include: refundable fee, password, Proof of Work. See also https://github.com/bitcoin-sv-specs/peerchannels/issues/1
