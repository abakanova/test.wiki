## Tables and contents
The table "accounts" consists the brief information about users.

 `SELECT * FROM newschema.accounts;` 
```
4468	Maria
46503	Maria
32112	God
2770	Roman
34913	Pavel
56966	Bob
67670	Tom
35629	Pavel
41468	Tom
88196	Denis
14744	Alex
74303	Vlad
40156	Roman
82439	Olga
76835	God
42996	Maria
54613	Alex
62995	Timmy
79227	God
20140	Pavel
84028	Maria
81244	Olga
48841	Bob
98878	Vlad
63546	Roman
93250	Timmy
40156	Roman
59972	Timmy
72483	Olga
27065	Denis
20752	Timmy
45535	Vlad
14918	Maria
19047	Timmy
40872	Cat
94870	Pavel
79523	Tom
22719	Alex
42468	Tom
56299	Pavel
98450	Vlad
51683	Pavel
3048	Vlad
84116	Maria
41062	Pavel
75919	Olga
70829	Pavel
92637	Roman
83718	Alex
99499	Tom
67835	Denis
21110	Roman
29936	Alex
44383	Pavel
98148	Elena
98103	Elena
22350	Maria
14584	Pavel
16963	Tom
2502	God
38210	Olga
71788	Pavel
14326	God
39890	God
19047	Denis
52305	Roman
80846	Olga
96083	Roman
44737	Denis
99653	Olga
6526	Denis
39388	Bob
10163	Denis
14414	Tom
33576	Roman
21539	Pavel
30415	Elena
17794	Denis
54820	Roman
56919	Maria
77367	Vlad
4468	Denis
74156	Bob
92800	Elena
89257	Tom
```
And I check if there are several users in one UID 

`Select count(*) as sum, accounts.UID, accounts.name from accounts group by UID;`
```
1	2502	God
1	2770	Roman
1	3048	Vlad
2	4468	Maria
1	6526	Denis
1	10163	Denis
1	14326	God
1	14414	Tom
1	14584	Pavel
1	14744	Alex
1	14918	Maria
1	16963	Tom
1	17794	Denis
2	19047	Timmy
1	20140	Pavel
1	20752	Timmy
1	21110	Roman
1	21539	Pavel
1	22350	Maria
1	22719	Alex
1	27065	Denis
1	29936	Alex
1	30415	Elena
1	32112	God
1	33576	Roman
1	34913	Pavel
1	35629	Pavel
1	38210	Olga
1	39388	Bob
1	39890	God
2	40156	Roman
1	40872	Cat
1	41062	Pavel
1	41468	Tom
1	42468	Tom
1	42996	Maria
1	44383	Pavel
1	44737	Denis
1	45535	Vlad
1	46503	Maria
1	48841	Bob
1	51683	Pavel
1	52305	Roman
1	54613	Alex
1	54820	Roman
1	56299	Pavel
1	56919	Maria
1	56966	Bob
1	59972	Timmy
1	62995	Timmy
1	63546	Roman
1	67670	Tom
1	67835	Denis
1	70829	Pavel
1	71788	Pavel
1	72483	Olga
1	74156	Bob
1	74303	Vlad
1	75919	Olga
1	76835	God
1	77367	Vlad
1	79227	God
1	79523	Tom
1	80846	Olga
1	81244	Olga
1	82439	Olga
1	83718	Alex
1	84028	Maria
1	84116	Maria
1	88196	Denis
1	89257	Tom
1	92637	Roman
1	92800	Elena
1	93250	Timmy
1	94870	Pavel
1	96083	Roman
1	98103	Elena
1	98148	Elena
1	98450	Vlad
1	98878	Vlad
1	99499	Tom
1	99653	Olga
```
The table "accounts" connected with table "numbers" by "UID".
 And I also check if there are several numbers in one UID.
```
 1	2502
1	2770
1	3048
2	4468
1	6526
1	10163
1	14326
1	14414
1	14584
1	14744
1	14918
1	16963
1	17794
2	19047
1	20140
1	20752
1	21110
1	21539
1	22350
1	22719
1	27065
1	29936
1	30415
1	32112
1	33576
1	34913
1	35629
1	38210
1	39388
1	39890
2	40156
1	40872
1	41062
1	41468
1	42468
1	42996
1	44383
1	44737
1	45535
1	46503
1	48841
1	51683
1	52305
1	54613
1	54820
1	56299
1	56919
1	56966
1	59972
1	62995
1	63546
1	67670
1	67835
1	70829
1	71788
1	72483
1	74156
1	74303
1	75919
1	76835
1	77367
1	79227
1	79523
1	80846
1	81244
1	82439
1	83718
1	84028
1	84116
1	88196
1	89257
1	92637
1	92800
1	93250
1	94870
1	96083
1	98103
1	98148
1	98450
1	98878
1	99499
1	99653
```
As I can see there are 3 UID with 2 numbers.

`select  * from `
`(SELECT count(*) as cnt, numbers.UID FROM newschema.numbers group by UID) as a`
`where cnt > 1 Order by a.UID;`
```
2	4468
2	19047
2	40156
```



## First task.
The first thing me to do is look through the call_logs table. I also read tho code from txt file before. 
`SELECT * FROM newschema.call_logs;`

So I can understand that table has an information about calls. The sum is 999. 
`SELECT count(*) from newschema.call_logs;`

I need outgoing calls.
`SELECT * FROM newschema.call_logs where call_dir='out';`

And I need to count all outgoing calls. The sum of outgoing calls is 472.
`SELECT count(*) FROM newschema.call_logs where call_dir='out';`

But there are forwarding calls.  
 `SELECT * FROM call_logs log, call_forwarding forw where log.From=forw.From and log.To=forw.To;`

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


