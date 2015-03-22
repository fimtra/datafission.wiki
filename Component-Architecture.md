![](https://github.com/fimtra/datafission/blob/master/docs/images/work-in-progress.png)

## System Records
Every context has five special records called *system records*. These capture information about the state of the context. **System records are read-only for application code.**

    +----------------------+-----------------------------------------------------------+
    | System record name   | Purpose                                                   |
    +----------------------+-----------------------------------------------------------+
    | ContextRecords       | Holds the name of all the records created.                |
    +----------------------+-----------------------------------------------------------+
    | ContextSubscriptions | Holds the number of subscriptions per record.             |
    +----------------------+-----------------------------------------------------------+
    | ContextRpcs          | Holds the RPCs published.                                 |
    +----------------------+-----------------------------------------------------------+
    | ContextConnections   | Holds all connections and the connection attributes.      |
    +----------------------+-----------------------------------------------------------+
    | ContextStatus        | Holds other status attribute information.                 |
    +----------------------+-----------------------------------------------------------+
