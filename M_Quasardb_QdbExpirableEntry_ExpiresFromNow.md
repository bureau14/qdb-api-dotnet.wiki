# QdbExpirableEntry.ExpiresFromNow Method 
 

Sets an relative expiry time.

**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public void ExpiresFromNow(
	TimeSpan ttl
)
```

**VB**<br />
``` VB
Public Sub ExpiresFromNow ( 
	ttl As TimeSpan
)
```

**C++**<br />
``` C++
public:
void ExpiresFromNow(
	TimeSpan ttl
)
```

**F#**<br />
``` F#
member ExpiresFromNow : 
        ttl : TimeSpan -> unit 

```


#### Parameters
&nbsp;<dl><dt>ttl</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">System.TimeSpan</a><br />The relative expiry time.</dd></dl>

## See Also


#### Reference
<a href="T_Quasardb_QdbExpirableEntry">QdbExpirableEntry Class</a><br /><a href="N_Quasardb">Quasardb Namespace</a><br />