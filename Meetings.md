Welcome to the ISO-2-A1-03 wiki!

# 16/10/2021

We meet for the first time. We have **read the requested project** to understand what we are asked to do. We must develop an artifact of software for **SESCAM** that will provide some utilities to several users. We had clearly read that we will implement some restrictions to avoid some functionalities to specific users.

The requested software must have information control about **diseases, medicines, states of patients, vaccinating campaigns, vaccines provided to people, control on information campaigns**, all of that following the requested user requirements and having control on those databases that contain the organized information. In addition, to control people we will control every pacient state. Therefore, to control information campaigns the software will provide some specific data and special analysis to the user. To conclude, we analized cases for the team's planning.

# 22/10/2021

For the second meeting we have had, we have **reviewed the user requirements** we have at the moment. As they were inappropiate formulated, we rewrote the document to correct them and add some requirements we missed.
 
# 28/10/2021
For today's meeting we touched several points:

-We arranged some conclusion about the list of patients. It should be imported from and external agent, so we decide to delete to use cases: add a patient and delete a patient (Those requirements don't depend on us).

-At first we created two use-cases that were 'Add a vaccine' and 'Delete a vaccine', but after having another reading we realized that we only have one use-case related to adding a 'record vaccine supply'. That is because we are going to manage the supplies of vaccines, we are not going to add a new vaccine or delete an existing one as this is not part of what we are required to do.

-We concluded about the priority of each requirement, and the criterial applied is the next one:
* The most important action that we have to do is accessing to the system(FR1).
* Then use-cases related to the addition of something to the system will have more priority than others.
* The next one are use-cases related to 'modify something'.
* For last but not least, the possibility of deleting or consulting something, that have the same priority.

-We debated about establishing the same priority for those cases that could be done independently one from another. For instance, we have 'List the diseases' and 'add a campaing'. These two uses cases are totally independent, so we could have established the same priority. But we decided to choose different prioties because we see the project divided in different tasks(diseases, campaings, patients, vaccines and statistics) and we want to finish each task before starting another.

-We agreed on that alerting a contact (FR10) depends on the modification of the state of a person(FR9). WHich means that if a person is positive on some disease, it will have to contact all persons that were with positive person. So FR9 has a higher priority than FR10.
 
-We ended the priority table and we obtained an estimation of hours that will take all use-cases in total. The estimation obtained is **about 560 hours**.


-We estimated costs as we said at iteration 0. As every person has a cost of 25 €/h and the estimated amount of hours is 560, the cost for the project is 14.075 euros. We should take into account costs of iteration 0 and last iteration (a sum of around 3.000 euros).

# 05/11/2021
For today's session we spent some time at creating the needed diagrams to persist on our project. All requirements stated at iteration 0 were included in a **requirement diagram**. Then we decided to create the **use-case diagram** defining all actors that take part in the project as well as every use-case functionality they carry out. All diagrams were added to a new page [Visual Paradigm](https://github.com/Albertill0/ISO2-2022-A03/wiki/VISUAL-PARADIGM) dedicated exclusively to Visual Paradigm files, where we link every diagram done.


# 19/11/2021
We met to keep up working on the project. Not all integrants of the team assisted to the meeting. We have decided to spend a bit more time in the requirements stage to reduce the risks of having a failure in that step. Just in case of real need, we have the option to work in groups for the use-case developing but this option will be considered only as a last option. Although, we will assign all use-cases to the team members so each integrant will be in charge of developing two use-cases.
We focused on planning the overlapping of use-cases. To achieve that overlapping, an excel chart was produced according to the RADIT model so we get the most accurate approximations for use-case modeling. Each box in the chart represent four hours of working.

As we satated in the iteration0 document, we identified different parts and assigned priorities depending on those parts (e.g a part would be adding a disease, modifying it, deleting it; another part would be creating and modifying campaigns; etc...) so, this way, we could not start with a part without finishing a previous part before. Today, we realized this would lead to a lot of delay. So we discarded this option and we decided to assign priorities in a most efficient way that it is explained in the iteration0 document.

As plannification was finished, we distributed each use case in a way that you can observe in the Excel file. So, we stated that there will not be more group meeting by now and everybody will work individually on doing its iterations. 

However, to establish a control about how everybody is going with their work, we decided to do a control meeting more or less on 06/12/2021

# 06/12/2021
The whole team has reunited today. We discussed about the different use-cases done by the diferent teams, first decision has been to name the classes equally as we didn't called them the same. We have been discussing about all the use-cases fixing some minor issues

# 13/12/2021 

In today's session  during the presential lesson we have adopted the following changes:
* Reviewing and editing the corresponding sections of the Wiki, remodeling all Iteration 0, that was linked in a document. Work done by Alberto Quintana and Andrés Castellanos
* Reviewing and editing all diagrams of all uses cases. Work done by Carlos Pulido and Alejandro Gálvez.

# 14/12/2021 

Carlos and Alejandro did a meeting to fix some of the diagrams that they could not finish last day and to fix some minor errors in some use-cases implementations.
Also, as we realized on 13th that we had made mistakes doing Pull&Requests, they tried to fix these errors, however, their inexperience on Github lead us to more errors so they decided to wait until next day and ask the teacher for any tip.

# 15/12/2021 

Today we had a meeting during lab session to try to fix those errors we mentioned yesterday.
Finally, we decided that it was better to delete all branches created for any iteration and create them again to eventually do all Pull&Requests in their correct way.
We also realized that we had commited some errors on issues as some people did not close them when they were due to and we also had created some of them by error.
Same happened here with projects.
