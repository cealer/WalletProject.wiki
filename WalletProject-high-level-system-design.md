### Content index
* [Definitions and Acronyms](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design/_edit#definitions-and-acronyms)
* [Change Log](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design/_edit#change-log)
* [Abstract](https://github.com/cealer/WalletProject/wiki/WalletProject-high-level-system-design/_edit#abstract)
* Goal/Objectives
* StakeHolders
* Assumptions
* Limitations & Unknowns
* Out of Scope
* Proposal
* Architecture
* Phase 1: description
* Phase 2: nex steps
* Architecture Diagram description
* Architecture Diagram
* External components
* Owned components
* End-to-End flow:Sequence Diagram
* Data Structures

### Definitions and Acronyms

### Change log
This section will be written after the first review.

### Abstract
This project aims to give a tool to register your personal finance. The system will be Container-based and use Patterns like SOLID, DDD, and CQRS.

### Goal/Objectives
Provide a suitable system architecture that would help people to metric and store their finances. This will allow users to track their accounts. This high-level design does not intend to dive into the specifics of the implementation of the presented components. Go to the link to see a more detailed design.

Additionally, this project targets the open-source software development community, to share the code of this project, as long as guidance/practices/methodologies used in its development.

### Stakeholders
* Project owner: @Cesar Gonzales Aquije.
* Users: anyone interested in using to store their finances.
* Open-source community: anyone interested in using this software for learning purposes or those allowed by MIT License.
### Assumptions
* This is a high level design, is not ment to hold specifics of implementation of the presented components on this system.
* Each "payment" represents any action that reduce your current balance.
* Each "deposit" represent any action that increase your current balance.
Limitations & Unknowns
