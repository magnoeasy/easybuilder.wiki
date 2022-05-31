Process can only be created and maintain through the Builder project (Project One) by the Easy' team.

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
 
<img width="418" alt="image" src="https://user-images.githubusercontent.com/2314889/171014694-7659899d-133f-424d-8c71-392ea21b6b43.png">

# Process Template - Version
To keep the state of past processes, we have version, in this way only new process will inherit the new rules. 
This is necessary, because if you add a new requirement to a process, old process will start to trigger the new requirements without the possibility to comply to them.
Example: require a new document in a hiring process. This would trigger the requirement of the new document to all previously process. 

<img width="402" alt="image" src="https://user-images.githubusercontent.com/2314889/171014394-5486fef2-7d76-4358-80c5-86baf5b8cec8.png">


# Step 
Step is a sequence of actions / routines with a beginning from persisted states (queue, database) or from a form submission. Steps will never exchange data between them, the only way that a step send or receive information to/from another step is through a persistent way (queue, database).

<img width="320" alt="image" src="https://user-images.githubusercontent.com/2314889/171014605-8edb7a46-de5c-40d0-a941-b390b8788c7f.png">

# Process Step Variables
They are variables use to transfer information across actions.
<img width="903" alt="image" src="https://user-images.githubusercontent.com/2314889/171015262-e2ad3b06-50e4-40cd-8199-821d38ae69c5.png">



# Actions
Actions are the handlers of execution, they will call a sequence of functions. 

This class was made to manage events from forms. Example: send an email when a new record is made. 
This is something to revisit to see if still valid.

<img width="274" alt="image" src="https://user-images.githubusercontent.com/2314889/171014820-cf5636e5-d25f-41f7-802b-8cf66232051e.png">


# Actions Functions
They will execute a specific routine as mathematical operations (sum, multiplication, etc), string operations (concatenate, trim, etc), loops (foreach), send notifications (email, sms, push), database manipulation (select, insert, update, delete), save message in queue.
<img width="890" alt="image" src="https://user-images.githubusercontent.com/2314889/171015505-15ae0c6d-7a27-45a7-8dc1-d53550f56c8b.png">

Process Step Variable Output - variable that receives the result from an action function.

# Process Action Function Params

# Workflow Database Manipulators
Represent the SQL command

# Database Manipulator - DTO
This is the Data Transfer Object to pass values across actions.

# Workflow Function
They are the implementation of functions inside the workflow. (Insert, update, delete, select first, sum, multiplication, trim, concatenate) 
<img width="899" alt="image" src="https://user-images.githubusercontent.com/2314889/171016773-8202e107-49e9-4b7e-bee5-b0078d08e65d.png">

## Example - Sum
<img width="887" alt="image" src="https://user-images.githubusercontent.com/2314889/171042179-d6876121-eafa-445d-95ae-855c2b05ac7a.png">

<img width="896" alt="image" src="https://user-images.githubusercontent.com/2314889/171042087-23761f7c-ada1-46ec-a3b8-184895c129ba.png">

# Workflow Database Manipulators
Select, Update, Insert, Delete
<img width="906" alt="image" src="https://user-images.githubusercontent.com/2314889/171064651-d5507462-5626-4608-95ea-6fdac9a68e65.png">


# Workflow Database Manipulators Criterias
SQL Where
<img width="901" alt="image" src="https://user-images.githubusercontent.com/2314889/171064580-ce2a22ad-12b0-459a-bf09-9f5568c5062f.png">





  