# STRIDE

## Spoofing
## Tampering
## Repudiation
## Information Disclosure
## Denial of Service
## Elevation of Privileges

### Spoofing

Example: When a cop pulls you over, you give him a drivers license.

Framing Questions:
* How do we know the human user is who they claim to be?
* How do users know we are who we claim to be?
* How do you identify entities in a service to service communication?

Mitigate:
* Authentication
* Mutual Authentication (Certificate Based)
* Consider Certificate Pinning

### Tampering

Example: Breaking into your phone, modify data in xbox.

Framing questions:
* Can somebody modify the data in transit?
* Can an unauthorized user modify the data at rest?
* Who can modify the binaries we deploy?

Mitigate:
* Using protocols that provide integrity protection (i.e. HTTPS)
* For data-at-rest, use digital signatures or Authenticated Encryption (AE)
* Digital signature on executables.
* Transport Layer Security (TLS)

### Repudiation

Example: When you sign to buy your house you have a notary to witness that you signed so you cannot claim that you don't need to pay off the house.

Framing Questions: 
* Can the user claim they did not commit an action on the server?

Mitigate:
* Application logging
* Audit logs
* Event logs
* Monitoring