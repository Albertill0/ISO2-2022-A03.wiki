**In this page, we are going to cover the different iterations that we are developing. Each use case will be realized into one and only one iteration.**

# INTRODUCTION / ASSUMPTIONS

* The developing team is composed of **6 persons with simillar skills and knowledge**(so fragmentation can be reduced by assigning tasks to various resources).
* Every worker has similar skills, knowledge and competence. As a result every worker will have the **same cost: 25€/h**.
* Each of the members will work 40 hours per week.
* The Life cycle that will be used is a combination of **iterative and incremental** (the development methodology is **UDP)**.
* We estimate we will need **more less 2 months** to finish the proyect. The deadline will be **December 23th**.
* We are going to use **MySQL database** for storing all the data related with the proyect as we have previously experience with MYSQL Workbench.
* The programming language used will be java 8.
* **Visual Paradigm** will be really useful for the **project management** as it will allow us to generate different diagrams and generate code automatically, so a lot of time and for hence cost will be saved.

# INCEPTION PHASE
## Iteration 0

In this phase we are going to define the basic goals of the project. This phase will have a **cost of 1000€**.

First of all, it is neccessary to know __all__ the functional requirements. 
Once known the funcitonal requireents, it will be assimilated to one or several use case; an **estimation of the efforts** to achieve the results for the various disciplines (RADIT) will be produced; After that, we will **prioritize** the different **use cases** in order to do a table containing the priorities and the estimated effort for **every software engineering discipline** (RADIT).

### Requirements

* FR1. _Authentication_
* FR2. _Add a disease_ to SESCAM database
* FR3. _Modify a disease_ of the SESCAM database
* FR4. _Delete a disease_ to SESCAM database
* FR5. _List the diseases_ of the SESCAM database
* FR6. _Add a campaign_
* FR7. _Delete a campaign_
* FR8._ List the catalog_ of campaign
* FR9. _Modify the state_ of a person
* FR10. _Alert relatives_ of a contact
* FR11. _Record vaccine supply_
* FR12. _Consult statistics_ about diseases, patients, vaccination campaign and vaccine

Considerations regarding requirements capture: 
* We arranged some conclusions about the **list of patients**. It should be **imported from and external agent**, so we decided to delete to use cases: add a patient and delete a patient (Those requirements don't depend on us).
* At first we created two use-cases that were 'Add a vaccine' and 'Delete a vaccine', but after having another reading we realized that we only have one use-case related to adding a **'record vaccine supply'**. That is because we are going to manage the supplies of vaccines, we are not going to add a new vaccine or delete an existing one as this is not part of what we are required to do.
* Same happened here with **Modify a campaign**, we are not required to do that so we deleted that FR.

### Calendar

#### Hours Estimation

Hours are estimated taking into account that:
> 1. **Implementation** is usually the most tedious part and the one that takes more hours followed by the **design**.
> 2. **Analysis** and **testing** takes more or less the same hours.
> 3. Finally the one about **requirements**, takes less hours.

However, we know that the **first stages** (mainly requirements and analysis) are the **most important** and hardest ones, as any **failure** here will **carry** a bad implementation about what the customer demanded, causing economic losses.

So, we have some options to fix this problem: 
> 1. **Spending a bit more time** than we estimated on these firsts stages(so maybe a pair of hours would be added to each UC.
> 2. **Working in groups** specially here.
> 3. Both

Finally, we have **made the decision** of **spending a bit more time** in the requirements stage to **reduce the risks** of having a failure in that step.

#### Assignation Of Priorities

In order to establish each priority we concluded that the criteria applied is the next one:

##### Identidication of different **Use Cases** (UC)
> 1. Authentication (UC1)
> 2. _Managing diseases_ (UC2, UC3, UC4, UC5) 
> 3. _Managing campaigns_ (UC6, UC7, UC8)
> 4. _Managing states of persons_ (UC9, UC10)
> 5. _Managing vaccine supply_ (UC11)
> 6. _Managing statistics_ (UC12)

##### Use Case Diagram

[![Use-Case-Diagram.png](https://i.postimg.cc/CLD669S2/Use-Case-Diagram.png)](https://postimg.cc/PPX4C3Lb)

##### How do we establish priorities?
> * Those related to the addition of something to the system, like **adding a disease** (UC2), **adding a campaign** (UC3) or the **state of a person** (UC9) will have more priority than others.
> * The next one are use-cases related to modify something like UC3.
> * **Last but not least**, the possibility of deleting or consulting something, has the same priority.

##### Conclusions
> * Obviously accessing the system (UC1) is the main requirement that must be implemented and will have the highest priority.
> * UC2, UC6 and UC9 are on the second-tier because they are independent.
> * UC3, UC4 and UC5 **depends** on UC2.
> * UC7 and UC8 **depends** on UC6.
> * Alerting a contact (UC10) **depends on** Modifying the state of a person (UC9), so it will have a **lower priority** as we need to implement the former one.
> * **Consult the statistics** (UC12) is the use case with the **lowest priority** as it will depend on the others.

##### Priorities Table


| Requirement |   UC  | Priority | Reqs | Analysis | Design | Implementation | Testing | Hours x UC |
|:-----------:|:-----:|:--------:|:----:|:--------:|:------:|:--------------:|:-------:|:----------:|
|     FR1     |  UC.1 |     1    |   5  |     6    |   16   |       25       |    6    |     58     |
|     FR2     |  UC.2 |     2    |   6  |     8    |   19   |       22       |    7    |     62     |
|     FR3     |  UC.3 |     3    |   5  |     6    |   14   |       22       |    4    |     51     |
|     FR4     |  UC.4 |     4    |   4  |     5    |   12   |       19       |    5    |     45     |
|     FR5     |  UC.5 |     4    |   4  |     5    |   12   |       20       |    4    |     45     |
|     FR6     |  UC.6 |     2    |   5  |     6    |   13   |       18       |    5    |     47     |
|     FR7     |  UC.7 |     4    |   4  |     5    |   12   |       17       |    4    |     42     |
|     FR8     |  UC.8 |     4    |   4  |     5    |   13   |       16       |    4    |     42     |
|     FR9     |  UC.9 |     2    |   5  |     6    |   14   |       15       |    5    |     45     |
|     FR10    | UC.10 |     3    |   6  |     7    |   15   |       20       |    7    |     55     |
|     FR11    | UC.11 |     2    |   5  |     6    |   14   |       18       |    5    |     48     |
|     FR12    | UC.12 |     5    |   6  |     7    |   14   |       16       |    4    |     47     |
|             |       |          |      |          |        |                |         |  **587**   |


After identifying the requirements and doing the table with the priorities we get **587 hours in total** for developing the whole project.
The cost of doing the use cases will be up to **14.675 euros(25*587)**.
So, adding this to the cost of doing the **initial iteration(1000€)** plus the cost of the **last iteration (2000€)**, we get the cost of the **whole project is 17,675€**.

#### RADIT discipline - color map and Calendar

[![RADIT.png](https://i.postimg.cc/1zy0Bj3D/RADIT.png)](https://postimg.cc/rDYtFgWp)

We have made a calendar so we can **keep track** of the different modules of the project. In order to create it, we have consider the **hours for each phase** of the **RADIT** cycle. We had **overlapped** different Iterations that can be done in **parallel** and we have assigned them to different workers. Each of the members of the project will work in a **complete Iteration**. The proyect begins to develop on **22 of November** and will finish on  the **13 of November**, so we have 1 extra week for the **Transition phase**. We can see in the calendar when every Use-Case should start to be developed. At the **begining of each line** and when a new Use-Case starts, we **print the Use-Case number** to **make easier the identification** of it.

[![Calendar-November.png](https://i.postimg.cc/CxqrXX0t/Calendar-November.png)](https://postimg.cc/PCdM86Pz)
[![Calendar-December.png](https://i.postimg.cc/ZR7LCxZp/Calendar-December.png)](https://postimg.cc/XG55PFrY)

##### Relation Use Cases-Iterations

For the **development of the iterations** (1 iteration is one use case), we will consider **their priority** and when they should start **according to our calendar**. If the priority and the start day is the same, then the use case with lower id will be a lower iteration number.

> * UC1: ITERATION 1
> * UC2: ITERATION 2
> * UC6: ITERATION 3
> * UC9: ITERATION 4
> * UC11: ITERATION 5
> * UC10: ITERATION 6
> * UC3: ITERATION 7
> * UC7: ITERATION 8
> * UC8: ITERATION 9
> * UC4: ITERATION 10
> * UC5: ITERATION 11
> * UC12: ITERATION 12

#### Work Distribution.

We have also **established which Iterations** will be **carried on** by the different members of the team. **Whenever a member** of the team **is free** to develop one iteration, he/she will be assigned to it.

|         **WORKER**        |       **ITERATIONS**       |      **USE CASES**      |
|:-------------------------:|:--------------------------:|:-----------------------:|
|  Carlos Pulido Hernández  |  Iteration4 and Iteration7 |  UseCase9 and UseCase3  |
|   Alejandro Gálvez Ruiz   |  Iteration3 and Iteration8 |  UseCase6 and UseCase7  |
| Andrés Castellanos Cantos | Iteration1 and Iteration10 |  UseCase1 and UseCase4  |
|  Alberto Quintana Algaba  | Iteration2 and Iteration11 |  UseCase2 and UseCase5  |
|   Pablo Valverde Soriano  | Iteration6 and Iteration12 | UseCase10 and UseCase12 |
|   Daniel López Martínez   |  Iteration5 and Iteration9 |  UseCase11 and UseCase8 |

#### 4. VERSIONING MANAGEMENT

The final versioning of the project will be scheduled as the following:

> 1.0.0 FR1
> 2.0.0 FR2
> 2.1.0 FR3
> 2.2.0 FR4
> 2.3.0 FR5
> 3.0.0 FR6
> 3.1.0 FR7
> 3.2.0 FR8
> 4.0.0 FR9
> 4.1.0 FR10
> 5.0.0 FR11
> 6.0.0 FR12

![](https://serving.photos.photobox.com/598141090645837f3b08e1f013e583ddf245d2f13d3fc5bacc54b383a88759617529c9c6.jpg)

## Iteration 1

02/12/2021 - Andrés Castellanos Cantos

This iteration is related to Use-Case 1, where user logs into de system. Clicking on the link will allow yo to access to the diagram. **[VP Diagram IT 1](https://drive.google.com/drive/folders/15JDLnRcwfdfV9QvaUT9-_OQz6Alf6pd_)**


## Iteration 2 
24/11/2021- Alberto Quintana Algaba

This iteration is related to Use-Case 2.
This use-case adds a new disease to the database if does not exist yes.
If you click **[VP Diagrams Iteration 2](https://drive.google.com/file/d/1Mgaw5enopEoqQokkqcZ1DxZ-26uAq7Av/view?usp=sharing)** you can see the different diagrams related to this iteration's use-case. Click **[Implementation of Use-case 2](https://drive.google.com/drive/folders/1GMPlwu2J5sTUfAUZresSpGJqNfUY3_BP?usp=sharing)** to see the implementation of the Use-case.

## Iteration 3

26/11/2021. Alejandro Gálvez Ruiz.

Iteration for Use-Case 6.
This use-case is used by Campaign Supervisors to insert new campaigns in a database so an inventory and catalogue is mantained.  **[Link to the VP file here](https://drive.google.com/file/d/1JRknYXWZKjiJVpK0BreyyBpUudwsTuvE/view?usp=sharing)**

Note: There are some things that are not clarified by the statement as who is the actor that will add these campaigns, so I guessed it's just a campaign supervisor. 
Another thing was the information concerning the campaign, where I decided to choose: ID, name, cost, inital date, final date and efectiveness(measured as a float so it will be a percentage).


## Iteration 4

26/11/2021. Carlos Pulido Hernández

This iteration is related to the Use case 9. 
The Use case 9 is to modify the state of a patient. As it is not specified which actor will modify the state, we have decided to call that actor as "doctor".

A doctor can modify the state of a patient taking into account the different states:
- SICK: if he/she is currently or was infected with any of the diseases listed in the database. It should be possible to distinguish whether he/she does not need confinement, or whether he/she needs hospital care at different levels (e.g. non-isolation, isolation).
- HEALTHY: if not infected with any of the pathogens identified in the database.
- HEALTHY IN QUARANTINE: if healthy, but has been in contact with one of the infectious disease patients.
- SICK IN QUARANTINE: if infected by any of the diseases listed in the databases, he/she needs quarantine and for how long.

So, there are 4 possible states that are clearly different. In order to represent the state of patient, we have decided to use a string with the different possibilities (SICK, HEALTHY, HEALTHY IN QUARANTINE, SICK IN QUARANTINE). For the confinement a boolean variable will be used to check if it is needed or not and finally there will be two possibilities for the hospital care (non-isolation, isonlation), so we will just use a string variable.

**[VP Diagrams Iteration 4](https://drive.google.com/file/d/1iEBmVyxJfRT9L2YFou_uJg3PfoEWJWjl/view?usp=sharing)**

## Iteration 5

Iteration for Use-Case 11. 
This use-case is used to record the vaccine supply. **[Link to the VP file](https://drive.google.com/file/d/1yEblbBk8W1Q7UIQ4As8X9_Ac_y_GPV0Y/view?usp=sharing)**

## Iteration 6

25/11/2021.

Iteration for Use-Case 10.
This use-case is used to alert the relatives of a patient, uses the sescam database to get the relatives and needs authorization for use, click **[here](https://drive.google.com/file/d/1pvQ0m1HqrbMjBz31XHlHE-LkOJSUblZ_/view?usp=sharing)** to see the VP diagrams.

## Iteration 7

07/12/2021. Carlos Pulido Hernández

This iteration is related to the Use case 3. 
The Use case 3 is to modify a disease from the SESCAM database. The actor responsible for this action (Epidemiologist) will update the information of the disease. 

Note: Throughout the project we have realized that is not even worth it to split the use case "maintenance of infectious diseases" in different use cases (add, modify, delete and list) as they are just really similar and it's simpler to add a new method to the class diagram instead of doing again whole class diagram but modifying one method. At least, we have consider the fact of doing first the add use case, and once it was implemented we started iterating with the use cases of modify, delete and list so we can reuse this diagram and perform small changes on it for obtaining the new diagrams.

**[VP Diagrams Iteration 7](https://drive.google.com/file/d/1CN9fdo9jasdf6omUgvxKjk8TEB1dnd8I/view?usp=sharing)**


## Iteration 8

05/12/2021. Alejandro Gálvez Ruiz.

Iteration for Use-Case 7.
This use-case is used by Campaign Supervisors to delete campaigns stored in a database.
**[Link to the VP file here](https://drive.google.com/file/d/1D9XWCE9jV3mdmlmYWmqqIcO4RlN52SBn/view?usp=sharing)**

Note: As I was finishing this Use case and as I had previously done a similar one(UC6) concerning adding campaings, I realized that we could have joined those UC related to the same module. For example, those related to adding, deleting or listing campaigns have very similar diagram. 
In fact, its class diagram is almost the same as they use the same classes with the except that some will have methods concerning adding and others about deleting or listing.
However, others diagrams like sequence diagrams are a bit more different(even if they still use the same actors and classes) as they specify how each action works in particular.

In conclusion, I realize that we could have done this in 2 ways:

* The first one is as we did, dividing each "atomic" action in use cases. This will result in more use cases and smaller where estimated time for each will be lower but, it will produce a little redundancy as we will have different VP files with very similar class diagrams.

* A second one where we join these actions so we assign each module to a single Use Case. This will result in less use cases but bigger. 
This way each VP file would contain a common Class Diagram and many different sequence and communication diagrams for each action(delete, insert, list, etc...). So, there would not be no redundancy.

As we are dealing with a simplified and not too big project this may be not a big problem. But in projects where possible actions are much bigger, in my opinion, origanizing the project as we did could lead to some problems as you could get lost in too many iterations and searching the diagram you want.
Another disadventage, would be implementation of code. As we import it from Visual Paradigm directly form class diagrams, if they are redundant, the implementation of code would be very inefficient as we would had various iterations implementaing the same classes wasting, this way, a lot of time.

## Iteration 9

This is the iteration for Use-Case 8.
This Use-Case is used by the campaign supervisor to get the list of past campaigns. **[Link to the VP file](https://drive.google.com/file/d/1fMP04gU3jFvVsbcRcH4VxpIuHSv7Dppu/view?usp=sharing)**

## Iteration 10
13/12/2021 - Andrés Castellanos Cantos

This iteration is related to Use-Case 4. This use case consist on delete a disease. This Use Case is similar to the use case 3 and 5, so during meeting of monday 6th of December, I realised of several mistakes and we agreed of establishing a pattern to follow, for example un the Class Diagram Design, in the uses cases mentioned we established that the common classes would be the interface in the presentation package, in the domain package the commons are 'Disease' and 'DiseaseDAO', and in persistence would be Agent.

If you want to see the Visual Paradigm diagram, click on the following option. **[Link to the VP File](https://drive.google.com/file/d/1CN9fdo9jasdf6omUgvxKjk8TEB1dnd8I/view?usp=sharing)**

## Iteration 11

29/11/2021 - Alberto Quintana Algaba

This iteration reflects the RADIT process of Use-case 5
This use-case aims to list, if possible, all existing diseases from the database. By clicking **[here](https://drive.google.com/file/d/12EIREKqRtwUyRF-e98M0o9_NYY7Sj9ZY/view?usp=sharing)** you can access to the Visual Paradigm Diagrams.
If you want to access to the implementation code of this iteration you can do it by clicking  **[code implementation](https://drive.google.com/drive/folders/1V_bwGvtx_3rkeZ3our9xWRX83UvXSov2?usp=sharing)**

## Iteration 12

13/12/2021 - Pablo Valverde Soriano

Iteration dedicated to Use-case 12, where any user can access the Sescam Database to get statistics. Visual Paradigm diagrams are available for anyone willing to check them **[here](https://drive.google.com/file/d/1jjt4YX65gapYKpcgA5FY25iHaT8Av5Vs/view?usp=sharing)**.