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
WAQI's data seems presented as "real-time", however there's no confirmed update frequency for specific cities.
There's no known push method to listen for data changes in WAQI's API, so we "pull" every 5 minutes via GET HTTP request.
Twitter needs to approve a development account. ETA is not known.
How does Twitter detects Spam. Should there be any considerations?
Supported use-cases
System is able to access AQI data from WAQI's programmatic API.
Users can be notified when any station located in a determined city show changes in respect to air quality and will use AQI scale
Specific rules that determine wether or not a notification should be published, should prevent spam(Not publishing same notification more than once or avoid publishing too frequently).
Users are notified via twitter(users should follow a determined Twitter account to access messages)
Notified users can access a text message containing the AQI, Air Pollution Level(Good, Moderate, Unhealthy for sensitive groups, Unhealthy and Very Unhealthy) according to the AQI scale
System is able to publish text messages as tweets on a determined twitter account with AQI
Text messages delivered by the System must include attribution to WAQI and any other data source(such as, but not limited to organizations, institutions, public APIs, person/people, etc).
In case of failure, message notifications must be discarded
Out of scope
Any form of user data collection: no data will be collected in this project.
Notifications messages specific to an individual "station" within a city.
Notifications on areas that are not located in Mexico.
Search/Lookup functionality
Email notifications are out of scope
Automation of setup for adding support of cities.
Error handling
Retry mechanisms
As system will be divided in multiple development phases, Cost calculation won't be updated from initial calculation, which represents a Worst Case Scenario.
Proposal
Architecture
The proposed system will use a Serverless approach using AWS services. Architecture will be developed in multiple phases. This document covers Phase 1, although details for an upcomming are considered out of scope, notes for next steps will be considered as Phase 2.

Phase 1 description (covered in this document)
Relies on Cloudwatch events to trigger periodic calls to the data source, and uses AWS Lambdas, SNS topics and DynamoDB streams to deliver the data to its final destination. It also performs validations on it's first Lambda component, the WaqiCityFeedLambda which only stores information on DynamoDB if it meets the criteria of specific set of rules. Such rules may change within the system's implementation itself, the objective is to only notify on relevant, new information(relevant changes in data), and avoid spam.

Important Note: upon review of 1st revision of this document, important feedback was obtained, this is out of scope for Phase 1. See Phase 2(next steps) for details.

Phase 2(next steps)
The following are features considered for upcoming development.

Error handling flow: consider use of aws step functions or equivalent, to properly handle failures of the components within the system.
SMS notification on failures: should failures occur, automatically notify the system's owner by using SMS.
Retry strategies: upon failures, system may retry within a determined period of time(ex. 3 minutes), and may re-attempt to continue the flow of the system, if it is meets validation criteria(ex. Relevant new information, not spam).
WaqiCityFeedLambda(s) will write to an SQS queue instead of writing directly into DynamoDB. This will open the possibility of having a new Lambda which can (within 1 execution), process batches of messages available in the SQS queue. Also opens the possibility of parallel execution, having multiple lambdas picking up messages from the same SQS queue.
To be determined: moving architecture to an Azure Cloud.
Architecture diagram
In the following diagram find the components that are both external and part of the the system. Note the following: The project will be divided in 2 phases. Due to development limitations, previously obtained feedback might be applied as possible. This document's emphasis relies on Phase 1 of the system, and will have the following architecture.

Diagram
airQuality-mx-design

External components:
WAQI API: source of data through a JSON API, it is limited to 1000 requests per second.
Twitter: Platform where a "Twitter Publisher" lambda would post tweets.
Other: Any other platform(like sms, email, etc..) that would require it's own lambda or mechanism in order to send in notifications.
Owned components:
WAQI CityFeed Lambda: Triggered every 5 minutes by a programmatic Cloudwatch event, This lambda performs one or more GET requests to the WAQI API to obtain data for a single city feed. If a city has N air stations collecting data, the lambda would perform 10 requets(one per station) to gather complete data for such city. Data will be packed in a single JSON object defined by an ownder DTO and store it on DynamoDB(Feed Stream).

DynamoDB Airquality Table(with feed Stream): will serve as delivery mechanism for raw city feed data obtained by WAQI CityFeed Lambda. They way it works is that as a DynamoDB database, in can trigger events when a determined record changes. This is done by using a unique Key value supported by DTO.

Feed Processor Lambda: consumes CityFeed Streams event changes and retrieves feed value from DynamoDB, then processes them to produce a Notification object. Notification object which contains the final notification message. Feed Processor Lambda will publish this to one or more SNS topics for publishing through different delivery methods. Feed Processor Lambda also applies validation and rules to determine if a notification is suitable to be sent within a channel. For example. If notification is to be sent through Twitter via it's SNS topic, the notification sent through SNS will be within the character limit of such platform, and might be published at a specific frequency to prevent spam(as defined by such platform).

Publisher SNS Topics: each publisher sns topics represents a delivery mechanism of a notification, as such a Twitter publisher SNS topic should be consumed by a subscriber(lambda) capable of delivering the message to the Twitter platform. This pattern allow extension of other specialized delivery mechanisms.

Publisher Lambdas: a publisher lambda funcions consumes a designed SNS topic, to obtain the notification message and executes the logic to deliver it to it's final recipient. An example of a publisher Lambda, is a Twitter Publisher lambda, which should be capable of taking any message received through the SNS topic, and publish it directly on the Twitter platform, for instance, through a "tweet" of a determined account.

End-to-End flow of notifications sequence diagram
airQuality-mx-sequence-diagram v2

Data structures
Sample WAQI API /feed/:city response
{
    "status": "ok",
    "data": {
        "aqi": 33,
        "idx": 391,
        "attributions": [
            {
                "url": "http://sinaica.inecc.gob.mx/",
                "name": "INECC - Instituto Nacional de Ecolog&iacute;a y Cambio Clim&aacute;tico",
                "logo": "Mexico-INECC.png"
            },
            {
                "url": "https://waqi.info/",
                "name": "World Air Quality Index Project"
            }
        ],
        "city": {
            "geo": [
                20.680450840176,
                -103.39873310432
            ],
            "name": "Vallarta, Guadalajara, Mexico",
            "url": "https://aqicn.org/city/mexico/guadalajara/vallarta"
        },
        "dominentpol": "o3",
        "iaqi": {
            "co": {
                "v": 2.1
            },
            "h": {
                "v": 11.3
            },
            "no2": {
                "v": 5.8
            },
            "o3": {
                "v": 33
            },
            "p": {
                "v": 845
            },
            "pm10": {
                "v": 21
            },
            "t": {
                "v": 33.1
            },
            "w": {
                "v": 5
            },
            "wg": {
                "v": 13
            }
        },
        "time": {
            "s": "2020-04-09 19:00:00",
            "tz": "-05:00",
            "v": 1586458800
        },
        "debug": {
            "sync": "2020-04-10T09:26:23+09:00"
        }
    }
}
CityFeed DTO definition
CityFeed.cs source code

Note: it was decided that specific structures in this project a not part of this high level design.

Implementation plan
See assumptions I'm just one developer, so I'll keep this simple.

Complete everything -> days
Never surrender -> weeks
Publish process on yotube -> not even god knows