As always, stupid MS makes easy life HARDER!

The ps for curl to do REST API calling:
``` powershell
$r = Get-Content .\call.payload -ReadCount 0 -Raw | `
iwr https://webservice/Controller/API  `
    -Method 'POST' `
    -Proxy 'http://172.27.10.197:3128' `
    -Headers @{'Content-Type' = 'application/json'; 'X-FLAG' = '1';  'X-TZOFF' = '480'}
 
 
echo Status:$r.StatusCode
echo Content:$r.RawContent
echo "`nContent fmted:`t"
echo $r.Content | python -m json.tool
```