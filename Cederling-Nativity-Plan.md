# Iteration 1

Sample JS browser app that calls WASM component for authz decison.

## Hold policy store constant

```
permit(
  principal == User::"alice", 
  action    == Action::"View", 
  resource  == MyUI::"Report XYZ"
);

```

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
           "time": 1717030934
         }

decision_result = authz(input)

```



