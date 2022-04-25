# Overview

The Directory API v2 provides a web service for retrieving individual, division, department and sub-department information from the [The University of Chicago Online Directory](https://directory.uchicago.edu/).

----

## Access
1. A data usage request (DUR) must be successfully competed before access is granted.  Contact [Identity & Access Management](mailto:idm@uchicago.edu) for access.

### Connections
1. All connections to the API MUST be made over SSL.

### Authentication
1. All calls (GET, POST, etc) MUST include Authentication headers.  Authentication headers/credentials should be passed to the server using HTTP BASIC Authentication as specified in [RFC 2617](http://www.ietf.org/rfc/rfc2617]).
2. When calls are initiated to the server by a natural person the credentials passed to the server should be that individual's CNet or UCHAD credentials.
3. When calls are initiated to the server by an automatic process the credentials passed to the server should be those supplied by IT Services specifically for that particular process.

----

## Methods

### Lookup Individual
`GET https://directory.uchicago.edu/api/v2/individuals/$CHICAGOID-OR-CNETID.xml`

### Division
`GET https://directory.uchicago.edu/api/v2/divisions/$ID.xml`

### Department
`GET https://directory.uchicago.edu/api/v2/departments/$ID.xml`

### Sub-Department
`GET https://directory.uchicago.edu/api/v2/subdepartments/$ID.xml`

### Unassigned Individuals
`GET https://directory.uchicago.edu/api/v2/unassigned`

Get individuals eligible to be reviewed but not currently assigned to an organization.  Results are paginated.

## Response

### Response Codes
| Response Code | Meaning |
| - | - |
| 200 | Success |
| 404 | Record Not Found |

If request was successful, an XML response will be returned.

----

## See Also
[[Directory API]]
