![](https://github.com/fimtra/datafission/blob/master/docs/images/work-in-progress.png)

# Architecture Overview

![](https://github.com/fimtra/datafission/blob/master/docs/images/datafission%20architecture.png)

Context

A Context holds records. All record management and subscription activities go through this. A ProxyContext provides READ-ONLY access to record changes in a remote Context. It is an important concept that records can only be changed in the local Context; a ProxyContext cannot change records in the remote Context. Note that a ProxyContext uses its own local Context to replicate the records and changes received from the remote Context.

Connections

A Context can support TCP connections to multiple ProxyContexts. The record subscriptions are managed per connected ProxyContext. If a TCP connection fails or a Context bounces, the ProxyContext will continue to re-connect. On reconnecting, the ProxyContext will re-sync all subscribed records with the Context.

Remote Procedure Calls

A Context can publish RPCs that a ProxyContext can invoke; this provides functional interaction between a Context and ProxyContext.

## System Records
Every context has five special records called *system records*. These capture information about the state of the context. **System records are read-only for application code.**

  - `ContextRecords       : Holds the name of all the records created.`  
  - `ContextSubscriptions : Holds the number of subscriptions per record.`
  - `ContextRpcs          : Holds the RPCs published.`
  - `ContextConnections   : Holds all connections and the connection attributes.`
  - `ContextStatus        : Holds other status attribute information.`