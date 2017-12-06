Below, the **link** to the **first Remind-o-matic release**:

https://remind-o-matic.herokuapp.com

## Features
The first Remind-o-matic release aims to bring back **forgotten places** in the user's mind.
To do that, the application:
* recognizes what users say
* interacts in conversational language
* advises users with helpful information based upon current context

### What do we mean by "place"?
By the term "place" we mean any point of interest (POI) that can be identified by the maps; it might seem like a general definition, but the strength of Remind-o-matic is right here. In fact, the app can identify any type of place (POI), such as:
* places where the user has been to have lunch / dinner, or simply to have a coffee: restaurants, pizzerias, bars, etc ...
* museums, parks, green areas where the user has spent Sunday afternoons
* schools / universities where the user attended when he was young
* and so on...

## How Remind-o-matic works

### Like a person

Remind-o-matic guides the user through a conversational question-answer flow; during the conversation, Remind-o-matic will try to extrapolate as much information as possible from the user, asking him for example if he remembers the city where the place he had forgotten was, if he remembers some other place nearby, and so on.

### Use of user information
Every time the application succeeds in intercepting information useful for the recognition of the place, it conducts research interfacciandosi with the maps; after which, it offers the user a list of possible places similar to those searched by the user.

### End of the conversation

The search for the place ends when the user finally remembers the place he forgot, or when the information obtained so far is too few to identify the place, and the user can no longer remember anything

### Conversational flow

To keep the flow of the conversation, we need to know the information that the user has entered so far; for this reason, we keep track of the "state" in which the user is located.

This image shows the flow of states that the user assumes during the conversation with the bot.

From the state in which the user is located, the bot can understand what kind of information has been inserted so far, and therefore is able to formulate the next question / answer accordingly.

<img src="https://github.com/arizz96/remind-o-matic/blob/master/mockup/flow.png" align="center" />


* **First**: at the beginning, Remind-o-matic needs to know the city / region / country and the type of POI (bar, park, museum, school, restaurant, ...) we are looking for. Without this basic information, the application can not continue.
* **Confirm**: As soon as Remind-o-matic has the basic information, immediately conduct a first search, looking for the main POIs in the city / region / state indicated. After that, it shows the user the results obtained, and asks him if the POI he is looking for is one of these.
  * In the lucky case in which the user immediately finds what he is looking for, he switches to the state of End.
* **Forward**: If the POI that the user is trying to remember does not fall into those found by the application, Remind-o-matic begins to ask if he remembers nearby POIs that might help find what he is looking for.
* **Near**: Whenever the user enters a place nearby (eg: "it was near a park"), Remind-o-matic shows a list of places, from which the user will have to select if the place in the vicinity is one of those shown in the list.
  * If the place in the vicinity is among those shown in the list, then it will return to the state of Confirm (so with the information collected so far Remind-o-matic will propose a new POI to the user).
  * Otherwise, it will return to the forward state (so you will be asked if he remembers what was nearby)
* **Final Confirm**:
* **End**:
* **Sorry**: