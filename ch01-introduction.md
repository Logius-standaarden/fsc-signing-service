# Introduction

FSC Signing Service specification is an extension on the Federated Service Connectivity (FSC) standard. This extension enables organizations that lack FSC infrastructure to participate in an FSC Group. 

## Purpose

In delegation as defined by FSC Core, a Peer must use an FSC Manager to sign Contracts. This extension addresses scenarios where the Delegator lacks the technical capability to operate an FSC infrastructure, allowing a specialized service provider to operate a multi-tenant FSC Manager that can create, distribute, receive and sign Contracts on behalf of multiple organizations.

**Scope of this extension:**

This extension applies **only** to Contracts containing:
- **DelegatedServiceConnectionGrant** - where the delegator authorizes a delegatee to consume or provide a service on their behalf
- **DelegatedServicePublicationGrant** - where the delegator authorizes a delegatee to publish a service on their behalf

This extension is **only** for Groups that use a Signing Service.

**Example delegation scenario (service consumption):**
- Organization A provides an API
- Organization C (delegator) wants to consume that API but has no FSC infrastructure
- Organization D (delegatee, e.g., a software vendor) will consume the API on behalf of Organization C
- Contract signing:
  - Organization A (provider, no delegation) must sign the Contract → **must have own FSC Manager** 
  - Organization C (delegator) has to sign the Contract → **may use Signing Service** 
  - Organization D (delegatee) has to sign the Contract → **must have own FSC Manager**

The same principle applies to service publication delegation: the delegator may use the Signing Service, but the delegatee publishing on their behalf must operate their own Manager. These two scenarios can also be combined. 

**Example delegation scenario (service publication and service consumption):**
- Organization A (delegator) wants to provide a service by using a third party (SaaS) solution
- Organization B (delegatee) offers the API in their solution on behalf of organization A
- Organization C (delegator) wants to consume that API but has no FSC infrastructure
- Organization D (delegatee, e.g., a software vendor) will consume the API on behalf of Organization C
- Contract signing:
  - Organization A (delegator) has to sign the Contract → **may use Signing Service** 
  - Organization B (delegatee provider, no delegation) has to sign the Contract → **must have own FSC Manager** 
  - Organization C (delegator) has to sign the Contract → **may use Signing Service** 
  - Organization D (delegatee consumer) has to sign the Contract → **must have own FSC Manager**

## Overall operation of Signing Service

A Delegator may optionally register that it uses a Signing Service by creating a Contract containing a SigningServiceGrant with the Directory. This allows other Peers to discover that a Signing Service is used by a Peer. 
A Peer creates a Contract with a DelegatedServiceConnectionGrant or DelegatedServicePublicationGrant that specifies the Delegator is using a Signing Service. 
This specification tells the Peers in the Group that Contract negotiation must be performed with the Signing Service instead of the Manager of the Delegator. 
The signature of the Delegator will be created by the Signing Service.
The Signing Service is only allowed to create a signature on behalf of the Delegator after the Delegator has proven its identity by authenticating through a trusted identity provider.

## Terminology

This section lists terms that are used in this document.
This document assumes that the reader is familiar with the Terminology of FSC Core.

**Signing Service:** A specialized FSC Peer that operates a multi-tenant Manager capable of creating, receiving and signing Contracts on behalf of multiple Managed Peers. 

**Managed Peer:** An organization (legal person) that uses a Signing Service to sign Contracts on its behalf instead of operating its own FSC Manager. 

**Authentication Proof:** A unique, no Personally Identifiable Information (non-PII) proof that proves a user of the Managed Peer logged in successfully.

**Trusted Authentication Provider:** A third-party authentication service (such as eHerkenning or eIDAS compliant authentication) that the Signing Service uses to authenticate and authorize representatives of Managed Peers. The authentication provider guarantees that the authenticated person has the authority to act on behalf of the organization.