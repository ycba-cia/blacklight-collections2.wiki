Daily Data refresh schedule as of now:  

lido 8PM (~8 hrs).  

marc OAI-PMH harvest 5PM (0+0+21) (~ 1h15m).  
LIDO&MARC ingest processing to test 6:30PM(0+30+22) (~1h45m).  
copy test index to prod 10PM (0 2 * * *) (~10 sec).  
weekly log rollovers 11PM (0 3 * * TUE).  
daily log rollovers 11:15PM (15 3 * * *).  

Documented here:   
https://git.yale.edu/ermadmix/camel_collections2/wiki/camel_collections2-log-rollover.  