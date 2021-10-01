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

### Information Disclosure

Example: When you send a postcard your address and other information on postcard is public.

Framing Questions:
* Can somebody else look at the data being transmitted?
* Can unauthorized users access the data on disk (data at rest)?
* Can unauthorized users infer valuable information from errors in the system?

Mitigation:
* Encryption in transit (i.e. HTTPS)
* Encryption at rest
* Security details must not be exposed in error messages
* Transport Layer Security (TLS)

### Denial of Service

Example: Ducks crossing a highway

Framing Questions:
* Could somebody prevent this interaction from being established
* Could service disruption occur by using / abusing the API

Mitigation:
* Azure DoS protection
* Monitor service availability
* Throttling

### Elevation of Privileges

Example: Dog standing on its toes to grab food on the dinner table.

Framing Questions:
* Can the user do more than they are supposed to?
* What else dos your process have permission to do?

Mitigation:
* Run services with limited privileges
* i.e. Network Service
* Strong access control policies and procedures
* Treat user input as hostile