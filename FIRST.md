**First task.**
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
