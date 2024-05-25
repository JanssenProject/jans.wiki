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
* Input from JS component should be JSON object or string, e.g. 
```
input = {"sub": "alice@acme.xyz", "resource": "615243"}

decision_result = authz(input)

```



