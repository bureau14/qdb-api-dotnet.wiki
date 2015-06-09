# QdbAliasAlreadyExistsException.Message Property 
 

Gets a message that describes the current exception.

**Namespace:**&nbsp;<a href="N_Quasardb_Exceptions">Quasardb.Exceptions</a><br />**Assembly:**&nbsp;Quasardb (in Quasardb.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public override string Message { get; }
```

**VB**<br />
``` VB
Public Overrides ReadOnly Property Message As String
	Get
```

**C++**<br />
``` C++
public:
virtual property String^ Message {
	String^ get () override;
}
```

**F#**<br />
``` F#
abstract Message : string with get
override Message : string with get
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The error message that explains the reason for the exception, or an empty string("").

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/b4sz7awd" target="_blank">_Exception.Message</a><br />

## See Also


#### Reference
<a href="T_Quasardb_Exceptions_QdbAliasAlreadyExistsException">QdbAliasAlreadyExistsException Class</a><br /><a href="N_Quasardb_Exceptions">Quasardb.Exceptions Namespace</a><br />