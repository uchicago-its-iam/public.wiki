This document spells out how to request a ChicagoID for an individual using [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer).


# Things Common to All Methods

The follow sections describe methods which are common to all calls into the API

# Connections

1. All connections to the API MUST be made over SSL.
2. Clients implementing this spec MUST be able to accept self-signed SSL certificates from all development/test servers.
3. Production servers will have real, valid SSL certificates.

## Authentication

1. All calls (GET, POST, etc) MUST include Authentication headers.  Authentication headers/credentials should be passed to the server using HTTP BASIC Authentication as specified in [RFC 2617](http://www.ietf.org/rfc/rfc2617]).
2. When calls are initiated to the server by a natural person the credentials passed to the server should be that individual's CNet or UCHAD credentials.
3. When calls are initiated to the server by an automatic process the credentials passed to the server should be those supplied by NSIT specifically for that particular process.

## Character Set

All data sent to/from the server must be constrained to just US-ASCII characters.  No extended UTF-8, extended UNICODE, or non-ASCII data should be sent.

# Creation of New ChicagoID for a Well-Identified Individual

A *Well-Identified Individual (WII)* is an individual for whom you have:

1. Their real social-security number or a suitable pre-agreed-upon identifier which will stand-in for the SSN and will be automatically updated when the real SSN becomes available.
2. Their real date-of-birth
3. Their real name.

## Inputs

To create a new individual the following fields should be sent to the server resource */IDM-ws/resources/person/new* using the HTTP POST verb as type ```application/x-www-form-urlencoded```:

| Field Name | Field Definition | Field Type / Constraints | Required |
| ---------- | ---------------- | ------------------------ | -------- |
| first_name | The individual's first name | String | YES |
| middle_name | The individual's middle name | String | |
| last_name | The indivdiual's last name | String | YES |
| ssn | The SSN of the individual sent as a 9-digit number.  Dashes should be stripped | 9-character String of all digits NNNNNNNNN | YES |
| birthdate | The Date of Birth for the individual in the form of YYYYMMDD.  Dates should be 0-paded so January 1 2010 should be passed as 20100101 | 8-character string of digits NNNNNNNN | YES |

## Response

The following responses can be sent back by the server

### Success

If the submitted data passes validation and the result is a new ChicagoID is created then a response code of 201 followed by the look-up URL to get the details in the *Location* header.

### Errors

If any of the submitted data did not pass validation then a response code of 400 will be returned to the client along with the following additional data as a [JSON](http://www.json.org/) string in the content:

```javascript

{ field_name1 : problem, field_name2 : problem, ... }

```

Where *field_name1* and *field_name2* are input field names and the problem is a String explaining in user-terms what the particular problem is.

# Creation of New ChicagoID for a Not-Well-Identified Individual

A *Not-Well-Identified Individual (NWII pronounced ennui)* is an individual for whom you do not have one of:

* Their real social-security number or suitable pre-agreed-upon identifier which will stand-in for the SSN and will be automatically updated when the real SSN becomes available.
* Their date-of-birth
* Their Full Name

## Inputs

To create a new individual the following fields should be sent to the server resource */new* using the HTTP POST verb as type
```application/x-www-form-urlencoded```:

| Field Name | Field Definition | Field Type / Constraints | Required |
| ---------- | ---------------- | ------------------------ | -------- |
| first_name | The individual's first name | String | YES |
| middle_name | The individual's middle name | String | |
| last_name | The indivdiual's last name | String | YES |
| birthdate | The Date of Birth for the individual in the form of YYYYMMDD.  Dates should be 0-paded so January 1 2010 should be passed as 20100101 | 8-character string of digits NNNNNNNN | YES |
| matches | Comma separated list of ChicagoIDs of individuals who already exist in the MCDB with the same Name & DoB & who are not this person | |

## Response

The following responses can be sent back by the server

### Success

If the submitted data passes validation a response code of 201 will be returned combined with the look-up URL in the *Location* header.

### Errors

If any of the submitted data did not pass validation then a response code of 400 will be returned to the client along with the following additional data as a [JSON](http://www.json.org/) string in the content:

```javascript

{ field_name1 : problem, field_name2 : problem, ... }

```

Where *field_name1* and *field_name2* are input field names and the problem is a String explaining in user-terms what the particular problem is.

### Implementation Discussion

As this method allows for possible duplication of individuals already existing in the MCDB it is important to keep possible duplication to a minimum.  Clients implementing this interface & creating non-ssn individuals should examine the list of returned ChicagoID URI if a duplicate is detected.  They should then have a human go through & evaluate those possible other individuals.  If none of those individuals are the same 'new' person then the creation request should be resubmitted with the entire list of ChicagoIDs from the error.  This will indicate to the server that the client has done due-diligence and that none of the possible ChicagoIDs are a match.

# Retrieving Information about an Individual

Basic lookup capability is included in this spec.  Translation is only available going from SSN to ChicagoID or ChicagoID to SSN.

This method is intended only for one-off queries.  If you need to translate a bunch of SSNs or ChicagoIDs then you should use the translation operation.

## Inputs

To request information about an SSN you should submit a GET request to the */lookup/pii/* resource.  The request should contain a Base64'd SHA1 hashed string of the SSN in question.

```
GET /IDM-ws/resources/person/pii/46O3St%47f399N0CxCRskzGw4=
```

The key used in the encryption should be the password that the application is using in the Authentication: header.

Additionally, you can retrieve a record by passing the unencrypted CNetID or individualid or ChicagoID.

```
GET /IDM-ws/resources/person/cnetid/davel
```
```
GET /IDM-ws/resources/person/individualid/120335482124
```
```
GET /IDM-ws/resources/person/chicagoid/12345678A
```
```
GET /IDM-ws/resources/person/hospitalid/123456
```
```
GET /IDM-ws/resources/person/workdayid/700123456
```
```
GET /IDM-ws/resources/person/ucmrfid/12345
```

## Response Codes

The following responses could be sent back.

|Response Code|Meaning |
|-------------|------- |
| 400 | Unable to decrypt/decipher data |
| 404 | Unable to locate record in database for that resource |
| 200 | Record found (see next section for result format) |

## Data Return Format

Upon successful search the following data will be returned in a [JSON](http://www.json.org/) string.  Keys will only be included in the result if there's a value for the result.  Please do not code your application to expect certain keys.  Also, note that despite an order here, results can be returned in any order.  Dates are in the form YYYY-MM-DD HH:MM:SS.NNN.  When it comes to dates, you can expect at least YYYY-MM-DD the time components are always optional.

## Limitations

The full list of returnable data is documented below for completeness.  However, not all data will be returned to all individuals.  Please see the following table for what a person may expect.

| Date | Privilege Levels |
| ---- | ---------------- |
| 2009-09-23 | HOSPITAL |

### Main Values

Click header to sort.

| Key | Value | Privilege |
| --- | ----- | --------- |
| first_name | The individual's first name | HOSPITAL |
| middle_name | The individual's middle name | HOSPITAL |
| last_name | The individual's last name | HOSPITAL |
| individualid | This is an internal database record locator.  It should not be used outside of IT Services Identity Management Operations.  It is documented here for completeness | |
| cnetid | The individual's CNetID | HOSPITAL |
| uchadid | An array of UCHADIDs associated with the individual | HOSPITAL |
| bsdadid | An array of BSDADIDs associated with the individual | |
| affiliations | An array of affiliations for the individual | HOSPITAL |
| canonical_uchadid | the canonical uchadid of the individual | |
| chicagoid | The individual's ChicagoID | HOSPITAL |
| photo | URL to the latest photo for that individual. Can append inline=true query parameter to have picture display inline instead of downloading as an attachment |
| ssn | The individual's SSN | |
| iso | The individual's ISO number | HOSPITAL |
| rfid | The RFID encoded on the individual's Chicago Card | |
| barcode | The Library barcode encoded on the individual's Chicago Card | |
| birthdate | The individual's birthdate | HOSPITAL |
| feedinfo | an array of feedinfo objects -- see below for format | HOSPITAL |
| boothid | An array of booth ids associated with the individual | |
| ucmrfid | The RFID encoded on the individual's Hospital or BSD Card | |


### feedinfo Objects

A feedinfo object contains the following data

| Key | Value Description |
| --- | ----------------- |
| feedname | The name of the feed (Staff, Student, Hospital, etc) |
| department | The department (curriculum for students) which this person belongs |
| title | The title (or appointment for faculty) of this person |
| modifytime | The last time this entry appeared in a feed |
| current | true if the individual is considered current.  Otherwise consider them not current |

# Updating information about an individual

It is possible to update the following information about an individual: First Name, Middle Name, Last Name, SSN, and Birth Date.  In order to update an individual, you must first know their ChicagoID.  To update an individual you use the HTTP PUT verb on that ChicagoID's resource.  Example follows:

```
PUT /IDM-ws/resources/person/chicagoid/12345678A
```

The inputs and format should follow the same formats and inputs as creating a new individual.  All parameters are optional.  If you don't include a particular parameter, the current value will remain on the entry.

## Response

### Errors

As in creation of a new individual, errors will be 400 for input errors & include JSON noting the field and what was wrong.

### Success

If your update was a success you will receive a 200 status code and a Location header to the ChicagoID resource of the person.  Note that updating SSN can result in the ChicagoID changing for the individual, and so you should check that Location & note the new ChicagoID if there is one.

# Finding who owns a username

If you happen to be looking to see who may own a username you should send a GET to ``` /person/findusername/{username} ```.

```
GET /person/findusername/davel
```

## Response

The service will return an array of objects with

* the namespace the name was found in
* a URL to the user who owns the name

# Performing Batch Translation

The /translate/ endpoint is designed to perform basic lookup of a list of individuals based on identifier.  It will return all known identifiers except for Social Security Number for the user.  To perform a batch translation, you need to POST to */IDM-ws/resources/batch/translate*.  Input is a JSON string at the *ids* parameter.  The JSON object should be constructed as follows:

1. Map of keys where the key is the type of identifier
2. Values are an array of values of that particular type of key

### Threshold: While we don't yet enforce the upper limit, the optimal upper limit is in the range between 500 and 1000. Requests for more than a 1000 records usually stress our servers.

Example:

```
POST /IDM-ws/resources/batch/translate

ids={ssn:["NSIT00000", "000000009"], chicagoid: ["00000082T", "00000624G"], studentid: ["000018", "000017"], cnetid:["davel","esluss","tamra"], sha1_ssn:["2FC059D1E40FBA4E442AE3257F4642DC209A7118"], hospitalid: ["10001","10003"], ucmrfid: ["12345", "67890"]}
```

### Success

The results of a successful query will be a JSON object containing a map of identifier->map(input_value->information).

Example:

```
    {cnetid:{davel:{ _information about davel see above_ }, esluss: { _information on esluss_ }}, studentid:    {000017:{_info_}}}
```

If one of your requested identities does not exist in the MCDB, you'll receive an empty string as the value for that key in the translation object.

# Booth ID related resource

There exists a RESTful resource that allows to lookup and update `boothid`s based on individual's provided identifier: `/person/{identifier}/{id}/boothid`

Lookup:

```
GET /IDM-ws/resources/person/cnetid/dima767/boothid
```

### Success

Example:

```
{"boothid": ["id1",id2"]}
```

To update, send an HTTP PUT request with `application/x-www-form-urlencoded` body containing boothid(s). Example:

```
PUT /IDM-ws/resources/person/cnetid/dima767/boothid

boothid=id1&boothid=id2
```

### Success

Upon successful update an HTTP `204` code is returned


# UCM - search for individuals

`GET /IDM-ws/resources/ucm/search`

## Inputs

The following query parameters are supported:

| Field Name | Field Definition | Field Type / Constraints | Wildcard Searches |
| ---------- | ---------------- | ------------------------ | -------- |
| firstname | The individual's first name | String | YES |
| lastname | The individual's last name | String | YES |
| middlename | The individual's middle name | String | YES |
| username | The individual's username | String | YES |
| birthdate | The individual's birth date | yyymmdd or hashed value | |
| hospitalid | The individual's Hospital ID | String of all digits | |
| ingalldsid | The individual's Ingalls ID | String of all digits | |
| chicagoid | The individual's ChicagoID | String | |

The following 3 fields are search exclusive, meaning it cannot combine with any other values, and if multiple params exist, priority takes place as follows:

1. ChicagoID
1. Username
1. HospitalID
1. IngallsID

### Examples
```
GET /IDM-ws/resources/ucm/search?firstname=Carolyn&lastname=a
GET /IDM-ws/resources/ucm/search?firstname=Carolyn&lastname=a*&middlename=&birthdate=&username=esluss
GET /IDM-ws/resources/ucm/search?firstname=Carolyn&lastname=a*&middlename=&birthdate=&username=daniel*&chicagoid=00005477N
GET /IDM-ws/resources/ucm/search?firstname=Angela&lastname=p*&middlename=&birthdate=
GET /IDM-ws/resources/ucm/search?firstname=Curtiss&lastname=Asbell&middlename=&birthdate=1231231&chicagoid=31417831P
GET /IDM-ws/resources/ucm/search?firstname=Carolyn&lastname=a*&ingallsid=10112
```

## Results
A maximum of 10 matching results will be returned.  Each results will either have a null birthdate OR will be an individual less than 70 years old.

# UCM - lookup individual

`GET /IDM-ws/resources/ucm/lookup`

## Input

Content-Type: `application/x-www-form-urlencoded`

| Field Name | Field Definition | Field Type / Constraints | Required |
| ---------- | ---------------- | ------------------------ | -------- |
| chicagoid | The ChicagoID to search on | String | YES |

### Example
```
GET /IDM-ws/resources/ucm/lookup?chicagoid=30295556D
```

## Response

JSON object containing SHA1_SSN + SSN (if available)


# UCM - create new individual

`POST /IDM-ws/resources/ucm/new`

Content-Type: `application/x-www-form-urlencoded`

| Field Name | Field Definition | Required |
| ---------- | ---------------- | -------- |
| first_name | The individual's first name | YES |
| last_name | The individual's last name | YES |
| birthdate | The individual's real or hashed date of birth | YES |
| force_create | | |
| generate_ssn | | |
| middle_name | The individual's middle name | |

## Return/Response:

### Found existing record, RETURN 200

```
{
"created": "N",
"chicagoid":  "<value>"
}
```

### Created New Record, RETURN 200

```
{
"sha1ssn":  "<hashed value>",
"created": "Y",
"ssn": "<value>",
"chicagoid":  "<value>"
}
```

### Found Potential Match(es), RETURN 400

```
{
"matches": [
	{
		"birthdate":  "<existing value>",
		"lastname":  "<existing value>",
		"firstname":  "<existing value>",
		"chicagoid":  "<existing value>"
	}
],
"count": 1
}
```

# Reserve a new username 

`POST /IDM-ws/resources/username/{identifierType}/{identifierValue}/new`


Example:

`POST /IDM-ws/resources/username/chicagoid/70746496U/new`

Content-Type: `application/x-www-form-urlencoded`


| Field Name | Field Definition | Required |
| ---------- | ---------------- | -------- |
| username | username to reserve | YES |
| namespaceid | The namespace to reserve the name in | YES |

username - asampleusername

namespaceid - 2

****Response:****
 
200 ok if reservename successful

409 if name exists elsewhere already with link to record where it is tied to.

# Mail Resource
The mail resource is is able to be used to look up mail information (destination, aliases, mail attribute) about a username or email address.
It can also be used to add or remove aliases from a user or mailbox, mailing list, etc.

For all examples below, `<identifier>` can be a CNetID, a UCHADID, or a UChicago email address.

## Getting mail information of a username or email address

`GET /IDM-ws/resources/mail/info/<identifier>`

Example:

`GET /IDM-ws/resources/mail/info/mail1`

Response: 
`{
     "destinations": [
         "nowhere@midway.uchicago.edu"
     ],
     "mail": [],
     "aliases": [
         "mail1@uchicago.edu",
         "mail1@midway.uchicago.edu"
     ]
 }`

Another example:
 
 `GET /IDM-ws/resources/mail/info/idm-internal@lists.uchicago.edu`
 
 Response: `{
                "destinations": [
                    "idm-internal@lists.uchicago.edu"
                ],
                "mail": [
                    "idm-internal@lists.uchicago.edu"
                ],
                "aliases": [
                    "idm-internal@lists.uchicago.edu",
                    "idm-internal@listhost.uchicago.edu"
                ],
                "delegate": [
                    "blair@uchicago.edu"
                ]
            }`
            
## Getting mail aliases of a username or email address
 `GET /IDM-ws/resources/mail/aliases/<identifier>`
 
 Example:
 
 `GET /IDM-ws/resources/mail/aliases/mail1`
 
 Response: `{
                "aliases": [
                    "mail1@uchicago.edu",
                    "mail1@midway.uchicago.edu"
                ]
            }`
            
## Getting mail destination of a username or email address
 `GET /IDM-ws/resources/mail/destination/<identifier>`
 
 Example:
 
 `GET /IDM-ws/resources/mail/destination/mail1`
 
 Response: `{
                "destinations": [
                    "nowhere@midway.uchicago.edu"
                ]
            }`
            
## Email alias manipulation
 The mail resource can also add or remove aliases from a user or other entity. 
 For the examples below, `<emailaddress>` can be a UChicago email address. 

`<appname>` and `<appuser>` are optional query parameters that appends identifying strings to the ldap revisions log. If left blank, the output will be (IDM-ws) as the app name for adding and removing operations.
 
### Adding a mail alias
 `PUT /IDM-ws/resources/mail/aliases/<identifer>/<emailaddress>?app_name=<appname>&app_user=<appuser>`
 
 Example:
 
 `PUT /IDM-ws/mail/aliases/mail1/mail1234@uchicago.edu`
 
 Response: `{}` 

 Status: 200

 LDAP revisions: <date>: (IDM-ws) cn=cnet,ou=agents,dc=uchicago,dc=edu -- Added mail1234@uchicago.edu to mailLocalAddress
 
### Removing a mail alias
 `DELETE /IDM-ws/resources/mail/aliases/<identifer>/<emailaddress>?app_name=<appname>&app_user=<appuser>`
 
 Example:
 
  `DELETE /IDM-ws/mail/aliases/mail1/mail1234@uchicago.edu?app_name=AliasDeleter&app_user=aliassvcacct`

Response: `{}` 

 Status: 200

 LDAP revisions: <date>: (AliasDeleter/aliassvcacct) cn=cnet,ou=agents,dc=uchicago,dc=edu -- Removed mail1234@uchicago.edu from mailLocalAddress
 
  
## Mail Resource Errors
  
### Unknown identifier
  This error will be thrown if the specified username or email address could not be located:
  
  Status: 404
 
  `{
       "error": {
           "text": "ID not found",
           "code": "NOT_FOUND"
       }
   }`
   
### Invalid email address
 This can occur if you try to add or remove an incorrectly formatted email address:
 
 Status: 400
 
 `{
    "error": {
      "code": "ADDRESS_INVALID",
      "text": "Email address is invalid"
    }
  }`
  
### Unavailable email address
  This can happen if the alias you are trying to add is already taken:
  
  Status: 400
  
  `{
     "error": {
       "code": "ADDRESS_UNAVAILABLE",
       "text": "Email address is not available"
     }
   }`
   
### Deleting alias that is not attached to username
   This happens when you delete an alias that is not attached to the user:
   
   Status: 404
   
   `{
        "error": {
            "text": "Identifier mail1/testmail122222@uchicago.edu is not valid",
            "code": "NOT_FOUND"
        }
    }`
  
### IDM-WS internal error
  This happens when an internal error occurs and the request cannot be processed:
  
  Status: 500
  
  `{
          "error": {
              "text": "IDM-WS Internal Error",
              "code": "API_ERROR"
          }
      }`

## Okta

### Lock User in Okta
```
PUT /IDM-ws/resources/okta/lock/{$Id}
```
{$Id} is chicagoID OR CNetID. Example:
```
PUT /IDM-ws/resources/okta/lock/60612369L
```
#### Response:
Status: 200, Response Body: None

Status: 404 (Not Found), Response Body:  JSON format

```
{
    "error": [
        "60612369L is not found"
    ]
}
```

### Unlock User in Okta
```
DELETE /IDM-ws/resources/okta/lock/${Id}
```
#### Response:
Status: 200, Response Body: None

Status: 404 (Not Found), Response Body:  JSON format

# Temporary Accounts Creation and Maintenance
## Create Temporary account
```
POST /IDM-ws/resources/temp/create
```
The following query parameters are supported:

| Field Name | Field Definition | Field Type / Constraints | Required |
| ---------- | ---------------- | ------------------------ | -------- |
| firstname | The individual's first name | String | Yes |
| lastname | The individual's last name | String | Yes |
| middlename | The individual's middle name | String |  |
| sponsorname | | String | Yes |
| sponsoremail | | String | Yes |
| sponsorphone | | String / NNNNNNNNNN |  |
| sponsoraddress | | String |  |
| email | | String | Yes |
| phone | | String | |
| address | | String | |
| notes  | | String | |
| sourceid  | | String | Yes |     
| dob  | | String / mmddyyyy | Yes |        
| expire  | expiration date. | String / mmddyyyy | Yes |       
| hippa  | | String / "Yes" or "true"  | |
| tagcnetid  | The tag's CNetID who've created the user.| String | Yes |     

### Response
Status: 200, JSON Object containing newly created user info.
Status: 400, Bad request. 
Status: 403, Forbidden.


## Update Temporary Account
 
```
Put /IDM-ws/resources/temp/update/{identifier}/{id}
```
{identifier} is either "chicagoid" or "cnetid" string. {id} is the chicagoID or CNetID value.

The following parameters are required:

| Field Name | Field Definition | Field Type / Constraints | Required |
| ---------- | ---------------- | ------------------------ | -------- |
| tagcnetid | The tag's CNetID who've created the user | String | Yes |
| expire | expiration date. New or current expiration date. | String / mmddyyyy | Yes |
| sourceid |  | String | Yes |

You can update any of the fields below for the account by including them in the parameters:


| Field Name | Field Type / Constraints | Required |
| ---------- |------------------------ | -------- |
| firstname | String | Yes |
| lastname | String | Yes |
| expire  | expiration date | String / mmddyyyy | Yes | 
| middlename | String |  |
| sponsorname | String | Yes |
| sponsoremail | String | Yes |
| sponsorphone | String / NNNNNNNNNN |  |
| sponsoraddress | String |  |
| dob  | String / mmddyyyy | Yes |      

### Response
Status: 200, JSON Object containing the user info.
Status: 400, Bad request. 
Status: 403, Forbidden.  

## Expire temporary Account
```
PUT /IDM-ws/resources/temp/expire/{identifier}/{id}
```
{identifier} is either "chicagoid" or "cnetid" string. {id} is the chicagoID or CNetID value.

| Field Name | Field Definition | Field Type / Constraints | Required |
| ---------- | ---------------- | ------------------------ | -------- |
| tagcnetid | The tag's CNetID who've created the user | String | Yes |
| sourceid |  | String | Yes |

### Response
Status: 200.
Status: 400, Bad request. 
Status: 403, Forbidden.  

# Photo (TODO:)

`GET /IDM-ws/resources/photo/${id}`

## Input

Content-Type: `application/x-www-form-urlencoded`

| Field Name | Field Definition | Field Type / Constraints | Required |
| ---------- | ---------------- | ------------------------ | -------- |
| id | The ChicagoID to search on | String | YES |

Query Parameter: inline

### Example
```
GET /IDM-ws/resources/photo/33333332D
GET /IDM-ws/resources/photo/33333332D?inline=false
GET /IDM-ws/resources/photo/33333332D?inline=true
```

## Response

A jpeg photo. Setting "inline=true" in the url used for the request displays the photo in a browser.
