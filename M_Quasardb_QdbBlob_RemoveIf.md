# QdbBlob.RemoveIf Method 
 

Atomically compares the content and deletes the blob when it matches.

**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool RemoveIf(
	byte[] comparand
)
```

**VB**<br />
``` VB
Public Function RemoveIf ( 
	comparand As Byte()
) As Boolean
```

**C++**<br />
``` C++
public:
bool RemoveIf(
	array<unsigned char>^ comparand
)
```

**F#**<br />
``` F#
member RemoveIf : 
        comparand : byte[] -> bool 

```


#### Parameters
&nbsp;<dl><dt>comparand</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The content to compare to.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if remove, false if not.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_Quasardb_Exceptions_QdbAliasNotFoundException">QdbAliasNotFoundException</a></td><td>The blob is not present in the database.</td></tr><tr><td><a href="T_Quasardb_Exceptions_QdbIncompatibleTypeException">QdbIncompatibleTypeException</a></td><td>The database entry is not a blob.</td></tr></table>

## See Also


#### Reference
<a href="T_Quasardb_QdbBlob">QdbBlob Class</a><br /><a href="N_Quasardb">Quasardb Namespace</a><br />