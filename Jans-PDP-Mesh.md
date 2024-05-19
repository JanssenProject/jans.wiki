
![lock-cederaling-architecture](https://github.com/JanssenProject/jans/assets/3717101/cd9fdd46-6e2b-4935-ae26-1ca656aed088)

### Cedarling Requirements

1. Embed PDP [Rust Cedar PDP](https://github.com/cedar-policy/cedar)
1. HTTPS SSE: Process notifications of updated [Token Status List JWT](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-status-list-02#name-status-list-response); validate with Auth Server Public Key
1. Lock Master POST `/audit` Send telemetry, health and logs to OAuth protected Lock Master endpoint
1. Auth Server POST `/register` If no client creds are present, generate keys and perform OpenID Dynamic Client Registration (upload JWKS); present SSA JWT if available. Request 24 hour client expiration.
1. Auth Server POST `/token` Use Client Credential Grant to obtain a JWT access token from Auth Server, needed to call the `audit` endpoint.
1. GET GIT: On startup and periodically retreive policy updates from Git
1. GET `/jwks`: On startup and periodically retreive latest Auth Server JWKS keys (to validate any JWTs)
1. Future: OpenID AuthZEN API REST interface (alteranative Cedar SDK)

### Sequence Diagrams
* [Cedarling Startup](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIBkHsDGBraBaaBhSATAhgE7ggB2A5tAMrCHACuADlZAI52QmIwAiIeZBPAFsAUCI6hgATyy5CxcuJKSZAQTrAAFswIA3SASUq4SVAFk8AZ2AGjYGQHEwY+A2DQACvGKIQkS9Ak8O6ahDjQiPA4uCLY+ESkZGgAfE7AAFzQDpDuXj5+ASJpKXHyiZl5IL7+Sjgiru4AUgDqANKUgcHQoQThkdF1pQnkKepaOvoEmQ4AogAq0C3t0DMkOAzwpMAAFJYAlCJj2pQGkyVyw2SZSx0ASv4bJJaQuwccdQ3QAHLwWMQSWAIuACHiBz2UsQuCiSySG0MyAEYAHTQMgcAx4GzQZCQKSWSHxaGjDTHU4GTIAeQYHAAktxoNwpCRhFU-n5lNB7mQQNZBKB4CRoAAdQWIf7KAD6kAAHgwALwI6D4KQi6CWSx4OXQADeSL1AF9VQArADuyEscr1SMOJImBnOhPK0CptPpjOZQlZmHF7i5POAfJAAs5DwFz1q9Tc0BpADNoOocGAVsyAEZQQZQxIAHmJ4xOenJ0AA9MB4DjBdtvez3JggeEHIJlAc4dmUggUNALNZCx4KZQFkW8HRE8BVUd4AQQAAvTFBkiZABCkEIBmgVtVYurEpAOEteo3Pqlsr3SNVkH0kuk1Ll1lojFV4HgZBPEZb5BzySOdqmxdL5eglY+oCuBZI2wDNpm75tqYnZWDYP6zAOj4oBK6qQCKmACjYyhoHMUjUpkNjSsARbnhIaC8suQjCiQ46TjO-LztAS4rgQa56gSZRQbCkFXMBmIwDMF7AJQ8B0AQXDQMQ3YkLY7bmHB9oOlxfEAKoMPgNjhNQmJ0AEsD+oszRzCI8mwd2BDKZcmRliIQA)
* [Simple Authz in Browser App](.)
* [API Access Control](.)
