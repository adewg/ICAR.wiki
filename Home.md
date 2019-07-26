# About ICAR and the Animal Data Exchange Working Group
The respository you are viewing is created and maintained by the Animal Data Exchange Working Group (ADE WG) of the International Committee for Animal Recording (ICAR).

## About ICAR
ICAR, an International Non-Governmental Organization (INGO), provides an open yet secure network to share with, learn from and interact with fellow members and related stakeholders in global animal production. By cooperating, sharing and enabling, ICAR strives to stimulate animal production around the globe that is more sustainable and efficient than the sum of the individual contributions.
You can learn more about ICAR, and its [aims and objectives](https://www.icar.org/index.php/about-us-icar-facts/aims-and-objectives/), at the [ICAR website](https://www.icar.org/).

## About the Working Group
The Animal Data Exchange (ADE) Working Group is a permanent working group that operates within the structure of ICAR. 
The members are appointed by ICAR and collaborate on a voluntary basis. The objectives of the working group are to:
* Provide a forum for members of ICAR to collaborate, exchange information and learn from each other on all aspects of exchanging data between animal recording devices and recording databases.
* Maintain, update, promote and extend universal guidelines and standards for the exchange of data between animal recording devices and recording databases worldwide.
* Conduct and report the results of periodic international surveys on practices for exchanging data between recording devices and databases.
* Develop, and promote systems and standards for: data exchange, data certification and data validation, which will form the basis of a service that sICAR may provide to members of ICAR on a user-pays basis.
* Facilitate and co-ordinate international collaboration in all aspects of animal data exchange, with relevant groups including; ISO, UN-CEFACT, and Smart Dairy Farming.

For more information, including current members, visit the [home page of the working group](https://www.icar.org/index.php/technical-bodies/working-groups/animal-data-exchange-wg/).

# Using the ADE Standards
The ADE Standards are designed to be implemented by:
* Herd recording organisations, including national bodies, species and breed societies;
* Farm equipment, system, and sensor manufacturers;
* Farm and agricultural software developers;
* Service providers, advisory services, and researchers.

You don't need to be a member of ICAR in order to use the standards (although [there are many benefits to membership](https://www.icar.org/index.php/about-us-icar-facts/membership/)).

The sections below describe how you might implement the standards as a service (implementing one or more APIs), or as a client application (accessing an API provided by one or more services), but it is also possible to be both a client and a server, or to use the data model in peer-to-peer communications over other protocols.

## Design principles
The ADE standards are intended to be used in a wide variety of industry applications. As a result, the priorities of the working group are in order:
1. Defining a robust and documented data model at appropriate granularity that allows it to be used for a variety of purposes, extended, and to support a variety of permission models (including granting access to some data types and not others).
2. Defining an API specification that behaves consistently - implementing standard [status codes](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml), [query string](https://tools.ietf.org/html/rfc3986#section-3.4) filtering and pagination.
3. Making the API specification able to be navigated or predicted by specification of the URL path, and/or by linking.

In our model, each resource:
* Groups related data fields;
* Has its own URL (it is possible to get to the exact resource, even if the resource may also be returned in an array or a list of items);
* Is as small as possible (does not include unrelated information);
* Has the smallest possible set of mandatory fields, allowing it to be used for many purposes;
* Can be extended through revisions to the standard, OR by application-specific extensions.


## Implementing a client application

Most developers should be familiar with REST and JSON files. To simply view the standard, you can open the [exampleUrlScheme.json](https://raw.githubusercontent.com/adewg/ICAR/master/Release%20Candidate%20Messages/exampleUrlScheme.json) file in your favorite OpenAPI Specification editor.  

Or, for convenience, use the following URL to have a preview in the free Redoc tool: 
[view exampleUrlScheme.json](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/adewg/ICAR/master/Release%20Candidate%20Messages/exampleUrlScheme.json)

When consuming the data, use a tolerant-reader pattern. If there are any fields in the message that you do not recognise, simply ignore them. This allows the standard to add new fields while maintaining backwards compatibility.

todo: Provide introductory information here and link to a dedicated page with more information.

## Implementing a service
todo: Provide introductory information here and link to a dedicated page with more information.

The standard aims to cover most cases in a generic way. However, there will always be regional differences or vendor specific fields that may be required to be part of a message. You are free to simply add more fields to your messages than described in the standard. When doing so, please take note of the following recommendations:
- Consider if your field is potentially standardizable. If other regions or vendors may require something similar, define it in such a way that it may become part of the standard at one time. By doing this, no technical changes may be required by the time a new version comes out which includes this field.
- If your field is not potentially standardizable, then make sure that the name you choose does not potentially conflict with future fields. E.g., use a prefix for your region or company name.

# Understanding the Data Model
todo: Provide introductory information here and link to a dedicated page with more information.

# Roadmap
todo: Agree and document the roadmap.
