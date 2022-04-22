# Overview

The Directory API v1 provides a web service for retrieving information on individuals from the [The University of Chicago Online Directory](https://directory.uchicago.edu/).

----

## Access
1. Access is IP restricted.

### Connections
1. All connections to the API MUST be made over SSL.

----

## Methods

## Lookup Individual

### By CNetID

`GET https://directory.uchicago.edu/ws_1_00?cnetid=$CNETID`

### By Name

`GET https://directory.uchicago.edu/ws_1_00?first=$FIRST_NAME&last=$LAST_NAME`

## Response

### Response Codes
| Response Code | Meaning |
| - | - |
| 200 | Request Completed |

An XML response, containing zero-or-more results, will be returned.

----

## See Also
[[Directory API]]

