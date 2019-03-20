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
The first thing me to do is look through the call_logs table. I also read tho code from txt file before. 

![](https://github.com/abakanova/test/blob/master/call_logs1.JPG)

So I can understand that table has an information about calls. The sum is 999. 

![](https://github.com/abakanova/test/blob/master/First1.JPG)

I need outgoing calls.

![](https://github.com/abakanova/test/blob/master/First2.JPG)

And I need to count all outgoing calls. The sum of outgoing calls is 472.

![](https://github.com/abakanova/test/blob/master/First3.JPG)

But there are forwarding calls.  

![](https://github.com/abakanova/test/blob/master/First4.JPG)

As I understand forwarding calls are the same outgoing calls if the price is equal for all outgoing calls.
`SELECT * FROM call_logs log, call_forwarding forw `
`where log.From=forw.From and log.To=forw.To and call_dir='out';`
```
149	out	521	502	90509	2019-03-07 17:37:54	2019-03-07 17:39:50	521	502
689	out	525	888	65994	2019-03-07 17:39:01	2019-03-07 17:39:55	525	888
```
Using JOIN I count all outgoing calls to phone numbers from Number table. The sum of these calls is 439.
`select count(*) from call_logs`
`join numbers on call_logs.To=numbers.Phone_Number`
`where call_dir='out' and numbers.UID;`

But I need other outgoing calls. The sum is 33.
`select count(*) from call_logs`
`left join numbers on call_logs.To=numbers.Phone_Number`
`where call_dir='out' and numbers.UID is NULL;`

If the price of one call is 0.04 total sum of all other outgoing calls is **1.32**.
`select count(*)*0.04 as 'expenses' from call_logs`
`left join numbers on call_logs.To=numbers.Phone_Number`
`where call_dir='out' and numbers.UID is NULL;`

## Second task
As I understand there are two definition of active users. The first is about users with the most count of calls. Moreover there are more than one person with the same UID. So I need to choose user="name"+"UID". 
`Select count(*) cnt, call_logs.UID, accounts.Name from call_logs `
`join accounts on call_logs.UID=accounts.UID group by UID  order by cnt desc LIMIT 10;`

```
6	4468	Maria
6	22719	Alex
6	40156	Roman
4	83718	Alex
4	19047	Timmy
4	29936	Alex
4	75919	Olga
3	14326	God
3	46503	Maria
3	21539	Pavel
```
I also show the call direction.
`Select count(*) cnt, call_logs.UID, call_logs.Call_dir, accounts.Name from call_logs `
`join accounts on call_logs.UID=accounts.UID group by call_dir,UID order by cnt desc LIMIT 10;`

```
6	40156	out	Roman
4	4468	out	Maria
4	19047	in	Timmy
3	27065	out	Denis
3	22719	out	Alex
3	75919	out	Olga
3	83718	out	Alex
3	29936	in	Alex
3	22350	out	Maria
3	22719	in	Alex
```
But also the most active users may have only outgoing calls.
`Select count(*) cnt, call_logs.UID, call_logs.Call_dir, accounts.Name from call_logs `
`join accounts on call_logs.UID=accounts.UID where Call_dir='out' group by UID order by cnt desc LIMIT 10;`

```
6	40156	out	Roman
4	4468	out	Maria
3	27065	out	Denis
3	22350	out	Maria
3	22719	out	Alex
3	75919	out	Olga
3	83718	out	Alex
2	39388	out	Bob
2	20752	out	Timmy
2	54820	out	Roman
```
And another aspect is about total duration of calls. There are a list of top-10 with the longest calls. The sum is in seconds.
`Select call_logs.Call_id,call_logs.Timestamp_start, call_logs.Timestamp_end, `
`call_logs.Timestamp_end-call_logs.Timestamp_start as 'duration', call_logs.UID,accounts.name `
`from call_logs join accounts on call_logs.UID=accounts.UID order by duration desc limit 10;`
```
291	2019-03-07 17:37:42	2019-03-07 17:41:48	406	19047	Denis
291	2019-03-07 17:37:42	2019-03-07 17:41:48	406	19047	Timmy
383	2019-03-07 17:38:05	2019-03-07 17:42:07	402	10163	Denis
668	2019-03-07 17:38:56	2019-03-07 17:42:50	394	14414	Tom
558	2019-03-07 17:38:58	2019-03-07 17:42:39	381	54820	Roman
138	2019-03-07 17:37:38	2019-03-07 17:41:18	380	21110	Roman
511	2019-03-07 17:38:33	2019-03-07 17:42:09	376	14584	Pavel
303	2019-03-07 17:37:51	2019-03-07 17:41:26	375	46503	Maria
266	2019-03-07 17:37:57	2019-03-07 17:41:28	371	71788	Pavel
710	2019-03-07 17:39:39	2019-03-07 17:43:07	368	74156	Bob
```
If we need the total duration only of outgoing calls so we have another list
`Select call_logs.Call_id,call_logs.Timestamp_start, call_logs.Timestamp_end, `
`call_logs.Timestamp_end-call_logs.Timestamp_start as 'duration', call_logs.UID,accounts.name `
`from call_logs join accounts on call_logs.UID=accounts.UID where call_logs.Call_dir='out' order by duration desc limit 10;`
```
558	2019-03-07 17:38:58	2019-03-07 17:42:39	381	54820	Roman
138	2019-03-07 17:37:38	2019-03-07 17:41:18	380	21110	Roman
511	2019-03-07 17:38:33	2019-03-07 17:42:09	376	14584	Pavel
266	2019-03-07 17:37:57	2019-03-07 17:41:28	371	71788	Pavel
710	2019-03-07 17:39:39	2019-03-07 17:43:07	368	74156	Bob
714	2019-03-07 17:39:04	2019-03-07 17:42:55	351	83718	Alex
56	2019-03-07 17:37:11	2019-03-07 17:40:40	329	22719	Alex
579	2019-03-07 17:39:03	2019-03-07 17:42:28	325	75919	Olga
870	2019-03-07 17:40:00	2019-03-07 17:43:15	315	96083	Roman
40	2019-03-07 17:37:33	2019-03-07 17:40:44	311	27065	Denis
````


