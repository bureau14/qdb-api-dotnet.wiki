# QdbBlob.GetAndUpdate Method 
 

Atomically gets the content and replaces it.

**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public byte[] GetAndUpdate(
	byte[] content,
	Nullable<DateTime> expiryTime = null
)
```

**VB**<br />
``` VB
Public Function GetAndUpdate ( 
	content As Byte(),
	Optional expiryTime As Nullable(Of DateTime) = Nothing
) As Byte()
```

**C++**<br />
``` C++
public:
array<unsigned char>^ GetAndUpdate(
	array<unsigned char>^ content, 
	Nullable<DateTime> expiryTime = nullptr
)
```

**F#**<br />
``` F#
member GetAndUpdate : 
        content : byte[] * 
        ?expiryTime : Nullable<DateTime> 
(* Defaults:
        let _expiryTime = defaultArg expiryTime null
*)
-> byte[] 

```


#### Parameters
&nbsp;<dl><dt>content</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The new content of the blob.</dd><dt>expiryTime (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>)<br />Optional. The new expiry time of the blob.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />The previous content of the blob.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_Quasardb_Exceptions_QdbAliasNotFoundException">QdbAliasNotFoundException</a></td><td>The blob is not present in the database.</td></tr><tr><td><a href="T_Quasardb_Exceptions_QdbIncompatibleTypeException">QdbIncompatibleTypeException</a></td><td>The database entry is not a blob.</td></tr></table>

## See Also


#### Reference
<a href="T_Quasardb_QdbBlob">QdbBlob Class</a><br /><a href="N_Quasardb">Quasardb Namespace</a><br />