
![lockmaster-cederling-architecture-diagram](https://github.com/JanssenProject/jans/assets/3717101/5aac1e33-b7f0-40f9-9780-f0a1ce2007ef)

### Cedarling Requirements

1. Embed PDP [Rust Cedar PDP](https://github.com/cedar-policy/cedar)
1. HTTPS SSE: Process notifications of updated [Token Status List JWT](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-status-list-02#name-status-list-response); validate with Auth Server Public Key
1. Lock Master POST `/audit` Send telemetry, health and logs to OAuth protected Lock Master endpoint
1. Auth Server POST `/register` If no client creds are present, generate keys and perform OpenID Dynamic Client Registration (upload JWKS); present SSA JWT if available. Request 24 hour client expiration.
1. Auth Server POST `/token` Use Client Credential Grant to obtain a JWT access token from Auth Server, needed to call the `audit` endpoint.
1. GET GIT: On startup and periodically retreive policy updates from Git
1. GET `/jwks`: On startup and periodically retreive latest Auth Server JWKS keys (to validate any JWTs)
1. Future: OpenID AuthZEN API REST interface (alteranative Cedar SDK)

### Lock Master Requirements
1. `/publish` endpoint protected by scope `https://jans.io/scopes/lock/publish` which queues data for from very trusted sources for eventual response by Lock Master via SSE to all subscribed browsers
1. `/audit` endpoint protected by scope `https://jans.io/scopes/lock/audit` used by Cedarlings to send telemetry and logs.
1. `/lock_sse` endpoint protected by scope `https://jans.io/scopes/lock/lock_sse` used by Cederalings to subscribe for updates.
1. Timer job to GET `/token_status_list_jwt` from Auth Server, which is published 

### Auth Server Requirements
1. Add `status` index value to JWT
1. Create Auth Server config property to force JWTs for all tokens to have a `jti` value
1. GET `/token_status_list_jwt` endpoint returns current token status list JWT `Content-Type: application/jwt`
1. Interception script for token_status_list response

### Sequence Diagrams
* [Cedarling Startup](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIBkHsDGBraBaaBhSATAhgE7ggB2A5tAMrCHACuADlZAI52QmIwAiIeZBPAFsAUCI6hgATyy5CxcuJKSZAQTrAAFswIA3SASUq4SVAFk8AZ2AGjYGQHEwY+A2DQACvGKIQkS9Ak8O6ahDjQiPA4uCLY+ESkZGgAfE7AAFzQDpDuXj5+ASJpKXHyiZl5IL7+Sjgiru4AUgDqANKUgcHQoQThkdF1pQnkKepaOvoEmQ4AogAq0C3t0DMkOAzwpMAAFJYAlCJj2pQGkyVyw2SZSx0ASv4bJJaQuwccdQ3QAHLwWMQSWAIuACHiBz2UsQuCiSySG0MyAEYAHTQMgcAx4GzQZCQKSWSHxaGjDTHU4GTIAeQYHAAktxoNwpCRhFU-n5lNB7mQQNZBKB4CRoAAdQWIf7KAD6kAAHgwALwI6D4KQi6CWSx4OXQADeSL1AF9VQArADuyEscr1SMOJImBnOhPK0CptPpjOZQlZmHF7i5POAfJAAs5DwFz1q9Tc0BpADNoOocGAVsyAEZQQZQxIAHmJ4xOenJ0AA9MB4DjBdtvez3JggeEHIJlAc4dmUggUNALNZCx4KZQFkW8HRE8BVUd4AQQAAvTFBkiZABCkEIBmgVtVYurEpAOEteo3Pqlsr3SNVkH0kuk1Ll1lojFV4HgZBPEZb5BzySOdqmxdL5eglY+oCuBZI2wDNpm75tqYnZWDYP6zAOj4oBK6qQCKmACjYyhoHMUjUpkNjSsARbnhIaC8suQjCiQ46TjO-LztAS4rgQa56gSZRQbCkFXMBmIwDMF7AJQ8B0AQXDQMQ3YkLY7bmHB9oOlxfEAKoMPgNjhNQmJ0AEsD+oszRzCIQA)
* [Simple Authz in Browser App](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIBkHsDGBraBaaBhSATAhgE7ggB2A5tAMogC2ADlNAIICuwAFgF5WQCOLkEohgAREHjIE8NAFAy8iYPALQACpAIBneCRmDQwAJ7QAQgXgB3TRr0kDxs5esqmdOrftZchYuQ9hjVg4eAgA3Gxl1LR00AD5HKw0ALmgAOTxQkDI8YEgAHTt4aAtIACNNMEgZBOc4mo1mNxTSUPhkKvqXNzrzRIIUglwQQcVq3udGujig9hDw-uY2dhJoACU+AU1gaAAKVQBpTABRAEoZGbmNHqdk6DFNBjxjBDJSNQlIHc0zqO0Sa76SRm+hAiByHXGV1iF0oGnmKXOS0uBABE1cdBSiHgOAhNy6U2hSNhYVuABU2oI1htIFtdgdjmcYXCoUySQtViwVgBVOj4XLQcntEgFACSdg0wjooB0VEQBBAUoKSmggnliFmSiFmgKIAAZtASJBhJpNIRDIjgsT5qiGuiUgpjZoAPqaykAKQA6qToAAaHU4F0Ulae0l+khc5ykXVFENjPGTG0LD2QcBYmiQACE0EiGj+iZSOCK2nTHFIZDjfUTkxS634NO2xcgpb8nQTsWw+CIZcxeHA4GgeCWnB2BQA3tAAEQOmnO10kCcpJih6AFaCTkABucL6Ai5erycsSMkaPbrmk-dTxQgHTbyeZSAWAeILGc4ATi+DbQsAjCbcTgAS8DpjuJCaN+eBCDAqgQSmE4AL5nB2PhlnESFduQKQAIwAHTQAAar2G7gtAIZUFkJA5N+NIFAATLhmDsEaqB6tAc6aAOgzQIMrTtDgBQAMz0YxKDQPAHANHQ8DEIgIA0jIaG+GQVZ2swfaWBWaLdPEkILPcjzGJQwAsLqupAA)
* [API Access Control](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIBkHsDGBraBaaBhSATAhgE7ggB2A5tAIIAKAklQK7AAWAXtAMqQCODkJiGABEQeMgTwBbAFDS8iYPALRqkAgGd4Jaf1DAAntABCBeAHd1anST2GT5y8soAHZ9dvQA6pABG6sJDuYHZ4JKg0tEEGWLiExORRhpRMzJxqAG5WusFwSKgAsnjqwFbSqhpaaAB89hZqAFzQAHJ46SBkeCUAOjbw0Ga+-iXStY7V3n4BjQDiAKIAKtITQ5DVow3QI6Z1BGvbjlSujaTp8MiB606uew4bBLgg9wpbt1fO1cksaQSZBI2fzBI0AASjw+MVoAAKagAaUwswAlNIAd9fjcdo0ROpnOA8IYEGRSCoxJBIeokeVNCR0Y56gDsohOhd9moPilURtkeyuD9WTUWW9Goh4Dhma9Du8qiieb9GvMzvwQWDIBDoXDEVyvjK+dKMhsAKrOfAlaDy84kHq0GxqQTOUBaTiIAggO2a1La3b88UuZyNeSCdTqAD6inN0AAUp55lCAESUeYxhEAGh6IBwIYVQMj8xTJH1jlIADM+tnZJcJWtQuE6DMFtAAPQ+PC4gSQHoApQgVidEBaf6LIxVqh0arYfBEUhkIXN8DQPApViQgDeMf9KuDof4Mf7AF8kWO4pPR7EJ+RGgBGAB00AAas200yI1HOO0SJ0GPcegAma+YZiQFBoBAQtoE3IF7lOc4cGkA9TzISswmHWh-nAcBzBGIcIhpNQJUadQGEQAN1AwxCsKlbk9T+JVIJgM1+DdDlPV1XkqMNY1aMzThgHfdQ4BACFSzQ+BnGgSBfkMABmAAGaBLGFEgcF4nxDFFQt53AYBpAQQDCmKHUKJY2to3rMCg2KHig2IYogwAKzMTTmLRKptIKIoSiouigQ4bjgAYXjYH44AlWxLRLCfRYXOgXT3OPcd4inTgOFmOVOO8ni+IEqMYJPeLYsPM9b3vdjTVSny-J6ALMujDhX3fe5rBwIA)
