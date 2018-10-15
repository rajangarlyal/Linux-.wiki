# Issue headline:- 
DNS is not able to resolve the queries.

# Human problems:-
1. Local resolve- locally able to resolve the IPs.
2. Unable to connect to the internet.

# Setup detail:-
1. DNS is configured to listen to port no.53
2. Directories are atored in /var/named
3. Dump file is located /var/named/data/cache_dump.db
4. Statistics file is /var/named/data/named_sats.txt
5. Memory of Statistics file is in :
  /var/named/data/named_mem_stats.txt
6. Allow query { localhost; any; 192.168.2.0/24; 172.16.0.0/16;}
7. Recursion is repetition of loop
8. Domain name service security (dnssec) is enable yes
