# QdbExpirableEntry Class
 

An entry which can have an expiry time..


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Quasardb_QdbEntry">Quasardb.QdbEntry</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Quasardb.QdbExpirableEntry<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Quasardb_QdbBlob">Quasardb.QdbBlob</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Quasardb_QdbInteger">Quasardb.QdbInteger</a><br />
**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public class QdbExpirableEntry : QdbEntry
```

**VB**<br />
``` VB
Public Class QdbExpirableEntry
	Inherits QdbEntry
```

**C++**<br />
``` C++
public ref class QdbExpirableEntry : public QdbEntry
```

**F#**<br />
``` F#
type QdbExpirableEntry =  
    class
        inherit QdbEntry
    end
```

The QdbExpirableEntry type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbExpirableEntry_ExpiresAt">ExpiresAt</a></td><td>
Sets an absolute expiry time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbExpirableEntry_ExpiresFromNow">ExpiresFromNow</a></td><td>
Sets an relative expiry time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbExpirableEntry_GetExpiryTime">GetExpiryTime</a></td><td>
Gets the expiry time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbEntry_Remove">Remove</a></td><td>
Deletes the entry.
 (Inherited from <a href="T_Quasardb_QdbEntry">QdbEntry</a>.)</td></tr></table>&nbsp;
<a href="#qdbexpirableentry-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Quasardb_QdbEntry_Alias">Alias</a></td><td>
The alias of the entry in the database.
 (Inherited from <a href="T_Quasardb_QdbEntry">QdbEntry</a>.)</td></tr></table>&nbsp;
<a href="#qdbexpirableentry-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Quasardb">Quasardb Namespace</a><br />