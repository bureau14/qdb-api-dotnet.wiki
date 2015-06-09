# QdbCluster.HashSet Method 
 

Return a <a href="T_Quasardb_QdbHashSet">QdbHashSet</a> with the specified alias.

**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public QdbHashSet HashSet(
	string alias
)
```

**VB**<br />
``` VB
Public Function HashSet ( 
	alias As String
) As QdbHashSet
```

**C++**<br />
``` C++
public:
QdbHashSet^ HashSet(
	String^ alias
)
```

**F#**<br />
``` F#
member HashSet : 
        alias : string -> QdbHashSet 

```


#### Parameters
&nbsp;<dl><dt>alias</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The alias of the hash-set in the database.</dd></dl>

#### Return Value
Type: <a href="T_Quasardb_QdbHashSet">QdbHashSet</a><br />A HashSet(String).

## Remarks
No operation is performed in the database.

## See Also


#### Reference
<a href="T_Quasardb_QdbCluster">QdbCluster Class</a><br /><a href="N_Quasardb">Quasardb Namespace</a><br />