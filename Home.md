# About ICAR and the Animal Data Exchange Working Group
The respository you are viewing is created and maintained by the Animal Data Exchange Working Group (ADE WG) of the International Committee for Animal Recording (ICAR).

[[Learn about ICAR and the Animal Data Exchange Working Group | About ICAR and ADE]]

The minutes of the technical group are [[available on this Wiki|Technical-Group-Meeting-Minutes]].

# Using the ADE Standards
The ADE Standards are designed to be implemented by:
* Herd recording organisations, including national bodies, species and breed societies;
* Farm equipment, system, and sensor manufacturers;
* Farm and agricultural software developers;
* Service providers, advisory services, and researchers.

You don't need to be a member of ICAR in order to use the standards (although [there are many benefits to membership](https://www.icar.org/index.php/about-us-icar-facts/membership/)).

The sections below describe how you might implement the standards as a service (implementing one or more APIs), or as a client application (accessing an API provided by one or more services), but it is also possible to be both a client and a server, or to use the data model in peer-to-peer communications over other protocols.

## Design Principles
The ADE standards are intended to be used in a wide variety of industry applications. As a result, the priorities of the working group are in order:
1. Defining a robust and documented data model at appropriate granularity that allows it to be used for a variety of purposes, extended, and to support a variety of permission models (including granting access to some data types and not others).
2. Defining an API specification that behaves consistently - implementing standard [status codes](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml), [query string](https://tools.ietf.org/html/rfc3986#section-3.4) filtering and pagination.
3. Making the API specification able to be navigated or predicted by specification of the URL path, and/or by linking.

You should read our full [[design principles | Design Principles]] in order to understand how to use and contribute to the standard.

## Understanding the Data Model
The data model attempts to represent real world entities, such as animals, and observations or activities that may occur on those entities. These entities are termed "resources".
* You can [[learn more about the resource model | Working with Resources]]
* [[See current list of resources and events | Resource entities]]


## Implementing a Client Application
Most developers should be familiar with REST and JSON files. To simply view the standard, you can open the [exampleUrlScheme.json](https://raw.githubusercontent.com/adewg/ICAR/master/Release%20Candidate%20Messages/exampleUrlScheme.json) file in your favorite OpenAPI Specification editor.  

For example, to open it in the popular Swagger Editor: [Editor](http://editor.swagger.io/?url=https://raw.githubusercontent.com/adewg/ICAR/master/Release%20Candidate%20Messages/exampleUrlScheme.json)
Or, for convenience, use the following URL to have a preview in the free Redoc tool: 
[view exampleUrlScheme.json](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/adewg/ICAR/master/Release%20Candidate%20Messages/exampleUrlScheme.json)

For more details, please see [Implementing a Client Application](https://github.com/adewg/ICAR/wiki/Implementing-a-client-application).


## Implementing a Service
For more detailson implementing an ICAR ADE compatible service, please see [Implementing a Service](https://github.com/adewg/ICAR/wiki/Implementing-a-service).

