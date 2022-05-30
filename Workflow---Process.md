Process can only be create and maintain through the Builder project (Project One) by the Easy' team.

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

<img width="461" alt="image" src="https://user-images.githubusercontent.com/2314889/171013401-a910a9eb-f10a-4d12-ac48-b8bf7cb188a1.png">

<img width="452" alt="image" src="https://user-images.githubusercontent.com/2314889/171013570-b6b6ae84-8d12-4808-8526-a15bd34a3a04.png">


# Process Template - Version
To keep the state of past processes, we have version, in this way only new process will inherit the new rules. 
This is necessary, because if you add a new requirement to a process, old process will start to trigger the new requirements without the possibility to comply to them.
Example: require a new document in a hiring process. This would trigger the requirement of the new document to all previously process. 


# Step 
Step is a sequence of actions / routines with a beginning from persisted states (queue, database) or from a form submission. Steps will never exchange data between them, the only way that a step send or receive information to/from another step is through a persistent way (queue, database).


# Actions
Actions are as functions or handlers, they will execute a specific routine as mathematical operations (sum, multiplication, etc), string operations (concatenate, trim, etc), loops (foreach), send notifications (email, sms, push), database manipulation (select, insert, update, delete), save message in queue.


# Database Manipulator - DTO
This is the Data Transfer Object to pass values across actions.

 


  