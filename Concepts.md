![](https://github.com/fimtra/datafission/blob/master/docs/images/work-in-progress.png)

# Data Model
A context holds data. All data is represented using *records*. A record is a dictionary (or map) of key-value field pairs. The keys are strings that identify the field. The value of a field can be one of the following native types; 
 - TextValue (String)
 - LongValue (8-byte integral)
 - DoubleValue (8-byte floating point)
 - BlobValue (byte[])
 - sub-map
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
**COMING NEXT**