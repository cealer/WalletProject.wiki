### Content index
* [Change Log](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design/change-log)
* [Abstract](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design/#abstract)
   * [Goal/Objectives](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design/#goalobjectives)
* [StakeHolders](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design/#stakeholders)
* [Assumptions](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design/#Assumptions)
* [Supported use-cases](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design/#supported-use-cases)
* [Out of Scope](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design#out-of-scope)
* [Proposal](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design#proposal)
* [Architecture](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design#architecture)
  * [Phase 1: description](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design#phase-1-description-covered-in-this-document)
  * [Phase 2: next steps](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design#phase-2next-steps)
  * [Architecture Diagram description](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design#architecture-diagram-description)
  * [State Diagram](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design#state-diagram)
  * [Sequence Diagram](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design#sequence-diagram)
  * [Domain Model Diagram](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design#domain-model-diagram)
  * [Case-Use Payment Diagram](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design#case-use-payment-diagram)
### Change log
This section will be written after the first review.

### Abstract
This project aims to give a tool to register your personal finance. The system will be Container-based and use Patterns like SOLID, DDD, and CQRS.

### Goal/Objectives
Provide a suitable system architecture that would help people to metric and store their finances. This will allow users to track their accounts. This high-level design does not intend to dive into the specifics of the implementation of the presented components. Go to the link to see a more detailed design.

Additionally, this project targets the open-source software development community, to share the code of this project, as long as guidance/practices/methodologies used in its development.

#### Stakeholders
* Project owner: @Cesar Gonzales Aquije.
* Users: anyone interested in using to store their finances.
* Open-source community: anyone interested in using this software for learning purposes or those allowed by MIT License.
### Assumptions
* This is high-level design, is not meant to hold specifics of the implementation of the presented components on this system.
* Each "payment" represents any action that reduces your current balance.
* Each "deposit" represents any action that increases your current balance.
### Supported use-cases
* Creation of a unique wallet per user.
* Register deposits to a user's wallet.
* Register payments to a user's wallet.
### Out of scope
* Store every action that a user does.
* Any kind of Notifications are out of scope.
* Cost calculation of a deployment won't be included in this project.
* Deployment of the project is out of scope at the moment.
### Proposal
  ### Architecture
The proposed system will use a clean architecture. The architecture will be developed in multiple phases. This document covers Phase 1, although details for an upcoming are considered out of scope, notes for the next steps will be considered as Phase 2.
  ### Phase 1 description (covered in this document)
      * Implementations of every cases-uses in the backend side.
      * Document process with UML diagrams.
      * Document the Wallet API with swagger.     

  ### Phase 2(next steps)
      * The following are features considered for upcoming development.

* Angular SPA Client: The creation of an Angular spa using Redux Pattern.
* Authentication and Authorization: * Authentication and authorization: the creation of a login and role management system.
### Architecture diagrams
In the following diagram find the components of the system. Note the following: The project will be divided into 2 phases. Due to development limitations, previously obtained feedback might be applied as possible. This document's emphasis relies on Phase 1 of the system and will have the following architecture and implementation of the most important component.

### Diagrams
  ### Archicture Diagram
![Clean architecture](https://res.cloudinary.com/practicaldev/image/fetch/s--T7GIdw6s--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://miro.medium.com/max/1488/1%2AD1EvAeK74Gry46JMZM4oOQ.png)
  ### State Diagram
![State Model](https://github.com/cealer/WalletProject/blob/master/Documentation/State%20diagram.png?raw=true)
  ### sequence Diagram
![Sequence Diagram](https://github.com/cealer/WalletProject/blob/master/Documentation/sequence%20diagram.png?raw=true)
   ### Domain Model Diagram
![Domain Model](https://github.com/cealer/WalletProject/blob/master/Documentation/Domain%20Model.png?raw=true)
   ### Case-Use Payment Diagram
![Payment Case-Use](https://github.com/cealer/WalletProject/blob/master/Documentation/Domain%20Handler.png?raw=true)