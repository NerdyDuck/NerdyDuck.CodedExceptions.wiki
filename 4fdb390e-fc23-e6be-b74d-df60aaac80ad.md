# CodedException Constructor (String, Exception)
Add header content 

Initializes a new instance of the <a href="bc1864da-d2b4-edc9-6d38-011fdb628d53">CodedException</a> class with a specified error message and a reference to the inner exception that is the cause of this exception.

**Namespace:**&nbsp;<a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions</a><br />**Assembly:**&nbsp;NerdyDuck.CodedExceptions (in NerdyDuck.CodedExceptions.dll) Version: 1.0.0+build.2

## Syntax

**C#**<br />
``` C#
public CodedException(
	string message,
	Exception innerException
)
```

**VB**<br />
``` VB
Public Sub New ( 
	message As String,
	innerException As Exception
)
```

**C++**<br />
``` C++
public:
CodedException(
	String^ message, 
	Exception^ innerException
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The error message that explains the reason for the exception.</dd><dt>innerException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The exception that is the cause of the current exception, or a null reference (`Nothing` in Visual Basic) if no inner exception is specified.</dd></dl>

## See Also


#### Reference
<a href="bc1864da-d2b4-edc9-6d38-011fdb628d53">CodedException Class</a><br /><a href="b271dba5-456f-74b7-9cb1-9c12b9d725c7">CodedException Overload</a><br /><a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions Namespace</a><br />