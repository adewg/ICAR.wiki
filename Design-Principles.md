The ADE standards are intended to be used in a wide variety of industry applications. As a result, the priorities of the working group are in order:

* Defining a robust and documented data model at appropriate granularity that allows it to be used for a variety of purposes, extended, and to support a variety of permission models (including granting access to some data types and not others).
* Defining an API specification that behaves consistently - implementing standard status codes, query string filtering and pagination.
* Making the API specification able to be navigated or predicted by specification of the URL path, and/or by linking.

## Resource (message) Design
When designing a resource or message, the working group considers:
* *Isolated usage* - does it make sense for the resource to be used by itself (for a client to GET a single resource or a collection of these resources?
* *Granularity of permission* - does it make sense for some fields to be shared with a party while other fields are not shared? If sets of fields require different permissions, they should be in a separate message or resource.
* *Multi-vendor support* - is this a specific feature that can be supported or not by a vendor. The preference is to have availability of endpoints as an indication of availability of features. However, if this is simply a more detailed extension to a message, it may be simply modelled as some optional field(s).
* *Simplest implementation first* - prefer a simpler implementation first, and avoid large messages or embedded resources unless the embedded types reflect genuinely nested structures (for example, metadata and ID formats). Linking should be explicit where used.
* *Smallest implementation first* - favour more, smaller messages because it is easier to combine messages (by adding optional fields) in future than to split messages.

## Fault-tolerance and extensibility
* When consuming the data, use a tolerant-reader pattern. If there are any fields in the message that you do not recognise, simply ignore them. This allows the standard to add new fields while maintaining backwards compatibility.
* Optimise for 80% of the use cases, and allow extension. Implementers may add additional, non-mandatory fields to their implementations, and also propose these for future inclusion in the standard.

## URL or Endpoint Design
* There should be clear endpoints that combine a verb with the resource - for instance an endpoint to GET a resource, or to get a list of resources.
* This allows service implementations to allow specific access to only the data authorised for the use case.
* Allow service implementers to decide which endpoints are implemented and which are not implemented.
* In developing the standard we expect to recommend standard endpoint names and standard query parameters (services may implement additional query parameters).
* Avoid output-parameters that steer what the end-point should produce. Prefer specialised endpoints if special functionality is required.

## Dealing with time

In numerous messages, the notion of time and timestamps pop up. Within the ICAR ADE standard the following design principles have been decided on:
* all timestamps are in ISO 8601 format ("2020-10-25T09:00Z")
* we strongly recommend to only use the 'Z' (Zulu, UTC) time offset. 

To convert a timestamp to a local datetime, it is recommended to work with timezones. The standard will provide an API to retrieve the timezone for a specific location, but other timezones could be configured locally.
* timezones are based on the ICANN tz database ([Wikipedia](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)) 

Providing other offsets (e.g. "2020-10-25T09:00+01:00"), while semantically the same as the Zulu offset, offer no real benefits and as such are discouraged. 
