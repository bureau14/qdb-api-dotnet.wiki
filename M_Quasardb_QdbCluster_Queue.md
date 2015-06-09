# QdbCluster.Queue Method 
 

Return a <a href="T_Quasardb_QdbQueue">QdbQueue</a> with the specified alias.

**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public QdbQueue Queue(
	string alias
)
```

**VB**<br />
``` VB
Public Function Queue ( 
	alias As String
) As QdbQueue
```

**C++**<br />
``` C++
public:
QdbQueue^ Queue(
	String^ alias
)
```

**F#**<br />
``` F#
member Queue : 
        alias : string -> QdbQueue 

```


#### Parameters
&nbsp;<dl><dt>alias</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The alias of the queue in the database.</dd></dl>

#### Return Value
Type: <a href="T_Quasardb_QdbQueue">QdbQueue</a><br />A <a href="T_Quasardb_QdbQueue">QdbQueue</a>.

## Remarks
No operation is performed in the database.

## See Also


#### Reference
<a href="T_Quasardb_QdbCluster">QdbCluster Class</a><br /><a href="N_Quasardb">Quasardb Namespace</a><br />