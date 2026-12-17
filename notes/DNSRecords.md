
## DNS 
a DNS is an abberviation for domain name server, its responsibility is to translate a domain name into an IP Address. 
This is needed because network routing routes packages by IP addresses.

## The lookup 

no single machine knows every domain on the internet, it is actually chain of servers where each one points us closer to the source/ip addres 
This is whats typically known as DNS resolver,  the resolver asks the root server provided either by the ISP or a free provider such as google (8.8.8.8)
which points at the server it needs, so on and so forth. hence why its called a chain.

*Note: finding the record is an expensive operation, so the resolver caches each answer for a while (TTL)*

## A record 

Records are kept in zone files, where it keeps a collection of records.
A record consists of the following fields:
- Name : the domain name.
- TTL : Time to live for the cache.
- CLASS: defines the type of protocol this is usally IN standing for INTERNET protocol.
- Type : The type of answer/record, A stands in for address, CNAME a canonical name which is an alias, and needs to be looked up as well, 
MX which signifies a mail server that receives emails for a certain domain, and lastly TXT signifying plain text, used for things like domain verification and email rules. 


