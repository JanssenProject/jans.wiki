## JS App

* Needs to call the WASM component using a few lines of JS (ideally one line)
* Input from JS component is object 
```
input = {  "access_token": ["..."], 
           "id_token": ["..."], 
           "userinfo_token": ["..."], 
           "tx_token": ["..."],
           "resource": "ReportXYZ",
           "action": "View",
           "context": {"current_time": 1717030934,
                       "network: "94.72.102.71",
                       "browser": "Chrome 125.0.6422.77 (Official Build) (arm64)"
                      }
         }

decision_result = authz(input)

```



