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

## Sequence Diagram

![sequence_diagram](https://github.com/JanssenProject/jans/assets/3717101/3e096b57-2441-45f7-8cb1-6b22df740a84)

[Source](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIGFICYEMBO4QDsDm0CCBXYACwC9oAlSAR30gGdhoBla2jAYxgBEQksUkAWwBQwpO2AB7FNAAOkFHUkZhkDKGABPaACMUkgO50Fq9WG0ArOgFoks2aY3bOyNJiyPz0F6mtqsmJCeWtAA8gAKoiiQAGbQkgBuCnIKShgANBEAXHiERBjQRHbyGHQAdBXCEdYAfFa29jninHR0APpSANZqeAAqADoYIAgdkt0FAJIIAxgAqsYomDGS0L1jPbMzvQKl4qDKq+sFvQAevcLyisq1eoYLOQgrSoKQxO7Ct0YKtfXFOcK-ew-Gx-OCScBQCTQTCyQhZQZdNR0dKDdjKYCQE7AFEYaJKfAoTg4vYgZQAkFAmo+NzYJp5EgAChhhAAlMJqehsLUOe4cgkkOhkBjoAApADqvWgdBAWAwSGABPo7MQqE5WG5KpQfmwgRy4EkSAQ3k10CFSGgMX0gmg0Ro9GAytcao1rm1AQwkByxgwRqQ9OgdpQ2mWKEGeMkBM40CaElJKmpbsCLtVvOg4QUgjA0AA9NAuGpNI6U1y6hTZDl0yhM4xc-mMIWgA)

## Schema

[Here](https://github.com/nynymike/cedar-playground/blob/main/gluu_lock.cedarschema)


