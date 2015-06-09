# QdbInteger.Add Method 
 

Modifies the value of the integer in the database.

**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public long Add(
	long addend
)
```

**VB**<br />
``` VB
Public Function Add ( 
	addend As Long
) As Long
```

**C++**<br />
``` C++
public:
long long Add(
	long long addend
)
```

**F#**<br />
``` F#
member Add : 
        addend : int64 -> int64 

```


#### Parameters
&nbsp;<dl><dt>addend</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The value to add.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />The new value of the integer in the database.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_Quasardb_Exceptions_QdbIncompatibleTypeException">QdbIncompatibleTypeException</a></td><td>The entry in the database is not an integer.</td></tr></table>

## See Also


#### Reference
<a href="T_Quasardb_QdbInteger">QdbInteger Class</a><br /><a href="N_Quasardb">Quasardb Namespace</a><br />