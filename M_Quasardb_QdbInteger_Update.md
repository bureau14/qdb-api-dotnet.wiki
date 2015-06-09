# QdbInteger.Update Method 
 

Sets the value of the integer, fails if it already exists.

**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public void Update(
	long value
)
```

**VB**<br />
``` VB
Public Sub Update ( 
	value As Long
)
```

**C++**<br />
``` C++
public:
void Update(
	long long value
)
```

**F#**<br />
``` F#
member Update : 
        value : int64 -> unit 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The new value of the integer.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_Quasardb_Exceptions_QdbIncompatibleTypeException">QdbIncompatibleTypeException</a></td><td>The entry in the database is not an integer.</td></tr></table>

## See Also


#### Reference
<a href="T_Quasardb_QdbInteger">QdbInteger Class</a><br /><a href="N_Quasardb">Quasardb Namespace</a><br />