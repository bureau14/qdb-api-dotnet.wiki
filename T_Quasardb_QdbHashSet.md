# QdbHashSet Class
 

An unordered set in the database.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Quasardb_QdbEntry">Quasardb.QdbEntry</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Quasardb.QdbHashSet<br />
**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class QdbHashSet : QdbEntry
```

**VB**<br />
``` VB
Public NotInheritable Class QdbHashSet
	Inherits QdbEntry
```

**C++**<br />
``` C++
public ref class QdbHashSet sealed : public QdbEntry
```

**F#**<br />
``` F#
[<SealedAttribute>]
type QdbHashSet =  
    class
        inherit QdbEntry
    end
```

The QdbHashSet type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbHashSet_Contains">Contains</a></td><td>
Check is a value is in the set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbHashSet_Erase">Erase</a></td><td>
Removes a value from the set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbHashSet_Insert">Insert</a></td><td>
Add a new value if the set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbEntry_Remove">Remove</a></td><td>
Deletes the entry.
 (Inherited from <a href="T_Quasardb_QdbEntry">QdbEntry</a>.)</td></tr></table>&nbsp;
<a href="#qdbhashset-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Quasardb_QdbEntry_Alias">Alias</a></td><td>
The alias of the entry in the database.
 (Inherited from <a href="T_Quasardb_QdbEntry">QdbEntry</a>.)</td></tr></table>&nbsp;
<a href="#qdbhashset-class">Back to Top</a>

## Remarks
QdbHashSet can be constructed via <a href="M_Quasardb_QdbCluster_HashSet">HashSet(String)</a>.

## See Also


#### Reference
<a href="N_Quasardb">Quasardb Namespace</a><br />