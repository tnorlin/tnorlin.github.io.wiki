pretty print dns results
`dig soa dnsworkshop.org +multiline`  

lookup SOA record from all authoritative DNS servers of a zone  

`dig dnsworkshop.org +nssearch`  

brute force map all DNS names in a zone  
`dnsmap guug.d`  


statistics channel over http

`acl myadmins { 192.0.2.100; 192.0.2.101; };`  
`statistics­channels {`  
    `inet * port 8053 allow { myadmins; };`  
`};`  

a BIND caching DNS server gets slower with a large cache (> 2GB)
`options {`  
    `[...]`  
    `max­cache­size 2147483648; // 2GB max cache`  
`};`  


simple dynamic zone setup(BIND 9.7.2+) enable dynamic updates

`zone "example.com" {`  
     `type master;`  
     `file "example.com­zone";`  
     `update­policy local;`  
`};`  

and use "nsupdate" to make changes to the zone (from the DNS servermachine)

`# nsupdate ­l`  
`> update add www.example.com.   3600 IN A 192.0.2.80`  
`> update delete old.example.com. A`  
`> send`  

https://strotmann.de/~cas/bind-tricks-talk/Lesser-known-DNS-tools-and-BIND-tricks.pdf