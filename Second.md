**Second task**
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


