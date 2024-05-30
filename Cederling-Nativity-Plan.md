## JS App

* Needs to call the WASM component using a few lines of JS (ideally one line)
* Input from JS component is object 
```
input = {  "access_token": "...", 
           "id_token": "...", 
           "userinfo_token": "...", 
           "tx_token": "...",
           "resource": "ReportXYZ",
           "action": "View",
           "time": 1717030934, 
           "context": {"trusted_device": True}
         }

decision_result = authz(input)

```



