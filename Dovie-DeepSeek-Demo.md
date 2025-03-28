```
title Dovie an AI Permissioned Chat Bot
autonumber 1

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

* [View Sequence Diagram here](https://sequencediagram.org/index.html#initialData=C4S2BsFMAIBEHsBuIYEECSdIFt4C5oAFSAJ2xAGcKR4A7SAE2gGEALAQ2GgCF5gAoQewDGweCWgBVCqX4AHdiVDCQC2l24B5ACrzFy1e3XRUAZT1KQKtV1SF0Fgzeia5kWqciLhrR1cPGsJQA1n7WRlyE4ACuAOYgtGEBXK7u0J7erCyMiuAJsUnOsJCQcjKQoQqW4cYAMvDCwemkiLJVThHQ6NqwAEqC-OzRYrTR2ABGpNAAjILSpAA8ALQAfFraBOi0iPDBMLwC4-AAHtBIU+sECMiQAHTsIAA6HsD6+dDRcgCE-OvLK2YCL1IPEKMBZH9VoDoABxSBcABSAHVtCZhMJIFRoNpdu5fjoofYCHCuNgYOxwOBoAxOOxoAAzcTQcG0TqoYRkgD6W2E0CMTHZwng0WMADF4PBOdxFPw7OhVqkPF4SD4gfDoiRaHzKdTaQymSyIgBeERchLCfiKjIq1j-IIUYIEenwnzQcZgCiWtxKzKrKJxBIEUUgcDgiTCrgiobAVjiEAAL0Yute-H98Vo-0VzUy2RpJDytFiBFQw1jJATMBprz5sQetDB0Dk8DyKkxqZi6YV3utquT7C97h7rEJ6AIVf7ctWlz7+O0dpKZRKjuZJDrs9W8xIBGYRi60FYkHAcmgAE9hQB+Adaoe53L5Vb1RrNEitLfNWhMeqxT2PpqeF+kKs3R9NuFJUsBvQmPY0AAO5gFkIAMO4oDACeSx7Ce0BCiQJDNpwSbjkAA)