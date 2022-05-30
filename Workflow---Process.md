# Process
Process is an instance of a Process Template. Example: hiring process of John Doe, buying process of a new car.

Process: hiring John Doe

Steps: 
* Receive the resume
* Schedule the interview
* Write the feedback
* Decision about hiring / no hiring
* Documentation of hiring
* Schedule start date



# Process History
Keeps the log of events when each step was triggered / completed.

Process: hiring John Doe

Step: Receive the resume - 2022-05-30 11:25



# Process Template
Process is a representation of a whole sequence of steps. 
Example: hiring process, purchase, new quote.


# Process Template - Version
To keep the state of past processes, we have version, in this way only new process will inherit the new rules. 
This is necessary, because if you add a new requirement to a process, old process would start to trigger the new requirements without the possibility to comply to them.
Example: require a new document in a hiring process. This would trigger the requirement of the new document to all previously process. 


#Step 
Step is a sequence of actions / routines with a beginning and end on persisted states (queue, database).

  