# QdbHashSet.Contains Method 
 

Check is a value is in the set.

**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool Contains(
	byte[] content
)
```

**VB**<br />
``` VB
Public Function Contains ( 
	content As Byte()
) As Boolean
```

**C++**<br />
``` C++
public:
bool Contains(
	array<unsigned char>^ content
)
```

**F#**<br />
``` F#
member Contains : 
        content : byte[] -> bool 

```


#### Parameters
&nbsp;<dl><dt>content</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The value to remove.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the value is present, false if not.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_Quasardb_Exceptions_QdbIncompatibleTypeException">QdbIncompatibleTypeException</a></td><td>The entry in the database is not a hash-set.</td></tr></table>

## See Also


#### Reference
<a href="T_Quasardb_QdbHashSet">QdbHashSet Class</a><br /><a href="N_Quasardb">Quasardb Namespace</a><br />