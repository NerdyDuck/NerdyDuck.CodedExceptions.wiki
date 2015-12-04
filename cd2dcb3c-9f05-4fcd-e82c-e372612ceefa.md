# CodedArgumentNullOrWhiteSpaceException Constructor (Int32, String, Exception)
 

Initializes a new instance of the <a href="6327f32c-62fe-f45e-69a7-d1a166b8a0f7">CodedArgumentNullOrWhiteSpaceException</a> class with a specified HRESULT value, an error message and a reference to the inner exception that is the cause of this exception.

**Namespace:**&nbsp;<a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions</a><br />**Assembly:**&nbsp;NerdyDuck.CodedExceptions (in NerdyDuck.CodedExceptions.dll) Version: 1.1.1.0 (1.1.1.0)

## Syntax

**C#**<br />
``` C#
public CodedArgumentNullOrWhiteSpaceException(
	int hresult,
	string message,
	Exception innerException
)
```

**VB**<br />
``` VB
Public Sub New ( 
	hresult As Integer,
	message As String,
	innerException As Exception
)
```

**C++**<br />
``` C++
public:
CodedArgumentNullOrWhiteSpaceException(
	int hresult, 
	String^ message, 
	Exception^ innerException
)
```


#### Parameters
&nbsp;<dl><dt>hresult</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The HRESULT that describes the error.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The error message that explains the reason for the exception.</dd><dt>innerException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The exception that is the cause of the current exception.</dd></dl>

## Remarks

This constructor initializes the <a href="http://msdn2.microsoft.com/en-us/library/9btwf6wk" target="_blank">Message</a> property of the new instance using the value of the *message* parameter. The content of the message parameter is intended to be understood by humans. The caller of this constructor is required to ensure that this string has been localized for the current system culture.

See the <a href="http://msdn.microsoft.com/en-us/library/cc231198.aspx">HRESULT definition at MSDN</a> for more information about the definition of HRESULT values.


## See Also


#### Reference
<a href="6327f32c-62fe-f45e-69a7-d1a166b8a0f7">CodedArgumentNullOrWhiteSpaceException Class</a><br /><a href="2b04b9e2-bb5d-565e-c853-1cbe234c2e35">CodedArgumentNullOrWhiteSpaceException Overload</a><br /><a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions Namespace</a><br />
