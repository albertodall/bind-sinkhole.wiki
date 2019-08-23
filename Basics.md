Everything is based on **Response Policy Zones**, a feature supported in Bind DNS Server starting from version 9.8.  
Response Policy Zones are a way to allow DNS administrators to instruct their resolvers on how to answer to specific queries, so to override the response the public nameservers would give back.  
This allow us to "fool" our clients in different ways:

- We can tell our clients that the requested domain does not exist (NXDOMAIN).
- We can redirect our clients to different domains (CNAME).
- We can let the answer pass-through without overriding it.

### References
[DNS RPZ](https://dnsrpz.info)  
[Wikipedia](https://en.wikipedia.org/wiki/Response_policy_zone)