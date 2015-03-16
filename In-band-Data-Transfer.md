
`OTRDATA` is a protocol addition for OTR that allows the sending of arbitrary files via chunks embedded into OTR message packets. It provides a secure channel for sending files wherever there is a working OTR session.  It is structured as a RESTful service.

* there are requests and responses, following HTTP
* the request verbs are `OFFER` and `GET`
* `OFFER` can optionally include the file size and/or hash to allow the receiver to check if the file is already present
* the receiver send `GET` requests that include the range of data, to keep things under the rate limiter of the XMPP server, and to better manage things when the rate limiter kicks in
* it is also possible to request the entire file with a single `GET`, for serverless connections
* the file size and hash be included in any `GET` response from the first to the last.  For example, a bunch of things could be happening in parallel: writing a file to disk while streaming it via OTR.  If the disk write is complete, then the next GET could include the file size and hash, and that could save one GET request/response cycle at the end.