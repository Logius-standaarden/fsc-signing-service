# Architecture

This chapter describes the architecture of the Signing Service extension.

## Trust and validation model

The key architectural principle is **cryptographic delegation with authentication proof**: the Signing Service creates verifiable signatures on behalf of Managed Peers, backed by authentication evidence that can be independently verified.

### Trust relationships

The Signing Service extension introduces a three-party trust model:

1. **Managed Peer** - The organization acting as Delegator on whose behalf the Contract is signed.
2. **Signing Service** - The FSC Peer providing the Manager for the Delegator. The Manager is used to create, receive and sign contracts. 
3. **Verifying Peer** - Any Peer (Directory, API provider, or Inway) that validates signatures.

Trust is established through:
- **Cryptographic signatures** created by the Signing Service using its own X.509 certificate issued by the Trust Anchor defined in the FSC Group.
- **Trusted authentication providers** (eHerkenning, eIDAS) that guarantee representative authorization.

### Validation requirements

**Manager Validation (at token generation):**

When a Manager that implements this extension receives a token request based on a Contract signature containing a delegated signature, it:

1. **MUST** validate the cryptographic signature using FSC Core validation rules.
2. **MUST** validate the existence of an Authentication Proof.
3. **MUST** reject the token request if the validation fails.

**Peers without this extension:**

This extension uses the extension points for Delegator types and Grant types defined by FSC Core. Peers that do not implement this extension are not affected by it and continue to operate normally with standard FSC Core Contracts. FSC Core requires these Peers to reject:
- Contracts containing a Delegator of the type `DELEGATOR_TYPE_MANAGED_PEER`, as described in the section Delegators of FSC Core, with the error code `ERROR_CODE_UNSUPPORTED_DELEGATOR_TYPE`.
- Contracts containing a SigningServiceGrant, as described in the section Contract Validation of FSC Core, with the error code `ERROR_CODE_UNSUPPORTED_GRANT_TYPE`.

## Signing Service as Peer

A Signing Service operates as a Peer in the Group. It:

- Has its own Peer ID and Peer name.
- Uses X.509 certificates issued by the Trust Anchor of the Group to create cryptographic signatures.
- Operates a Manager that creates, receives and signs Contracts for Managed Peers.
- Is registered as a Peer in the Directory.

The Signing Service adds signatures to Contracts with its own Peer ID, just like any other Peer signing a Contract.

## Multi-tenancy architecture

A Signing Service **MUST** support multiple Managed Peers. Each Managed Peer:

- Has its own authentication and authorization context.
- Can only create, sign and view Contracts relevant to that organization.

The Signing Service **MUST** ensure complete isolation between Managed Peers. 

## Signing Service usage

The use of a Signing Service is specified in the Contract. When a Signing Service is used, a Delegator in the ServiceConnectionGrant, DelegatedServiceConnectionGrant or DelegatedServicePublicationGrant is of the type `DELEGATOR_TYPE_MANAGED_PEER` (see [3.1 Delegator type](#31-delegator-type)). The field `signing_service` of the Managed Peer identifies the Signing Service.

When a Managed Peer is present, Peers **MUST** perform Contract negotiation with the Signing Service instead of the Delegator. Contract negotiation between other Peers remains unchanged.

## Signing Service discovery

A Managed Peer **MAY** register the usage of a Signing Service in the Directory.

A Contract is created containing a SigningServiceGrant containing the Peer acting as a Signing Service and the Peer acting as a Directory. 

The Contract is signed by the Directory and the Signing Service. The signature of the Signing Service contains an Authentication Proof allowing other Peers to validate that the Managed Peer has agreed to the Contract.

Other Peers can discover the Managed Peer by using the `/peers` endpoint of the Directory. 

## Signature creation

When a Managed Peer needs to sign a Contract, the following architectural flow is executed:

**Step-by-step process:**

1. **Authentication**: An authorized representative of the Delegator authenticates with a trusted authentication provider (eHerkenning or eIDAS)
2. **Session Creation**: The Signing Service validates the authentication response and establishes a secure session bound to:
   - The authenticated person's identity
   - The organization they represent
3. **Contract Review**: The representative reviews the Contract in the Signing Service user interface
4. **Authorization**: The representative explicitly approves or rejects the Contract
5. **Authentication Proof Creation**: The Signing Service creates an Authentication Proof
6. **Signature Creation**: The Signing Service creates a signature containing:
   - Standard FSC Core signature fields (contract_content_hash, type, signed_at)
   - The Authentication Proof
7. **Contract Distribution**: The signed Contract is transmitted to the other Peers involved in the Contract


## Integration with FSC Core

This extension integrates with [FSC Core](https://gitdocumentatie.logius.nl/publicatie/fsc/core/) as follows:

- **Delegators**: As allowed by the section Delegators of FSC Core, this extension defines the Delegator type `DELEGATOR_TYPE_MANAGED_PEER` and the schema of its Delegator object (see [3.1 Delegator type](#31-delegator-type)). 
- **Contract negotiation on behalf of the Delegator**: As allowed by the section Delegators of FSC Core, this extension defines that the Signing Service receives Contracts and signatures on behalf of a Managed Peer (see [3.3 Manager](#33-manager)) and signs Contracts on its behalf (see [3.4 Contract validation](#34-contract-validation)).
- **Signatures**: Adds the field `authentication_proof` to the JWS Payload of signatures as defined in the section Signatures of FSC Core. This field contains the Authentication Proof (see [3.5 Authentication Proof in signatures](#35-authentication-proof-in-signatures)).
- **SigningServiceGrant**: Adds the Grant type `GRANT_TYPE_SIGNING_SERVICE` and the hash type `HASH_TYPE_SIGNING_SERVICE_GRANT` to the type mappings used for the Grant hash (see [3.2 SigningServiceGrant](#32-signingservicegrant)).