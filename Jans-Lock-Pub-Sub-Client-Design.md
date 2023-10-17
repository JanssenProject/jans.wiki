
![jans-lock-topology](https://github.com/JanssenProject/jans/assets/3717101/17f9fbe1-0ee9-40d6-91f7-14aa987ff5be)

## Overview

[OPA](https://openpolicyagent.org) is a [CNCF](https://cncf.io) project that provides a compact Policy Decision Point ("PDP") that runs as a sidecar locally. It is very performant because all data and policies are in memory. To be useful, you have to figure out how to keep the data and policies updated in real time. Jans Lock is proposed as a new component that uses a [Pub/Sub fanout topology](https://www.pubnub.com/guides/what-is-fan-out-software/) to push updates from Auth Server to distributed Lock clients, which call the OPA [bundles API](https://www.openpolicyagent.org/docs/latest/management-bundles/) to make real time data available for policy decisions in OPA. Lock should also download and push the latest OP signing public keys and OPA Policies (from Git).

We can look at any performant Pub/Sub solution for Auth Server. Lately, there is a trend to use Websockets for pub/sub topologies. However, we could also take advantage of established tools like ZeroMQ, which has a [Java embeddable distribution](https://github.com/zeromq/jeromq).

The main thing we want to make available to OPA are tokens--both access tokens and [transaction tokens](https://sgnl-ai.github.io/transaction-tokens/). To minimize the load on Auth Server, we should send reference ids to the Lock clients, not the token values. Each Lock client should then retreive the token values directly from the Database or Cache Service.

It's important that the size of the Lock client is small--maybe Quarkus v. Weld? 


