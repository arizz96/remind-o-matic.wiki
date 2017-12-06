## First Release

https://remind-o-matic.herokuapp.com

The first release of remind-o-matic 

This first demo is able to recognize simple information, such as cities, dates, general places (restaurants, parks, bar, ecc...), and so on.

So when the user sends a message to remind-o-matic, the bot answers by listing the relevant information it has found.
In addition, to give an idea of the final objective we want to achieve, if the user send a message to remind-o-matic containing a general place and a city (Es.: "Ero in un bar a Verona"), the bot answers by listing the first 3 places he has found near the city.

## How remind-o-matic works

### Conversational flow

To keep the flow of the conversation, we need to know the information that the user has entered so far; for this reason, we keep track of the "state" in which the user is located.
This image shows the flow of states that the user assumes during the conversation with the bot.
From the state in which the user is located, the bot can understand what kind of information has been inserted so far, and therefore is able to formulate the next question / answer accordingly.

<img src="https://github.com/arizz96/remind-o-matic/blob/master/mockup/flow.png" align="center" />