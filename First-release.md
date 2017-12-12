# Summary
### <a href="#application">Remind-o-matic: the application</a>
#### <a href="#heroku">Remind-o-matic on Heroku</a>
#### <a href="#apiary">API Documentation on Apiary</a>
### <a href="#features-first">Features</a>
#### <a href="#place" style="margin.left:5px">What do we mean by "place"?</a>
### <a href="#remind-works">How Remind-o-matic works</a>
#### <a href="#person">Like a person</a>
#### <a href="#use-information">Use of user information</a>
#### <a href="#end-conversation">End of the conversation</a>
#### <a href="#conversational">Conversational flow</a>
#### <a href="#app-workflow">Application workflow</a>
#### <a href="#keywords">Dialogflow: get keywords from a text</a>

## <a name="application">Remind-o-matic: the application</a>

### <a name="heroku">Remind-o-matic on Heroku</a>
Below, the link to the **first Remind-o-matic release**, deployed on Heroku:

https://remind-o-matic.herokuapp.com

### <a name="apiary">API Documentation on Apiary</a>

Below, the link to the **Remind-o-matic API Documentation**, developed on Apiary:

https://remindomatic1.docs.apiary.io/#reference

## <a name="features-first">Features</a>
The first Remind-o-matic release aims to bring back **forgotten places** in the user's mind.
To do that, the application:
* recognizes what users say
* interacts in conversational language
* advises users with helpful information based upon current context

### <a name="place">What do we mean by "place"?</a>
By the term "place" we mean any point of interest (POI) that can be identified by the maps; it might seem like a general definition, but the strength of Remind-o-matic is right here. In fact, the app can identify any type of place (POI), such as:
* places where the user has been to have lunch / dinner, or simply to have a coffee: restaurants, pizzerias, bars, etc ...
* museums, parks, green areas where the user has spent Sunday afternoons
* schools / universities where the user attended when he was young
* and so on...

## <a name="remind-works">How Remind-o-matic works</a>

### <a name="person">Like a person</a>

Remind-o-matic guides the user through a conversational question-answer flow; during the conversation, Remind-o-matic will try to extrapolate as much information as possible from the user, asking him for example if he remembers the city where the place he had forgotten was, if he remembers some other place nearby, and so on.

### <a name="use-information">Use of user information</a>
Every time the application succeeds in intercepting information useful for the recognition of the place, it conducts research interfacing itself with the maps; after which, it offers the user a list of possible places similar to those searched by the user.

### <a name="end-conversation">End of the conversation</a>

The search for the place ends when the user finally remembers the place he forgot, or when the information obtained so far is too few to identify the place, and the user can no longer remember anything

### <a name="conversational">Conversational flow</a>

To keep the flow of the conversation, we need to know the information that the user has entered so far; for this reason, we keep track of the "state" in which the user is located.

This image shows the flow of states that the user assumes during the conversation with the bot.

From the state in which the user is located, the bot can understand what kind of information has been inserted so far, and therefore is able to formulate the next question / answer accordingly.

<img src="https://github.com/arizz96/remind-o-matic/blob/master/public/img/flow.gif" align="center" />


* **First**: at the beginning, Remind-o-matic needs to know the city / region / country and the type of POI (bar, park, museum, school, restaurant, ...) that the user is looking for. Without this basic information, the application can not continue.
* **Confirm**: As soon as Remind-o-matic has the basic information, immediately conducts a first search, looking for the main POIs in the city / region / state indicated before. After that, it shows the user the results obtained, and asks him if the POI he is looking for is one of these.
  * In the lucky case in which the user immediately finds what he is looking for, he switches to the state of End.
* **Forward**: If the POI that the user is trying to remember does not fall into those found by the application, Remind-o-matic begins to ask if he remembers nearby POIs that might help find what he is looking for.
* **Near**: Whenever the user enters a place nearby (eg: "it was near a park"), Remind-o-matic shows a list of places, from which the user will have to select if the place in the vicinity is one of those shown in the list.
  * If the place in the vicinity is among those shown in the list, it will be collected in the DB, and the user will return to the Forward state.
  * Otherwise, it will simply return to the Forward state (so you will be asked if he remembers what was nearby)
* **Final Confirm**: When the user no longer remembers anything else, a last search is made with all the information collected so far, the results of this search are shown to him, and he is asked to confirm or not the place he has forgotten.
  * If he managed to remember the forgotten place, then he goes to the End state
  * Otherwise, switch to the state of Sorry.
* **End**: If we have reached this state, it means that the user has managed to remember the forgotten place; therefore, the conversation ends.
* **Sorry**: If we have reached this state, it means that the user has NOT been able to remember the forgotten place, due to the lack of information supplied by him; even here, the conversation ends

### <a name="app-workflow">Application workflow</a>
But let's take a closer look at how the application works.
The Remind-o-matic workflow is shown below:

<img src="https://github.com/arizz96/remind-o-matic/blob/master/public/img/application_flow.gif" align="center" />

1. The user interacts with the application frontend by typing the message to be sent to Remind-o-matic in the appropriate bar.
2. When the message is ready, and the user presses the "Send" key, the text of the message is sent to the application backend.
3. Before carrying out any processing, the backend must extract the key information contained in the text of the message: for this it sends a request to Dialogflow, which will parse the user's message, thus obtaining the key information contained in the text.
4. Once this parsing is done, Dialogflow will return this key information to the Remind-o-matic backend.
5. At this point, the backend will be able to process the key information that was contained in the text, understanding how the dialogue is proceeding and how the flow of the dialogue is moving.
6. Depending on the needs dictated by the point in which the dialogue is, the backend can enter the conversation data in the DB, or...
7. The backend can perform a query to the DB, asking to return certain data concerning the history of the conversation with the user.
8. Now that the backend has information about the last message and about the conversation history, it may decide to make a call to the maps APIs to get information about the POIs.
9. Maps respond with information on POIs.
10. The backend communicates the response to the frontend, which may also include information on POIs obtained from the maps.
11. The frontend shows to the user the answer sent by the bot.

### <a name="keywords">Dialogflow: get keywords from a text</a>
When the user sends a message to Remind-o-matic, the application must be able to extract the key information contained in the message text.
This is a crucial point for the operation of the application: recognizing the keywords at the right time allows us to understand if the user wants to communicate information about a city, a POI, a choice, and so on.
To derive this key information, Remind-o-matic uses **Dialogflow**. Dialogflow is a platform that, once properly trained, allows you to recognize and interpret the value of certain keywords within a text.
In short, to perform the DialogFlow training, we have inserted, for each "type" of key information that the user can insert (places, POI), typical sentences that the user will most likely write when he has to communicate such information to us, indicating to Dialogflow the position of the key information within the sentence.
Once this is done, Dialogflow is ready to be used: therefore, once a text is fed to it, the platform automatically extracts the key information.

## Acceptance test
Per verificare il grado di soddisfazione degli utenti nell'uso di Remind-o-matic, è stato chiesto loro di compilare un form dopo aver provato ad utilizzare l'applicazione. Dai risultati del form è emerso che:
* L'applicazione svolge la sua funzionalità di riconoscere POI dopo aver recuperato diverse informazioni dall'utente.
* Il flusso da noi imposto per la conversazione con il bot limita in parte le varie sfaccettature che può assumere una conversazione.
Nel complesso, gli utenti si ritengono comunque soddisfatti delle funzionalità offerte dall'applicazione.

## Known bugs
A causa della difficoltà di gestione di una conversazione più "umana" possibile con l'utente, siamo stati costretti a sviluppare un grafo che dettasse determinati vincoli sulle strade che la conversazione poteva assumere. Per questo l'utente si trova "guidato" lungo quasi tutta la fase conversazionale; tuttavia, per un progetto di questo tipo, l'imposizione di una sorta di logica conversazionale ci è parsa la soluzione migliore e più efficace.
