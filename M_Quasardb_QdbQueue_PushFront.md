# QdbQueue.PushFront Method 
 

Enqueues a value at the beginning of the queue.

**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public void PushFront(
	byte[] content
)
```

**VB**<br />
``` VB
Public Sub PushFront ( 
	content As Byte()
)
```

**C++**<br />
``` C++
public:
void PushFront(
	array<unsigned char>^ content
)
```

**F#**<br />
``` F#
member PushFront : 
        content : byte[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>content</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The value to enqueue.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_Quasardb_Exceptions_QdbIncompatibleTypeException">QdbIncompatibleTypeException</a></td><td>The matching entry in the database is not a queue.</td></tr></table>

## See Also


#### Reference
<a href="T_Quasardb_QdbQueue">QdbQueue Class</a><br /><a href="N_Quasardb">Quasardb Namespace</a><br />