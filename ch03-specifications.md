# Specification

This chapter defines the technical specifications for implementing the Signing Service extension.

## Delegator type

The Grants `ServiceConnectionGrant`, `DelegatedServiceConnectionGrant` and `DelegatedServicePublicationGrant` contain one or more Delegator objects.

This extension adds the Delegator type `DELEGATOR_TYPE_MANAGED_PEER` that indicates that a Delegator is using a Signing Service.

The schema of a Managed Peer as Delegator is defined in the object `.components/schemas/delegatorManagedPeer` of the the [OpenAPI Specification](media/specs/manager.yaml). As allowed by the Delegators section of FSC Core, a Delegator of the type Managed Peer **MAY** be used wherever FSC Core uses the object `.components/schemas/delegator`.

A Delegator object of a Delegator that uses a Signing Service has the type `DELEGATOR_TYPE_MANAGED_PEER` and contains the following fields:

- *type(string):*
  The type of Delegator. In this case `DELEGATOR_TYPE_MANAGED_PEER`.
- *peer_id(string):*
  The ID of the Peer acting as Delegator. 
- *peer_name(string):*
  The name of the Peer acting as Delegator
- *signing_service(object):*
  - *peer_id(string):*
    The ID of the Peer acting as Signing Service

Example:

```json
{
  "type": "DELEGATOR_TYPE_MANAGED_PEER",
  "peer_id": "33333333333333333333",
  "peer_name": "Managed Org A",
  "signing_service": {
    "peer_id": "44444444444444444444"
  }
}
```

### Grant examples

Example DelegatedServiceConnectionGrant with a Delegator of the type Managed Peer:
```json
{
  "type": "GRANT_TYPE_DELEGATED_SERVICE_CONNECTION",
  "outway": {
    "peer_id": "11111111111111111111",
    "identification": {
      "type": "OUTWAY_IDENTIFICATION_TYPE_PUBLIC_KEY_THUMBPRINT",
      "public_key_thumbprint": "abc123def456"
    }
  },
  "service": {
    "type": "SERVICE_TYPE_SERVICE",
    "peer_id": "22222222222222222222",
    "name": "my-service"
  },
  "delegator": {
    "type": "DELEGATOR_TYPE_MANAGED_PEER",
    "peer_id": "33333333333333333333",
    "peer_name": "Managed Org A",
    "signing_service": {
      "peer_id": "44444444444444444444"
    }
  }
}
```

Example DelegatedServicePublicationGrant with a Delegator of the type Managed Peer:
```json
{
  "type": "GRANT_TYPE_DELEGATED_SERVICE_PUBLICATION",
  "directory": {
    "peer_id": "11111111111111111111"
  },
  "service": {
    "peer_id": "22222222222222222222",
    "name": "my-service",
    "protocol": "HTTP/1.1"
  },
  "delegator": {
    "type": "DELEGATOR_TYPE_MANAGED_PEER",
    "peer_id": "33333333333333333333",
    "peer_name": "Managed Org A",
    "signing_service": {
      "peer_id": "44444444444444444444"
    }
  }
}
```

Example ServiceConnectionGrant with a Service published on behalf of a Delegator of the type Managed Peer:
```json
{
  "type": "GRANT_TYPE_SERVICE_CONNECTION",
  "directory": {
    "peer_id": "11111111111111111111"
  },
  "service": {
    "type": "SERVICE_TYPE_DELEGATED_SERVICE",
    "peer_id": "22222222222222222222",
    "name": "my-service",
    "protocol": "HTTP/1.1",
    "delegator": {
      "type": "DELEGATOR_TYPE_MANAGED_PEER",
      "peer_id": "33333333333333333333",
      "peer_name": "Managed Org A",
      "signing_service": {
        "peer_id": "44444444444444444444"
      }
    }
  }
}
```

## SigningServiceGrant

A SigningServiceGrant registers the fact that a Peer uses a Signing Service thus becoming a Managed Peer. The Contract containing this Grant is signed by the Directory and the Signing Service. In the Signature of the Signing Service a valid Authentication Proof is required.

A SigningServiceGrant contains the following fields:

- *type(string):*
  The type of Grant. The value **MUST** be `GRANT_TYPE_SIGNING_SERVICE`
- *directory(object):*
  - *peer_id(string):*
    The ID of the Peer acting as Directory
- *managed_peer(object):*
  - *peer_id(string):*
    The ID of the Managed Peer that uses the Signing Service
  - *peer_name(string):*
    The name of the Managed Peer that uses the Signing Service
- *signing_service(object):*
  - *peer_id(string):*
    The ID of the Peer acting as Signing Service

Example SigningServiceGrant:
```json
{
  "type": "GRANT_TYPE_SIGNING_SERVICE",
  "directory": {
    "peer_id": "11111111111111111111"
  },
  "managed_peer": {
    "peer_id": "22222222222222222222",
    "peer_name": "Managed Org A"
  },
  "signing_service": {
    "peer_id": "33333333333333333333"
  }
}
```

### Grant hash

The Grant hash of a SigningServiceGrant is created as described in the section Grant hash of FSC Core, using the type mappings below. These type mappings extend the type mappings of FSC Core.

Hash types:

| Hash type                         | int32 value |
|-----------------------------------|-------------|
| HASH_TYPE_SIGNING_SERVICE_GRANT   | 6           |

Grant types:

| Grant type                        | int32 value |
|-----------------------------------|-------------|
| GRANT_TYPE_SIGNING_SERVICE        | 5           |

E.g. the hash algorithm `HASH_ALGORITHM_SHA3_512` and the Grant type `GRANT_TYPE_SIGNING_SERVICE` result in the prefix `$1$6$`.

## Manager

### Contract distribution

The Manager **MUST** send the Contract to the Peer specified in the field `grant.data.delegator.signing_service.peer_id`.

The Manager **MUST NOT** send the Contract to the Peer specified in the field `grant.data.delegator.peer_id`.

### Signature distribution

The Manager **MUST** send created signatures to the Peer specified in the field `grant.data.delegator.signing_service.peer_id`.

The Manager **MUST NOT** send created signatures to the Peer specified in the field `grant.data.delegator.peer_id`.

### Peers listing

The Manager **MUST** list Peers with whom the Peer has a valid Contract with SigningServiceGrant and is specified as the Directory in `grant.data.directory.peer_id`

The Manager **MUST** list the Peer specified in the field `grant.data.managed_peer.peer_id`

The Manager **MUST** add the Peer ID specified in `grant.data.signing_service.peer_id` to the field `peer.signing_service.peer_id` of the Peer listing.

### Multi-tenancy security

The Manager acting as Signing Service **MUST** implement strict access controls to prevent cross-tenant access.

The Manager acting as Signing Service **SHOULD** perform regular security audits of tenant isolation.

The Manager acting as Signing Service **MUST** ensure that error messages do not leak information about other tenants.

The Manager acting as Signing Service **MUST** ensure non-repudiation of Contract signatures on behalf of Managed Peers.

The Manager acting as Signing Service **MUST** ensure Contracts cannot be signed without an explicit and verifiable authentication proof of a Managed Peer.

### Contracts listing

The Manager **MUST** only list Contracts to a Peer when the requesting Peer and the Peer specified in the query parameter `managed_peer_id` are present in one of the Grants of the Contract.

## Contract validation

### DelegatedServiceConnectionGrant validation

The content of a DelegatedServiceConnectionGrant is defined in the object `.components/schemas/grantDelegatedServiceConnection` of the [OpenAPI Specification of FSC Core](https://gitdocumentatie.logius.nl/publicatie/fsc/core/2.0.0/media/specs/manager.yaml)

The validation rules are the same as specified in FSC Core with the following differences:

Validation rules:

- The Peer ID provided by the X.509 certificate used by the Manager of the Signing Service matches the value of the field `grant.data.delegator.signing_service.peer_id`
- In case of a Service that is published on behalf of another Peer that is a Managed Peer, the Peer ID provided by the X.509 certificate used by the Manager of the Signing Service of the Peer delegating the publication of the Service matches the value of the field `grant.data.service.delegator.signing_service.peer_id`

Signature requirements:

- A signature is present with Peer ID defined in the field `grant.data.delegator.signing_service.peer_id`, instead of from the Peer defined in the field `grant.data.delegator.peer_id`
- The Signature of the Signing Service contains a valid Authentication Proof of the Peer defined in `grant.data.delegator.peer_id`
- In case of a Service that is published on behalf of another Peer that is a Managed Peer, a signature is present with Peer ID defined in the field `grant.data.service.delegator.signing_service.peer_id`, instead of from the Peer defined in the field `grant.data.service.delegator.peer_id`

### DelegatedServicePublicationGrant validation

The content of a DelegatedServicePublicationGrant is defined in the object `.components/schemas/grantDelegatedServicePublication` of the [OpenAPI Specification of FSC Core](https://gitdocumentatie.logius.nl/publicatie/fsc/core/2.0.0/media/specs/manager.yaml)

The validation rules are the same as specified in FSC Core with the following differences:

Validation rules:

- The Peer ID provided by the X.509 certificate used by the Manager of the Signing Service matches the value of the field `grant.data.delegator.signing_service.peer_id`

Signature requirements:

- A signature is present with Peer ID is defined in the field `grant.data.delegator.signing_service.peer_id`, instead of from the Peer defined in the field `grant.data.delegator.peer_id`
- The Signature of the Signing Service contains a valid Authentication Proof of the Peer defined in the field `grant.data.delegator.peer_id`

### SigningServiceGrant validation

The content of a SigningServiceGrant is defined in the object `.components/schemas/grantSigningService` of the [OpenAPI Specification](media/specs/manager.yaml)

Validation rules:

- The Peer ID provided by the X.509 certificate used by the Manager of the Signing Service matches the value of the field `grant.data.signing_service.peer_id`
- The Peer ID provided by the X.509 certificate used by the Manager of the Directory matches the value of the field `grant.data.directory.peer_id`
- The SigningServiceGrant cannot be mixed with any other Grants 

Signature requirements:

- A signature is present with the Peer ID defined in the field `grant.data.directory.peer_id`
- A signature is present with the Peer ID is defined in the field `grant.data.signing_service.peer_id`
- The Signature of the Signing Service contains a valid Authentication Proof of the Peer defined in the field `grant.data.managed_peer.peer_id`

### ServiceConnectionGrant validation

The content of a ServiceConnectionGrant is defined in the object `.components/schemas/grantServiceConnection` of the [OpenAPI Specification of FSC Core](https://gitdocumentatie.logius.nl/publicatie/fsc/core/2.0.0/media/specs/manager.yaml)

The validation rules are the same as specified in FSC Core with the following differences:

Validation rules:

- In case of a Service that is published on behalf of another Peer that is a Managed Peer, the Peer ID provided by the X.509 certificate used by the Manager of the Signing Service matches the value of the field `grant.data.service.delegator.signing_service.peer_id`

Signature requirements:

- In case of a Service that is published on behalf of another Peer that is a Managed Peer, a signature is present from the Peer whose Peer ID is defined in the field `grant.data.service.delegator.signing_service.peer_id`, instead of from the Peer defined in the field `grant.data.service.delegator.peer_id`

### Managed Peer usage

A Contract **MUST NOT** specify a Peer as both a Peer and a Managed Peer.

A Contract **MUST NOT** contain multiple Grants with each Grant specifying a different Managed Peer.

## Authentication Proof in signatures

### Extension to signature objects

This extension adds the field `authentication_proof` to the JWS Payload. This field is **REQUIRED** in signatures created by a Signing Service on behalf of a Managed Peer.

When a Signing Service creates a signature on behalf of a Managed Peer, it **MUST** add the following fields to the signature object:

**Signature Fields (from FSC Core):**
- `contract_content_hash` (string, required)
- `type` (string, required): "accept", "reject", or "revoke"
- `signed_at` (integer, required): Unix timestamp

**Authentication Proof (this extension):**
- `authentication_proof` (string, required for signatures created for a Managed Peer)

### Authentication Proof field

- **Field name:** `authentication_proof`  
- **Type:** String  
- **Required:** Yes, when the Delegator is a Managed Peer.
- **Maximum length:** 4096 characters

The authentication_proof field **MUST** be a string that:
- Is unique for each signing action
- Contains no personally identifiable information
- Uses only URL-safe characters (alphanumeric, hyphen, underscore)

Example: `"auth_proof_a3f5b9c2e1d4f6a8b2c5d7e9f1a3b5c7"`


### Example signature with Authentication Proof

```json
{
  "contract_content_hash": "sha256:abc123...",
  "type": "accept",
  "signed_at": 1678886400,
  "authentication_proof": "auth_proof_a3f5b9c2e1d4f6a8b2c5d7e9f1a3b5c7"
}
```

## Session management

After successful authentication of a Managed Peer through a Trusted Authentication Provider, the Signing Service **MUST**:
- Create a secure session bound to the authentication
- Set an appropriate session timeout (**RECOMMENDED**: maximum 15 minutes of inactivity)
- Require re-authentication if the session expires
- Log session creation and termination events

## Security requirements

The Signing Service **MUST** validate authentication responses from Trusted Authentication Providers according to their specifications.

The Signing Service **MUST** verify that the authentication level meets minimum requirements.

The Signing Service **MUST** implement protection against session hijacking and CSRF attacks.

The Signing Service **SHOULD** implement rate limiting on authentication attempts.

## Auditability

A Managed Peer has no Manager of its own and therefore cannot demonstrate by itself that it consented to a Contract. The Signing Service acts as the only party holding that evidence. The Signing Service **MUST** therefore be able to account for the fact that a valid identification session has occurred for every signature it created on behalf of a Managed Peer.

### Valid identification session

An identification session is valid when all of the following conditions were met at the moment the signature was created:

- The authentication response of the Trusted Authentication Provider was received and validated successfully according to the specification of that provider.
- The asserted authentication level met the minimum level required by the Group.
- The organization identifier asserted by the Trusted Authentication Provider resolves to the Peer ID of the Managed Peer on whose behalf the signature is created.
- The session had not expired and had not been terminated.
- The authenticated representative explicitly authorized that specific Contract, identified by its `contract_content_hash`, and that specific signature `type` (`accept`, `reject` or `revoke`).

The Signing Service **MUST NOT** create a signature on behalf of a Managed Peer if any of these conditions is not met.

### Audit record

The Signing Service **MUST** create an audit record for every signature it creates on behalf of a Managed Peer. The audit record **MUST** contain at least:

- The `authentication_proof` carried in the signature.
- The `contract_content_hash`, the signature `type` and the `signed_at` of the signature.
- The Peer ID of the Managed Peer on whose behalf the signature was created.
- The identifier of the Trusted Authentication Provider that performed the authentication and the authentication level it asserted.
- The session identifier created by the Trusted Authentication Provider.

The Signing Service **MUST** record the audit record before it distributes the signature. If the audit record cannot be recorded, the Signing Service **MUST NOT** create the signature.

### Binding between Authentication Proof and identification session

An `authentication_proof` **MUST** refer to exactly one authorization within exactly one identification session, and **MUST NOT** be reused for more than one signature.

The Signing Service **MUST** be able to resolve any `authentication_proof` it has issued to its audit record, for the entire retention period defined in §3.8.5.

### Integrity of audit records

The Signing Service **MUST** store audit records in a manner that makes modification or deletion of a recorded audit record detectable.

A Managed Peer, a representative of a Managed Peer, or any other Peer **MUST NOT** be able to create, modify or delete audit records.

### Retention

The Signing Service **MUST** retain the audit records and the related session creation and termination events for at least as long as the Contracts they relate to are valid, plus any legally required retention period.

A Contract that has been revoked remains subject to these retention requirements, because the revocation itself is a signature that has to be accounted for.

## User interface requirements

The Signing Service **MUST** provide a user interface that allows authorized representatives to:
- View pending Contracts that require their organization's signature
- Review the full content of a Contract before signing
- Accept, reject, or revoke Contracts
- View the history of signed Contracts

## Extension registration and capabilities

Peers that support this extension **MUST** register this extension in the `enabled_extensions` field returned by the GET /peer endpoint as specified in FSC Core.

**Extension key:** `EXTENSION_SIGNING_SERVICE`  
**Version:** `1.0.0`

The Signing Service **MUST** also include a `signing_service_capabilities` object in the GET /peer response. The schema for this object is defined in the [OpenAPI Specification](media/specs/manager.yaml).

**Example GET /peer response:**

```json
{
  "peer_id": "signing-service-provider-1",
  "peer_name": "Example Signing Service",
  "fsc_version": "2.1.0",
  "enabled_extensions": {
    "EXTENSION_SIGNING_SERVICE": "1.0.0"
  },
  "signing_service_capabilities": {
    "supported_authentication_methods": ["eHerkenning", "eIDAS"],
    "supported_organization_identifiers": ["OIN", "KvK", "RSIN"]
  }
}
```
