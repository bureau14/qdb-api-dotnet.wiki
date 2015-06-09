# QdbInteger Class
 

An atomic integer in the database.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Quasardb_QdbEntry">Quasardb.QdbEntry</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Quasardb_QdbExpirableEntry">Quasardb.QdbExpirableEntry</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Quasardb.QdbInteger<br />
**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public sealed class QdbInteger : QdbExpirableEntry
```

**VB**<br />
``` VB
Public NotInheritable Class QdbInteger
	Inherits QdbExpirableEntry
```

**C++**<br />
``` C++
public ref class QdbInteger sealed : public QdbExpirableEntry
```

**F#**<br />
``` F#
[<SealedAttribute>]
type QdbInteger =  
    class
        inherit QdbExpirableEntry
    end
```

The QdbInteger type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbInteger_Add">Add</a></td><td>
Modifies the value of the integer in the database.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbExpirableEntry_ExpiresAt">ExpiresAt</a></td><td>
Sets an absolute expiry time.
 (Inherited from <a href="T_Quasardb_QdbExpirableEntry">QdbExpirableEntry</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbExpirableEntry_ExpiresFromNow">ExpiresFromNow</a></td><td>
Sets an relative expiry time.
 (Inherited from <a href="T_Quasardb_QdbExpirableEntry">QdbExpirableEntry</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbInteger_Get">Get</a></td><td>
Gets the value of the integer in the database.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbExpirableEntry_GetExpiryTime">GetExpiryTime</a></td><td>
Gets the expiry time.
 (Inherited from <a href="T_Quasardb_QdbExpirableEntry">QdbExpirableEntry</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbInteger_Put">Put</a></td><td>
Sets the value of the integer, fails if it already exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbEntry_Remove">Remove</a></td><td>
Deletes the entry.
 (Inherited from <a href="T_Quasardb_QdbEntry">QdbEntry</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Quasardb_QdbInteger_Update">Update</a></td><td>
Sets the value of the integer, fails if it already exists.</td></tr></table>&nbsp;
<a href="#qdbinteger-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Quasardb_QdbEntry_Alias">Alias</a></td><td>
The alias of the entry in the database.
 (Inherited from <a href="T_Quasardb_QdbEntry">QdbEntry</a>.)</td></tr></table>&nbsp;
<a href="#qdbinteger-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Quasardb">Quasardb Namespace</a><br />