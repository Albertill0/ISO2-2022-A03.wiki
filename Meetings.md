Welcome to the ISO-2-A1-03 wiki!

# 16/10/2021

We meet for the first time. We have **read the requested project** to understand what we are asked to do. We must develop an artifact of software for **SESCAM** that will provide some utilities to several users. We had clearly read that we will implement some restrictions to avoid some functionalities to specific users.

The requested software must have information control about **diseases, medicines, states of patients, vaccinating campaigns, vaccines provided to people, control on information campaigns**, all of that following the requested user requirements and having control on those databases that contain the organized information. In addition, to control people we will control every pacient state. Therefore, to control information campaigns the software will provide some specific data and special analysis to the user. To conclude, we analized cases for the team's planning.

# 22/10/2021

For the second meeting we have had, we have **reviewed the user requirements** we have at the moment. As they were inappropiate formulated, we rewrote the document to correct them and add some requirements we missed.
 
# 28/10/2021
For today's meeting we touched several points:

-We agreed on that in order to alert a contact (which would have priority 10) , it depends on the modification of the state of a person. That means if person is positive on some disease, it will have to contact all persons that were with positive person.

-We arranged some conclusion about the list of patients. It should be imported from and external agent, so we decide to delete to use cases: add a patient and delete a patient (Those requirements don't depend on us).

-At First we had created two use cases that were 'Add a vaccine' and 'Delete a vaccine', but after having a good reading comprehension we only have one use case related to adding a 'record vaccine supply'. Its because of we are going to manage the supplies of a vaccine, we are not going to add a new vaccine or delete an existing one as this is not part of what we are required to do. Something similar happened to 'Modify campaign' use-case, that was eliminated as we were not asked to implement such a thing.

-We concluded about the priority of each requirement, and the criterial applied is the next one:
* The most important action that you have to do is logging to the system.
* Then use-cases related to the addition of something to the system will have more priority than others.
* The next one are use-cases related to 'modify something'.
* For last but not least, the possibility of deleting or consulting something, that have the same priority.

-We debated about establishing the same priority for those cases that could be done independently one from another. For instance, we have 'List the diseases' and 'add a campaing', these two uses cases are totally independent, so we could have establish the same priority, but we decide to choose different priotities because we want finish each task before starting other.
 
-We ended the priority table.We obtained an estimation of hours that will take all use-cases in total. The estimation obtained is **about 560 hours**.


-We estimated costs as we said at iteration 0. As every person has a cost of 25 €/h and the estimated amount of hours is 560, the cost for the project is 14.075 euros. We should take into account costs of iteration 0 and last iteration (a sum of around 3.000 euros).

