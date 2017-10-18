# Welcome to remind-o-matic!

Remind-o-matic is an application that helps people to remind forgotten memories.
It starts asking you some informations about what's in your mind; starting from these points, it will propose you some possibile alternatives.

During our lifetime, we live a lot of beautiful experiences that, GODDAMIT, will be lost. For example, we surely remember a very nice day at the park, when we were young, but we obviously forgot where that park is and with which friends we shared that moment.

Remind-o-matic will help you to find out these information, asking you few questions about places, music, time and anything else that you can remember about the fact.

## Main features
### First release
* recognize what users say
* advise users with helpful information based upon current context
* interact in conversational language
### Final release
* query third-party services to gain more information (Facebook, Spotify, Tripadvisor, ...)
* save users' history and use it for successive scenarios
* expose public APIs
* share memories on socials

## Mockup
https://youtu.be/jcT9Mt9wPYU

## Acceptance strategy
When the application can't go further on the memory recognition, it will ask the user to validate the results given. The user can edit the result and give a feedback about his experience with our application.

## Final users
Our application can be used by everyone wants to remember a certain event about his past.

## Organization
https://waffle.io/arizz96/remind-o-matic

### components:
* Alessandro Rizzo   (178182)
* Leonardo Dal Ronco (177928)
* Giulio Pellizzari  (178052)
* Domenico Stefani   (178495)
* Matteo Tadiello    (180008)

### branching strategy:
We have a `master` branch that contains production code and `develop` that is used for testing purposes. We will create a new branch for every feature or fix, named respectively `feature/<name>` and `fix/<name>`.

### communication:
We use a Telegram group to quickly interact with each other and Asana for tasks organization and schedule.

### user stories:

<div class="tg-wrap"><table>
  <tr>
    <th>Id<br></th>
    <th>Name</th>
    <th>User Story</th>
    <th>How-To-Demo</th>
    <th>Importance</th>
    <th>Estimate</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Chiedere aiuto per ricordare</td>
    <td>Come utente del sistema, voglio poter chiedere<br>di essere aiutato a ricodare un particolare evento</td>
    <td>Essendo nella home della web application, devo poter scrivere un<br>messaggio con la mia richiesta e inviarlo al bot. </td>
    <td>2</td>
    <td>3</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Ricevere risposta</td>
    <td>Come utente del sistema, voglio poter ricevere<br>una risposta coerente alla mia richiesta</td>
    <td>Avendo già scritto un messaggio di senso compiuto al bot, il bot<br>deve rispondermi in Italiano conversazionale</td>
    <td>1</td>
    <td>5</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Ottenere feedback su di una<br>richiesta non soddisfacibile</td>
    <td>Come utente del sistema, voglio poter ricevere<br>un feedback se la richiesta che ho fatto al bot è<br>scritta in maniera incomprensibile o non è <br>soddisfacibile</td>
    <td>Avendo già iniziato una discussione con il bot e avendo inviato <br>una richiesta scorretta, il bot deve rispondermi con un messaggio<br>di errore chiedendo di riformulare la richiesta.</td>
    <td>3</td>
    <td>2</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Chiedere info</td>
    <td>Come utente del sistema, voglio poter chiedere<br>al bot di ricordarmi le sue funzionalità</td>
    <td>Avendo già iniziato una conversazione con il bot, se scrivo un<br>messaggio contente la parola chiave /help voglio poter ricevere<br>informazioni sulle funzionalità dell'applicazione.</td>
    <td>5</td>
    <td>1</td>
  </tr>
</table></div>