# Welcome to remind-o-matic!      <img src="https://github.com/arizz96/remind-o-matic/blob/master/mockup/Ico-RemindOMatic.png" width="60" height="60" align="center" />

Remind-o-matic is an application that helps people to remind forgotten memories like places or events where they went.
It starts asking you some informations about what's in your mind; starting from these points, it will propose you some possible alternatives, following you in the remember process.

For Example...
During our lifetime, we live a lot of beautiful experiences that, GODDAMMIT, will be forget. For example, we surely remember a very nice day at the park, when we were young, but we obviously forgot where that park is and with which friends we shared that moment.

Remind-o-matic will help you to find out these informations, asking you few questions about places, music, time and anything else that you can remember about the fact.

## Main features
### First release
* recognize what users say (Dialogflow)
* advise users with helpful information based upon current context
* interact in conversational language
### Final release
* query third-party services to gain more information (Facebook, Spotify, Tripadvisor, ...)
* save users' history and use it for successive scenarios
* expose public APIs
* share memories on socials
* interact with voice control

## Mockup

https://youtu.be/1hR63cO8XLQ

## Demo

https://remind-o-matic.herokuapp.com

This first demo is able to recognize simple information, such as cities, dates, general places (restaurants, parks, bar, ecc...), and so on.

So when the user sends a message to remind-o-matic, the bot answers by listing the relevant information it has found.
In addition, to give an idea of the final objective we want to achieve, if the user send a message to remind-o-matic containing a general place and a city (Es.: "Ero in un bar a Verona"), the bot answers by listing the first 3 places he has found near the city.


## Validation strategy
We have gathered informations with personal interviews and a public questionnaire.
We ask to the 34 people if they will use a service like remind-o-matic; the results are shown in the following chart:

<img src="https://github.com/arizz96/remind-o-matic/blob/master/mockup/chart.png" align="center" />

## Acceptance strategy
When the application can't go further on the memory recognition, it will ask the user to validate the results given. The user can edit the result and give a feedback about his experience with our application.

## Final users
Our application can be used by everyone wants to remember a certain event about his past, or by everyone wants to find a place or an event without knowing all the details.

## Organization and user stories

https://waffle.io/arizz96/remind-o-matic

### Components:
* Alessandro Rizzo   (178182) Backend Developer
* Leonardo Dal Ronco (177928) DialogFlow & DB master
* Giulio Pellizzari  (178052) Backend Developer
* Domenico Stefani   (178495) Frontend Developer
* Matteo Tadiello    (180008) Frontend Developer

### Branching strategy:
We have a `master` branch that contains production code and `develop` that is used for testing purposes. We will create a new branch for every feature or fix, named respectively `feature/<name>` and `fix/<name>`.

### Communication:
We use a Telegram group to quickly interact with each other and waffle.io for tasks organization and schedule.

## How remind-o-matic works

### Conversational flow

To keep the flow of the conversation, we need to know the information that the user has entered so far; for this reason, we keep track of the "state" in which the user is located.
This image shows the flow of states that the user assumes during the conversation with the bot.
From the state in which the user is located, the bot can understand what kind of information has been inserted so far, and therefore is able to formulate the next question / answer accordingly.

<img src="https://github.com/arizz96/remind-o-matic/blob/master/mockup/flow.png" align="center" />