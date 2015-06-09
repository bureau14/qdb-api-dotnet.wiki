# QdbBlob Class
 

A blob (unstructured data) in a quasardb database.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Quasardb_QdbEntry">Quasardb.QdbEntry</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Quasardb_QdbExpirableEntry">Quasardb.QdbExpirableEntry</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Quasardb.QdbBlob<br />
**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class QdbBlob : QdbExpirableEntry
```

**VB**<br />
``` VB
Public NotInheritable Class QdbBlob
	Inherits QdbExpirableEntry
```

**C++**<br />
``` C++
public ref class QdbBlob sealed : public QdbExpirableEntry
```

**F#**<br />
``` F#
[<SealedAttribute>]
type QdbBlob =  
    class
        inherit QdbExpirableEntry
    end
```

The QdbBlob type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbBlob_CompareAndSwap">CompareAndSwap</a></td><td>
Atomically compares and replaces the content when it matches.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbExpirableEntry_ExpiresAt">ExpiresAt</a></td><td>
Sets an absolute expiry time.
 (Inherited from <a href="T_Quasardb_QdbExpirableEntry">QdbExpirableEntry</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbExpirableEntry_ExpiresFromNow">ExpiresFromNow</a></td><td>
Sets an relative expiry time.
 (Inherited from <a href="T_Quasardb_QdbExpirableEntry">QdbExpirableEntry</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbBlob_Get">Get</a></td><td>
Gets the content.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbBlob_GetAndRemove">GetAndRemove</a></td><td>
Atomically gets the content and delete the blob.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbBlob_GetAndUpdate">GetAndUpdate</a></td><td>
Atomically gets the content and replaces it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbExpirableEntry_GetExpiryTime">GetExpiryTime</a></td><td>
Gets the expiry time.
 (Inherited from <a href="T_Quasardb_QdbExpirableEntry">QdbExpirableEntry</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbBlob_Put">Put</a></td><td>
Sets the content, but fails if the blob already exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbEntry_Remove">Remove</a></td><td>
Deletes the entry.
 (Inherited from <a href="T_Quasardb_QdbEntry">QdbEntry</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbBlob_RemoveIf">RemoveIf</a></td><td>
Atomically compares the content and deletes the blob when it matches.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbBlob_Update">Update</a></td><td>
Replaces the content.</td></tr></table>&nbsp;
<a href="#qdbblob-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Quasardb_QdbEntry_Alias">Alias</a></td><td>
The alias of the entry in the database.
 (Inherited from <a href="T_Quasardb_QdbEntry">QdbEntry</a>.)</td></tr></table>&nbsp;
<a href="#qdbblob-class">Back to Top</a>

## Remarks
QdbBlob can be constructed via <a href="M_Quasardb_QdbCluster_Blob">Blob(String)</a>.

## See Also


#### Reference
<a href="N_Quasardb">Quasardb Namespace</a><br />