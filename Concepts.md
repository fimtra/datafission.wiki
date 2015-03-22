# Data Model
A context holds data. All data is represented using *records*. A record is a dictionary (or map) of key-value field pairs. The keys are strings that identify the field. The value of a field can be one of the following native types; 
 - `TextValue (String)`
 - `LongValue (8-byte integral)`
 - `DoubleValue (8-byte floating point)`
 - `BlobValue (byte[])`
 - `sub-map`

This allows a full range of data attributes to be modelled using a record.

Records are identified by a name. The name of a record is unique within its declaring context.

## Nesting
A record allows nesting of record structures by using a sub-map to represent the nested record structure. However, unlike a record, a sub-map does not allow further nesting. This means that nesting is limited to a depth of 1; a parent record with many child sub-maps. 

A nesting depth of 1 using sub-maps provides a simple mechanism for describing 2 dimensional data structures. This is sufficient, for example, to represent the data in a database table. 

## Atomic Changes
An *atomic change* to a record defines a group of fields and their values that change in a single transactional action. Observers of records only receive atomic changes. The scope of an atomic change is defined by the publisher. 

Atomic changes provide consistency for record changes, a natural delta (incremental change) mechanism for sending record changes and a means to control data publishing rates.
**Example**
To explain the concept further, consider the following “FooBar” record with this initial field state:
 
    +----------------+
    | Record: FooBar |
    +--------+-------+
    | Field1 | 0     |
    +--------+-------+
    | Field2 | 0     |
    +--------+-------+
    | Field3 | 0     |
    +--------+-------+

The following sequence of independent changes occurs to the record in the publisher; 
 1. Field1 value set to 1
 2. Field2 removed
 3. Field1 value set to 2
 4. Field4 added with value 15

When the publisher publishes the atomic change to this record, all the independent changes above are combined into a single atomic change and distributed to observers.

Observers of the FooBar record see the record state change, atomically, from the initial state above to this below:

    +----------------+
    | Record: FooBar |
    +--------+-------+
    | Field1 | 2     |
    +--------+-------+
    | Field3 | 0     |
    +--------+-------+
    | Field4 | 15    |
    +--------+-------+

The structure of the record, as seen by observers, changes in a single atomic action. At the observer end, the atomic change is applied to the local copy of the record resulting in the resolved, new state.

A publisher can, of course, publish an atomic change for every single field change to a record. However, this approach can be inefficient for rapidly changing data sets and causes unnecessary network traffic.

## Image-on-subscribe
The concept of ‘image-on-subscribe’, in the context of real-time data systems, describes the pattern where a subscriber for data receives a current image of the data when it subscribes and after that receives only the deltas (incremental changes) of the initial image. The key principle of image-on-subscribe semantics is that the subscriber must start consuming deltas from the point-in-time that the image represents, otherwise the state of the data item is incoherent.

All data model subscription follows the image-on-subscribe pattern. The atomic changes to the records are the deltas. Records include a publish sequence number that is used to ensure received atomic changes are in the expected sequence. An out of sequence atomic change results in a re-sync operation for the record.

## Data Flow
Data flow is one-way between a context and proxy. The context holds the records that change and distributes the changes to the connected proxies that have subscribed for the records. This reflects a general pattern that exists in all real-time data systems; data updates flow from publisher to subscriber.

In contrast to this, RPC invocation is in the opposite direction; from proxy to context. This also reflects another general pattern in real-time data systems where the publisher exposes control procedures that can be invoked by the subscribers.

# Event Model
Datafission uses a bespoke task queue that makes efficient use of available threads. Real-time data systems require tasks in different contexts to be executed in-order; many systems designs end up having single-threaded executors to handle task processing for a single context, leading to a proliferation of threads that, most of the time, are idle.

Datafission addresses this by having a pool of threads that execute tasks from a specialised task queue that manages two genres of tasks:
  1. Sequential tasks; these are tasks that are maintained in sequence with respect to their context. 
  2. Coalescing tasks; these are tasks that can replace earlier, un-executed tasks, in the same context.

Both task genres declare the context they are bound to. These two task genres ensure in-order execution of tasks and skipping of old, out-of-date tasks using a single pool of threads. By sizing the thread pool to be the same number as the available cores a very efficient task processing engine exists that does not suffer from thread context switching.

The diagram below illustrates the composition of the task queue. The queue can be thought of as being a linked-list of task contexts. Each task context has its own internal queue of tasks that are bound to the same context. In the diagram, there are four task contexts in the queue diagram, three are sequential and one is coalescing (the diamond). 


![](https://github.com/fimtra/datafission/blob/master/docs/images/task%20queue%20concepts%201.png)

When a sequential task is added to the task queue, it is added to the end of the internal queue for its matching task context. This ensures in-order execution of all the tasks in that context. In contrast, a coalescing task will simply overwrite its entry in its task context.

On execution of a sequential task context, the first task in the task context’s internal queue is removed and executed by a thread in the pool then the entire task context is re-added to the back of the task queue and the next task context is taken from the queue. 

![](https://github.com/fimtra/datafission/blob/master/docs/images/task%20queue%20concepts%202.png)

As the thread pool number increases, so does the through-put of task context execution and a maximum execution parallelism of task contexts equal to the number of threads in the pool.

## Core Threads
The threads in the thread pool associated with the task queue are known as the “core threads”. There is only one thread pool and task queue per virtual machine (VM). This is a key concept as it means that all proxy and service instances running in the same VM share the processing throughput of the core threads. 

## Event Stall
Blocking a core thread can cause an *event stall* scenario where there are no more core threads available to process any events. The only methods where application code can possibly block a core thread are the `IRecordListener.onChange` and `IRpcExecutionHandler.execute` methods. So long as these are efficiently coded, an event stall cannot happen.

# Connectivity
## End-point Address
Datafission describes a connection in terms of an `EndPointAddress`. This is used to abstract the connection point of a publisher from the technology implementation specifics. In TCP terms, the end point address for a publisher is a server socket. 

An end point address is composed of a node and a port. The node is typically the IP address of the host the service runs on. The port is a TCP port. However these two components of an endpoint can quite easily be translated into a topic-space address for a message-oriented technology.

## Connection Monitoring
All connections between a publisher and proxy are monitored for aliveness. This is achieved by every VM having a `ConnectionWatchdog` that monitors connections. When a connection is established, the `ConnectionWatchdog` starts to monitor it. The watchdog periodically sends a heartbeat message to all registered connections and checks each connection to verify that a heartbeat (or data) has been received from the other end of the connection (received data can count as a heartbeat). If no heartbeat or data has been received for a specified number of periods (default 3, period default 5000ms) then the watchdog closes the connection. If a heartbeat cannot be sent, the watchdog also closes the connection.

## Connection Auto-Reconnect
If a connection between a publisher and a proxy closes unexpectedly (i.e. without the proxy being destroyed), the proxy re-initiates the connection. When the connection is re-established, the proxy re-subscribes for all records that were previously subscribed for. This mechanism ensures that auto-reconnect occurs and also ensures that all data in the proxy is refreshed and is live.

# Remote Procedure Calls
Datafission has a native RPC framework that allows a Context to expose functions that can be invoked remotely. The framework has a unique feature: a 2-phase timeout. The phases for a timeout are:
    
    +--------------------+-------------------------------------------------------------------------------------------------------+
    | Phase              | Description                                                                                           |
    +--------------------+-------------------------------------------------------------------------------------------------------+
    | Execution start    | This is the time between invoking in the proxy and the RPC execution starting in the remote context.  |
    +--------------------+-------------------------------------------------------------------------------------------------------+
    | Execution duration | This is the time allowed for the execution to complete after it has started in the remote context.    |
    +--------------------+-------------------------------------------------------------------------------------------------------+


The timeouts are defined when executing the RPC, by default they are both 5 seconds.

## Threading issues for RPCs
**WARNING:** if an RPC is invoked from the body of the `IRecordListener.onChange` method or the body of the `IRpcExecutionHandler.execute` method, there is an event stall danger.
However, it is always safe to execute an RPC using the executeNoReponse method as there is no response and thus no thread blocking.

# Fast-producer scenarios
A proxy has no control over the record publishing rate of the context it is connected to. To solve the situation where the data rates are too fast for application code in the `IRecordListener.onChange` to process efficiently, the listener can be replaced with a `CoalescingRecordListener`. This provides a means to consume the updates from the remote context, batch them up and essentially produce an atomic change representing multiple atomic changes made to the record.

However the `CoalescingRecordListener` cannot be used if the service publishes discrete changes that cannot be coalesced into a single, bigger change.