# QdbBlob.GetAndRemove Method 
 

Atomically gets the content and delete the blob.

**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public byte[] GetAndRemove()
```

**VB**<br />
``` VB
Public Function GetAndRemove As Byte()
```

**C++**<br />
``` C++
public:
array<unsigned char>^ GetAndRemove()
```

**F#**<br />
``` F#
member GetAndRemove : unit -> byte[] 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />The previous content of the blob.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_Quasardb_Exceptions_QdbAliasNotFoundException">QdbAliasNotFoundException</a></td><td>The blob is not present in the database.</td></tr><tr><td><a href="T_Quasardb_Exceptions_QdbIncompatibleTypeException">QdbIncompatibleTypeException</a></td><td>The database entry is not a blob.</td></tr></table>

## See Also


#### Reference
<a href="T_Quasardb_QdbBlob">QdbBlob Class</a><br /><a href="N_Quasardb">Quasardb Namespace</a><br />