# QdbBlob.CompareAndSwap Method 
 

Atomically compares and replaces the content when it matches.

**Namespace:**&nbsp;<a href="N_Quasardb">Quasardb</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public byte[] CompareAndSwap(
	byte[] content,
	byte[] comparand,
	Nullable<DateTime> expiryTime = null
)
```

**VB**<br />
``` VB
Public Function CompareAndSwap ( 
	content As Byte(),
	comparand As Byte(),
	Optional expiryTime As Nullable(Of DateTime) = Nothing
) As Byte()
```

**C++**<br />
``` C++
public:
array<unsigned char>^ CompareAndSwap(
	array<unsigned char>^ content, 
	array<unsigned char>^ comparand, 
	Nullable<DateTime> expiryTime = nullptr
)
```

**F#**<br />
``` F#
member CompareAndSwap : 
        content : byte[] * 
        comparand : byte[] * 
        ?expiryTime : Nullable<DateTime> 
(* Defaults:
        let _expiryTime = defaultArg expiryTime null
*)
-> byte[] 

```


#### Parameters
&nbsp;<dl><dt>content</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The new content to put in the blob.</dd><dt>comparand</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The content to be compared to.</dd><dt>expiryTime (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>)<br />The expiry time to set if the blob's content is replaced.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />The previous content of the blob.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_Quasardb_Exceptions_QdbAliasNotFoundException">QdbAliasNotFoundException</a></td><td>The blob is not present in the database.</td></tr><tr><td><a href="T_Quasardb_Exceptions_QdbIncompatibleTypeException">QdbIncompatibleTypeException</a></td><td>The database entry is not a blob.</td></tr></table>

## See Also


#### Reference
<a href="T_Quasardb_QdbBlob">QdbBlob Class</a><br /><a href="N_Quasardb">Quasardb Namespace</a><br />