# Tables and contents
## Table "Account"
The table "accounts" consists the brief information about users.

![](https://github.com/abakanova/test/blob/master/accounts2.JPG)

And I check if there are several users in one UID 

![](https://github.com/abakanova/test/blob/master/accounts3.JPG)

## Table "Numbers"
The table "accounts" is connected with table "numbers" by "UID".

![](https://github.com/abakanova/test/blob/master/numbers1.JPG)

And I also check if there are several numbers in one UID.
As I can see there are 3 UID with 2 numbers.

![](https://github.com/abakanova/test/blob/aa41754fd67d03e8f40b1ea86f96f034a7e3dfcf/accounts1.JPG)

## Table "Call_logs"

As I understand table "Call_logs" consists information about calls. It shows which UID has the call, the direction of the call, the time of beginning and finishing. 

![](https://github.com/abakanova/test/blob/master/call_logs1.JPG)

So I may count the duration of each call.

![](https://github.com/abakanova/test/blob/master/call_logs2.JPG)
 There are two types of calls for UID. The UID field shows who took part in a call. Out means outgoing call for UID. In means incoming call for UID. "From" contains phone numbers that initiated the call. "To" contains phone numbers that answered the call.

## Table "Call_forwarding"

This table contains call forwarding rules for users. As I understand this table is using by any routing 
service. The user notes the number for forwarding. Then the routing service apply the table and makes the forwarding.
If somebody calls to number in "From" column this call will be routed to number in "To" column.

![](https://github.com/abakanova/test/blob/master/call_forwarding.JPG)

## Table "Rates"

This table shows a charge of all types of calls. But there is no information about tariffication. So I decided to take the charge for one call. 

![](https://github.com/abakanova/test/blob/master/rates.JPG)


# First task.
**1.** The first thing me to do is look through the call_logs table. I also read tho code from txt file before. 

 ![](https://github.com/abakanova/test/blob/master/call_logs1.JPG)

**2.** So I can understand that table has an information about calls. The sum is 999. 

![](https://github.com/abakanova/test/blob/master/First1.JPG)

**3.** I need outgoing calls.

![](https://github.com/abakanova/test/blob/master/First2.JPG)

**4.** And I need to count all outgoing calls. The sum of outgoing calls is 472.

![](https://github.com/abakanova/test/blob/master/First3.JPG)

**5.** But there are forwarding calls.  

![](https://github.com/abakanova/test/blob/master/First4.JPG)

**6.** There are two forwarding outgoing calls. As I understand forwarding calls are the same outgoing calls if the price is equal for all outgoing calls.

![](https://github.com/abakanova/test/blob/master/First5.JPG)

**7.** Using JOIN I count all outgoing calls to phone numbers from Number table. The sum of these calls is 439.

![](https://github.com/abakanova/test/blob/master/First6.JPG)

**8.** But I need other outgoing calls. The sum is 33.

![](https://github.com/abakanova/test/blob/master/First7.JPG)

**9.** If the price of one call is 0.04 total sum of all other outgoing calls is **1.32**.

![](https://github.com/abakanova/test/blob/master/First8.JPG)

# Second task
**1.** As I understand there are two definition of active users. The first is about users with the most count of calls. Moreover there are more than one person with the same UID. So I need to choose user="name"+"UID". 

![](https://github.com/abakanova/test/blob/master/Second%201.JPG)

**2.** I also show the call direction.

![](https://github.com/abakanova/test/blob/master/Second%202.JPG)

**3.** But also the most active users may have only outgoing calls.

![](https://github.com/abakanova/test/blob/master/Second%203.JPG)

**4.** And another aspect is about total duration of calls. There are a list of top-10 with the longest calls. The sum is in seconds.

![](https://github.com/abakanova/test/blob/905f2a82ad4cf39d16ada6f66d929253f4beff9a/Second%204.JPG)

**5.** If we need the total duration only of outgoing calls so we have another list

![](https://github.com/abakanova/test/blob/master/Second%205.JPG)

# UML diagrams

**1.** This diagram shows relations between tables. As I understand the table "Rates" has relations with another tables.  
![](https://github.com/abakanova/test/blob/master/Untitled%20Diagram.jpg)

**2.** This diagram shows the process of subscriber fee accruals. Charge of 0.04 is in case of outgoing call to phone numbers which aren't from table "Numbers".  
![](https://github.com/abakanova/test/blob/master/subscriber%20fee%20accruals.jpg)

**3.** This diagram shows an execution of second task. The most active user has the longest calls in this case.
![](https://github.com/abakanova/test/blob/master/Second%20task2.jpg)


# Third 

## PART 1

**1.** As I understand all billable calls were made by users to phone numbers which aren't from "Numbers" table. That means I need the select from the first task. And I need to calculate charges for each of user. But I need to understand who is the user. Does the user is defined as UID or as phone number or as phone number+UID. As I know from the second task that one UID has different phone numbers and different names. That's why I define the user as phone number+UID. 
I define UID which has the highest charges. I also think that one call costs 0,04.    

![](https://github.com/abakanova/test/blob/master/Third%201.JPG)

**2.** And also define phone numbers which has the highest charges

![](https://github.com/abakanova/test/blob/0afb8188a582dd6c01d07b9fd8c5bbe0957f43b4/Third%202.JPG)

**3.** Then I make two views for each of this selects

![](https://github.com/abakanova/test/blob/master/Third%203.JPG)

![](https://github.com/abakanova/test/blob/master/Third%204.JPG)

**4.** So I have two phone numbers with highest charges and two UID with highest charges.

![](https://github.com/abakanova/test/blob/master/Third%205.JPG)

![](https://github.com/abakanova/test/blob/1c8cde2ba0e6a324f7cf06cc44f11d2f53060c8c/Third%206.JPG)

**5.** I need user as UID+phone number so I have the next result.

![](https://github.com/abakanova/test/blob/master/Third%207.JPG)

There is one user with highest charges. 

## PART 2

**1.** Now I suppose the same way like in PART 1 but will think that one minute costs 0.04. In this case I need to define all users with billable calls, calculate duration of calls in seconds, estimate cost of calls and choose top 10 with the highest charges.

**2.** I select billable calls and calculate the duration of these calls

![](https://github.com/abakanova/test/blob/master/Third%202.1.JPG)

**3.** The same select group by UID and formed as a view 

![](https://github.com/abakanova/test/blob/master/Third%202.2.JPG)

![](https://github.com/abakanova/test/blob/master/Third%202.4.JPG)

**4.** The same select group by phone_number which made a call and formed as a view

![](https://github.com/abakanova/test/blob/master/Third%202.3.JPG)

![](https://github.com/abakanova/test/blob/master/Third%202.5.JPG)

**5.** Then I calculate rounded cost of calls group by phone_number which made a call and formed as a view

![](https://github.com/abakanova/test/blob/3790a2887e1e9471144d42dd5522f47d79001b77/Third%202.6.JPG)

![](https://github.com/abakanova/test/blob/ac3cf64c69557c6a84d9973686156889d2cba03c/Third%202.8.JPG)

**6.** Then I calculate rounded cost of calls group by UID and formed as a view

![](https://github.com/abakanova/test/blob/389c81f1c82eb3ef210c5dca11169090753d180f/Third%202.7.JPG)

![](https://github.com/abakanova/test/blob/ac3cf64c69557c6a84d9973686156889d2cba03c/Third%202.9.JPG)

**7.** Using views I make a select of all users(UID+phone_number) with highest charges

![](https://github.com/abakanova/test/blob/master/Third%202.10.JPG)

**8.** But if I'll try to find names of users in previous step **7.** I won't find all of them. As I can see the table "accounts" doesn't have all UID from the table "call_logs". That means the table "account" doesn't have all information. Or I didn't understand the content of the table "call_logs" right.

![](https://github.com/abakanova/test/blob/master/Third%202.11.JPG)
