# Welcome to Remind-o-matic!      <img src="https://github.com/arizz96/remind-o-matic/blob/develop/public/img/bot-icon.png" width="60" height="60" align="center" />

Remind-o-matic is an application that helps people to remind forgotten memories like places or events where they went.
It starts asking you some informations about what's in your mind; starting from these points, it will propose you some possible alternatives, following you in the remember process.

For Example...
During our lifetime, we live a lot of beautiful experiences that, GODDAMMIT, will be forget. For example, we surely remember a very nice day at the park, when we were young, but we obviously forgot where that park is and with which friends we shared that moment.

Remind-o-matic will help you to find out these informations, asking you few questions about places, music, time and anything else that you can remember about the fact.

# Summary
### <a href="#features">Main features</a>
#### <a href="#first">First release</a>
#### <a href="#final">Final release</a>
### <a href="#mock">Mockup</a>
### <a href="#validation">Validation strategy</a>
### <a href="#acceptance">Acceptance strategy</a>
### <a href="#users">Final users</a>
### <a href="#organization">Organization and user stories</a>
#### <a href="#waf">Waffle</a>
#### <a href="#components">Components:</a>
#### <a href="#branch">Branching strategy:</a>
#### <a href="#communication">Communication:</a>

## <a name="features">Main features</a>
### <a name="first">First release</a>
* recognize what users say
* interact in conversational language
* advise users with helpful information based upon current context

### <a name="final">Final release</a>
* query third-party services to gain more information (Facebook, Spotify, Tripadvisor, ...)
* save users' history and use it for successive scenarios
* expose public APIs
* share memories on socials
* interact with voice control

## <a name="mock">Mockup</a>
Below, the link to the first Remind-o-matic mockup:

https://youtu.be/1hR63cO8XLQ

## <a name="validation">Validation strategy</a>
We have gathered informations with personal interviews and a public questionnaire.
We ask to the 34 people if they will use a service like Remind-o-matic; the results are shown in the following chart:

<img src="https://github.com/arizz96/remind-o-matic/blob/master/mockup/chart.png" align="center" />

## <a name="acceptance">Acceptance strategy</a>
When the application can't go further on the memory recognition, it will ask the user to validate the results given. The user can edit the result and give a feedback about his experience with our application.

## <a name="users">Final users</a>
Our application can be used by everyone wants to remember a certain event about his past, or by everyone wants to find a place or an event without knowing all the details.

## <a name="organization">Organization and user stories</a>

### <a name="waf">Waffle</a>
Below, the link to Waffle, to view all the project issues :

https://waffle.io/arizz96/remind-o-matic

### <a name="components">Components:</a>
* Alessandro Rizzo   (178182) Backend Developer
* Leonardo Dal Ronco (177928) DialogFlow & DB master
* Giulio Pellizzari  (178052) Backend Developer
* Domenico Stefani   (178495) Frontend Developer
* Matteo Tadiello    (180008) Frontend Developer

### <a name="branch">Branching strategy:</a>
We have a `master` branch that contains production code and `develop` that is used for testing purposes. We will create a new branch for every feature or fix, named respectively `feature/<name>` and `fix/<name>`.

### <a name="communication">Communication:</a>
We use a Telegram group to quickly interact with each other and waffle.io for tasks organization and schedule.
