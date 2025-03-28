
sequenceDiagram
    title Dovie AI Demo: Permissioned Chat Bot

    actor User
    participant BOT
    participant AS
    participant API
    participant OpenSearch
    participant Disk
    participant Plugin
    participant Open Search Cedarling
    participant Deepseek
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

Tada