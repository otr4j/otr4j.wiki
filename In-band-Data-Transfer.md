
`OTRDATA` is a protocol addition for OTR that allows the sending of arbitrary files via chunks embedded into OTR message packets. It provides a secure channel for sending files wherever there is a working OTR session.  It is structured as a RESTful service.

* there are requests and responses, following HTTP
* the request verbs are `OFFER` and `GET`
