`curl -v www.securitytube.net`    

# input
`root@kali:/home/amittal# nc www.securitytube.net 80`    
`GET / HTTP/1.0`    
`Host:www.securitytube.net`    

## Output

`HTTP/1.0 200 OK`    
`Content-Type: text/html; charset=utf-8`    
`Cache-Control: no-cache`    
`X-Cloud-Trace-Context: 9af9aa1319a6ad412077edd74c7dcee0`    
`Date: Mon, 29 Aug 2016 05:32:40 GMT`    
`Server: Google Frontend`    
`Content-Length: 31783`    

# Input
` root@kali:/home/amittal# nc www.securitytube.net 80`    
`GET / HTTP/1.1`    
`Host: www.securitytube.net`    
`connection:close`    

# Output    
`HTTP/1.1 200 OK`    
`Content-Type: text/html; charset=utf-8`    
`Cache-Control: no-cache`    
`X-Cloud-Trace-Context: f030a83ed5040261b726178cfc2e134f;o=1`    
`Date: Mon, 29 Aug 2016 05:42:54 GMT`    
`Server: Google Frontend`    
`Content-Length: 31783`    
`Connection: close`    

