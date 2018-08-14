

# Microservices

As the name implies, a microservices architecture is an approach to building a server application as a set of small services. Each service runs in its own process and communicates with other processes using protocols such as HTTP/HTTPS, WebSockets, or AMQP. Each microservice implements a specific end-to-end domain or business capability within a certain context boundary, and each must be developed autonomously and be deployable independently. Finally, each microservice should own its related domain data model and domain logic (sovereignty and decentralized data management) based on different data storage technologies (SQL, NoSQL) and different programming languages.

**What size should a microservice be?** When developing a microservice, size should not be the important point. Instead, the important point should be to create loosely coupled services so you have autonomy of development, deployment, and scale, for each service. Of course, when identifying and designing microservices, you should try to make them as small as possible as long as you do not have too many direct dependencies with other microservices. More important than the size of the microservice is the internal cohesion it must have and its independence from other services.

**Why a microservices architecture?** In short, it provides long-term agility. Microservices enable better maintainability in complex, large, and highly-scalable systems by letting you create applications based on many independently deployable services that each have granular and autonomous lifecycles.
As an additional benefit, microservices can scale out independently. Instead of having a single monolithic application that you must scale out as a unit, you can instead scale out specific microservices. That way, you can scale just the functional area that needs more processing power or network bandwidth to support demand, rather than scaling out other areas of the application that do not need to be scaled. That means cost savings because you need less hardware.

![comparing monoliths to microservices](https://github.com/ChicagoDMC/CloudNativeArchitecture/blob/master/images/monoliths-microservices%20comparison.png)

As the Figure above shows, the microservices approach allows agile changes and rapid iteration of each microservice, because you can change specific, small areas of complex, large, and scalable applications.

Architecting fine-grained microservices-based applications enables continuous integration and continuous delivery practices. It also accelerates delivery of new functions into the application. Fine-grained composition of applications also allows you to run and test microservices in isolation, and to evolve them autonomously while maintaining clear contracts between them. As long as you do not change the interfaces or contracts, you can change the internal implementation of any microservice or add new functionality without breaking other microservices.

The following are important aspects to enable success in going into production with a microservices-based system:
* Monitoring and health checks of the services and infrastructure.
* Scalable infrastructure for the services (that is, cloud and orchestrators).
* Security design and implementation at multiple levels: authentication, authorization, secrets management, secure communication, etc.
* Rapid application delivery, usually with different teams focusing on different microservices.
* DevOps and CI/CD practices and infrastructure.

**To Learn More**

To learn more about how to identify the microservices, please refer to the wiki on domain driven design and event storming.

To learn more about how to design a solution for microservices to communicate with one another, please refer to the wiki on event driven design.



For more information... [Microservices Presentations](https://github.com/ChicagoDMC/CloudNativeArchitecture/blob/master/docs/DOW%20-%20Microservices%20Overview%20v2.pptx)