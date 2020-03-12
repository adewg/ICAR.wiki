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

In our model, each resource:
* Groups related data fields;
* Has its own URL (it is possible to get to the exact resource, even if the resource may also be returned in an array or a list of items);
* Is as small as possible (does not include unrelated information);
* Has the smallest possible set of mandatory fields, allowing it to be used for many purposes;
* Can be extended through revisions to the standard, OR by application-specific extensions.


## Implementing a Client Application

Most developers should be familiar with REST and JSON files. To simply view the standard, you can open the [exampleUrlScheme.json](https://raw.githubusercontent.com/adewg/ICAR/master/Release%20Candidate%20Messages/exampleUrlScheme.json) file in your favorite OpenAPI Specification editor.  

For example, to open it in the popular Swagger Editor: [Editor](http://editor.swagger.io/?url=https://raw.githubusercontent.com/adewg/ICAR/master/Release%20Candidate%20Messages/exampleUrlScheme.json)
Or, for convenience, use the following URL to have a preview in the free Redoc tool: 
[view exampleUrlScheme.json](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/adewg/ICAR/master/Release%20Candidate%20Messages/exampleUrlScheme.json)

For more details, please see [Implementing a Client Application](https://github.com/adewg/ICAR/wiki/Implementing-a-client-application).


## Implementing a Service

For more detailson implementing an ICAR ADE compatible service, please see [Implementing a Service](https://github.com/adewg/ICAR/wiki/Implementing-a-service).

# Understanding the Data Model
The data model attempts to represent real world entities, such as animals, and observations or activities that may occur on those entities. These entities are termed "resources".

## Primary Resources
The primary resources are:
* [icarMetaDataResource] - a sub-resource that provides meta-data about the creation, publication, or modification of a data entity.
* [icarAnimalCoreResource] - represents an animal, a key concept within the ICAR ADE data model.
* [icarEventCoreResource] - the base class on which all events (observations or actions) are based.

## Event Types
### Animal registration and movement
* [icarMovementArrivalResource] - an event that documents the arrival of an animal at a location or herd.
* [icarMovementBirthRegistrationResource] - an event that documents the initial registration of an animal.
* [icarMovementDeathResource] - an event that documents the death of an animal.
* [icarMovementDepartureResource] - an event that documents the departure of an animal from a location or herd.

### Milking
* [icarMilkingVisitResource] - an event that documents a milking visit. A milking visit is thevisit of a cow to a milking machine (e.g. a robot) to get milked. The resource gives information about the milking position, the amount of milk, eventually characteristics of the milk and eventually quarte information. It can also contain information about sample bottles in case samples need to be collected for analysis.
* [icarMilkingDryOffEventResource] - an event that documents drying off an animal at the end of lactation.
* [icarLactationResource] - This resource defines the contents of a lactation. It also can contain standardized lactatiosn like 305 day lactations
* [icarTestDayResultEventResource] - When a milk recording occured at a farm, the results of that testday is delivered in this resource. This contains the day production and the milk characteristics measured on the testday.

### Reproduction
* [icarReproAbortionEventResource] - an event that documents when it is observed that an abortion has taken place.
* [icarReproInseminationEventResource] - an event that documents mating or insemination.
* [icarReproParturitionEventResource] - an event that documents parturition; an animal giving birth.
* [icarReproPregnancyDiagnosisEventResource] - an event that documents a pregnancy check or diagnosis.

Two supporting resources are used with the Insemination event. These are broken out as separate resources as they may be used in other events or workflows in the future, separate from an Insemination event.
* [icarReproEmbryoResource] - documents details of an embryo that is collected or transferred.
* [icarReproSemenStrawResource] - documents details of a semen straw that is collected or used.

# Roadmap
todo: Agree and document the roadmap.
