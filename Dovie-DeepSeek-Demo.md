
![dovie](https://github.com/user-attachments/assets/20990d4a-79ed-44b8-829f-f3be587f19e1)


```
title Dovie AI Demo: Permissioned Chat Bot


actor User
participant BOT
participant Deepseek
participant AS
participant API
participant OpenSearch
participant Disk
participant Plugin
participant Open Search Cedarling
participant Lock Server
participant ITDR


autonumber 1

User<->BOT: Invoke Bot
box over BOT: Dovie.ai\nStarting up!
BOT<->AS: Register
BOT<->AS: Get JWT Access Token
BOT->API: Get me all data for tenant Acme_Inc and Account Foo_Bar
API->OpenSearch: Return all data for tenant=acme_inc
OpenSearch<->Disk: fetch bits
OpenSearch->Plugin: Filter out unauthorized data
Plugin<->Open Search Cedarling: Authorize data against policies
Plugin->OpenSearch: data
OpenSearch->API: data
API->BOT: data
BOT<->Deepseek: train
BOT->User: Can I help you?
Open Search Cedarling->Lock Server: Send Logs
Lock Server->ITDR: Call ITDR API with identity-key corrolated data
```

* [View Sequence Diagram here](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIBEHsBuIYEECSdIFt4C5oAFSAJ2xAGcKR4A7SAE2gGEALAQ2GgCF5gAoQewDGweCWgBVCqX4AHdiVDCQC2l24B5ACrzFy1e3VZIcmZADWepSBVquqAMrWD96KkLoXtw8c1zIWkdIRWFWbzsjLlhKKwUbSONCcABXAHMQWgjfLn9A6GDQ1hZGRXBMtOy3ABl4YQsC0kRZeNco6HRtWAAlQX52FLFaFOwAI1JoAEZBaVIAHgBaAD4tbQJ0WkR4CxheAVH4AA9oJAnVggRkSAA6dhAAHSDgfQroFLkAQn5VxaWnAm6kAyFGAsh+y3+0AA4pAuAApADq2ncwmEkCo0G020C3x0EM8BBhXGwMHY4HA0AYnHY0AAZuJoKDaO1UMISQB9DbCaBGJis4TwFLGABi8Hg7O4in4HnQyzyQRCJDCANhKRItB55Mp1LpDKZUQAvCIOZlhPx5YUlaxfjEKBYCLTYWFoKMwBRzQEFUVlsl0pkCMKQOBQRJBVwhQNgKxxCAAF6MbXPfi+jK0X7yxpFEpUkjlWhpAioQbRkhxmBU548tJ3Wgg6ByeDlFTo5OpVNyz2W5WJ9gewJd1j49AECu9mXLc493HaG2QUzme2Mkg16fLWYkAjMIwdaCsSDgOTQACegoA-H2NQPs2UKstavVGiRmhvGrQmLU0u77w1gk-SMtOh6TcyQpQDuncTxoAAdzAYoQAYQJQGAI8Fh2I9oAFEgSEbTgE1HIA)

### Notes

* Although the diagram above only shows the Open Search Cedarling sending logs to the Lock Server, BOT, AS, and API also have Cedarling policy stores and logs. This is how we get a chain of custody from the device to the database (i.e. Zero Trust). 

* What if certain records for tenant Acme are labeled confidential, and there is a policy that no confidential information should be returned to the bot. 

 ### Some basic reference documents:
1. Opensearch lingo - https://www.instaclustr.com/blog/learning-opensearch-from-scratch-part-1/

2. Deepseek - Opensearch connector + BOT
https://opensearch.org/blog/OpenSearch-Now-Supports-DeepSeek-Chat-Models/


### Cedarling schema

- *Principal* : AI BOT
- *Action* : Read
- *Rescource* :  tickets
- *Context* : tenent = ABC, account = PQR, level = 1


**Entity Types**:
1. User: the human making the request
2. Bot: the software service (e.g. bot:SupportBot)
3. Tenant (e.g. Acme_Inc)
4. Account (e.g. Foo_Bar under Acme_Inc)
5. Ticket (a support ticket)

```
schema {
  entity User {
    roles: set<string>,
    tenant: Tenant,
    account: Account
  }

  entity Bot {
    // bots may be allowed to act on behalf of users
    authorized_users: set<User>
  }

  entity Tenant {}

  entity Account {
    tenant: Tenant
  }

  entity Ticket {
    tenant: Tenant,
    account: Account
  }

  action ViewTicket
}


```
### Policy
```
permit(
  principal: Bot,
  action == Action::"ViewTicket",
  resource: Ticket
)
when {
  // Acting on behalf of some user
  some user in principal.authorized_users
  if user.tenant == resource.tenant &&
     user.account == resource.account;
};
````

### Example:
```
User::"user:agent_1" {
  roles: ["support_agent"],
  tenant: Tenant::"tenant:Acme_Inc",
  account: Account::"account:Foo_Bar"
}

Bot::"bot:SupportBot" {
  authorized_users: [User::"user:agent_1"]
}

Ticket::"ticket:456" {
  tenant: Tenant::"tenant:Acme_Inc",
  account: Account::"account:Foo_Bar"
}

```
### Indices in Opensearch


|Index | Purpose|
|--|--|
|users | Store user metadata|
|tickets | Store ticket metadata & questions|
|ticket_answers | Store support answers|
