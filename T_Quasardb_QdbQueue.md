# QdbQueue Class
 

A queue in the database.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Quasardb_QdbEntry">Quasardb.QdbEntry</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Quasardb.QdbQueue<br />
**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class QdbQueue : QdbEntry
```

**VB**<br />
``` VB
Public NotInheritable Class QdbQueue
	Inherits QdbEntry
```

**C++**<br />
``` C++
public ref class QdbQueue sealed : public QdbEntry
```

**F#**<br />
``` F#
[<SealedAttribute>]
type QdbQueue =  
    class
        inherit QdbEntry
    end
```

The QdbQueue type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbQueue_Back">Back</a></td><td>
Gets the value at the end of the queue.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbQueue_Front">Front</a></td><td>
Gets the value at the beginning of the queue.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbQueue_PopBack">PopBack</a></td><td>
Dequeues a value from the end of the queue.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbQueue_PopFront">PopFront</a></td><td>
Dequeues a value from the beginning of the queue.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbQueue_PushBack">PushBack</a></td><td>
Enqueues a value at the end of the queue.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbQueue_PushFront">PushFront</a></td><td>
Enqueues a value at the beginning of the queue.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbEntry_Remove">Remove</a></td><td>
Deletes the entry.
 (Inherited from <a href="T_Quasardb_QdbEntry">QdbEntry</a>.)</td></tr></table>&nbsp;
<a href="#qdbqueue-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Quasardb_QdbEntry_Alias">Alias</a></td><td>
The alias of the entry in the database.
 (Inherited from <a href="T_Quasardb_QdbEntry">QdbEntry</a>.)</td></tr></table>&nbsp;
<a href="#qdbqueue-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Quasardb">Quasardb Namespace</a><br />