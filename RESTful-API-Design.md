### Introduction
REST stands for **RE**presentational **S**tate **T**ransfer. In a two-tier landscape comprising of a client and a server, either side can have a resource(s) that can take various representations. REST deals with the transfer of such resources between the client and the server. 

While designing the RESTful Web Services, we need to pay attention to the following topics:
1. How does address of your service/API look like (URI)?
2. What are the supported actions (HTTP Methods)?
3. How does the representational state of the resource look like (Message format)? 
4. What are the possible exception scenarios (HTTP Status Codes)?
 
What follows here is the best practices list that helps you to put together a good design for your RESTful APIs.

### Best practices
* Construct service URIs based on resources; always use nouns and avoid verbs part of the URIs. Ex., Use **/vehicles** instead of **/getVehicles.do**
* Use plural form of nouns. Ex., Use **/vehicles** and not **/vehicle**
* Avoid query parameters for instance based access of resource Ex.,**/vehicles?vehicleId={vehicleId}** should be avoided. Use **/vehicles/{vehicleId}** instead.
* Factor in relations between resources in the URI of primary resource(for one to many relations) Ex., **/vehicles/{vehicleId}/measurements/{measurementId}**
* Make use of query parameters to provide **pagination** or **filtering** support Ex., **/vehicles?offset=30&limit=10**
* Always use idempotent PUT(safely repeatable HTTP method) and not POST for update operations. In other words, use the right HTTP method for the right operations
* Unless the client(or consumer demands it), prefer the less verbose JSON as the message format for the response to lessen the network latency


 