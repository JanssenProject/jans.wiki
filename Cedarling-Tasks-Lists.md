1. Structuring Cedarling MVP according to the anatomy provided.
- Cedarling should communicate with the external world only using two interfaces init and authz.
- It will be great to have packages based on the engine's naming conventions (containing the code as per the engine's responsibility). It will be especially helpful to navigate code as the application grows
![image](https://github.com/user-attachments/assets/ea65ae55-1503-4f02-b314-4df06a5c78d8)

2. TDD : Inserting a package in MVP containing the unit test cases.
3. Implementing the ways to get policy store:
- include as file
- HTTPS GET to public URI
- HTTPS POST to Lock Server OAuth protected /config endpoint
4. Implementation of audit logs request to Lock server.
5. Implementation of SSE request to Lock server.














