mastering 
1. http semantics - get, post, put, delete, patch
2. architectural constraints 
3. java endpoint annotations 

ensures your micro services remain predictable,scalable, and easy for other services to consume.

Rest constraints :

Treats server data as resources identified by  URI's
and 
manipulated through standered HTTP methods

To qualify as restful, a service has to adhere to core architectural constriants.

1.client server seperation : the client handle user interface and state.
where server handes data and business logic
allowing both to evlove independently

2.statlessness : every http request must contain all the info the server needs to undestand and process it; 
the server stores no client session context between requests.

3.cacheability : responses must be explicityly labelled themselves as cacheable or non-cachbeable to improve network efficency.

4.uniform interface : resoucen must mainpulated through standered representations (typically JSON) and self descrptive messages. 
