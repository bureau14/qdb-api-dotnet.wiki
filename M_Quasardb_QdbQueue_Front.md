# QdbQueue.Front Method 
 

Gets the value at the beginning of the queue.

**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public byte[] Front()
```

**VB**<br />
``` VB
Public Function Front As Byte()
```

**C++**<br />
``` C++
public:
array<unsigned char>^ Front()
```

**F#**<br />
``` F#
member Front : unit -> byte[] 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />The value at the beginning of the queue.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_Quasardb_Exceptions_QdbAliasNotFoundException">QdbAliasNotFoundException</a></td><td>The queue doesn't exists in the database.</td></tr><tr><td><a href="T_Quasardb_Exceptions_QdbIncompatibleTypeException">QdbIncompatibleTypeException</a></td><td>The matching entry in the database is not a queue.</td></tr></table>

## See Also


#### Reference
<a href="T_Quasardb_QdbQueue">QdbQueue Class</a><br /><a href="N_Quasardb">Quasardb Namespace</a><br />