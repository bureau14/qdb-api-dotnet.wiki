# QdbBlob.Put Method 
 

Sets the content, but fails if the blob already exists.

**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public void Put(
	byte[] content,
	Nullable<DateTime> expiryTime = null
)
```

**VB**<br />
``` VB
Public Sub Put ( 
	content As Byte(),
	Optional expiryTime As Nullable(Of DateTime) = Nothing
)
```

**C++**<br />
``` C++
public:
void Put(
	array<unsigned char>^ content, 
	Nullable<DateTime> expiryTime = nullptr
)
```

**F#**<br />
``` F#
member Put : 
        content : byte[] * 
        ?expiryTime : Nullable<DateTime> 
(* Defaults:
        let _expiryTime = defaultArg expiryTime null
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>content</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The new content of the blob.</dd><dt>expiryTime (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>)<br />Optional. The expiry time to set.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_Quasardb_Exceptions_QdbAliasAlreadyExistsException">QdbAliasAlreadyExistsException</a></td><td>The entry already exists.</td></tr></table>

## See Also


#### Reference
<a href="T_Quasardb_QdbBlob">QdbBlob Class</a><br /><a href="N_Quasardb">Quasardb Namespace</a><br />