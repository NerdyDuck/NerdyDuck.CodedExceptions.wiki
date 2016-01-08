# CodedArgumentNullOrEmptyException Constructor (Int32, String, String)
 

Initializes a new instance of the <a href="7491ffe7-12d2-ceee-5217-f07db484f9c1">CodedArgumentNullOrEmptyException</a> class with a specified HRESULT value, an error message and the name of the parameter that causes this exception.

**Namespace:**&nbsp;<a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions</a><br />**Assembly:**&nbsp;NerdyDuck.CodedExceptions (in NerdyDuck.CodedExceptions.dll) Version: 1.1.2.0 (1.1.2.0)

## Syntax

**C#**<br />
``` C#
public CodedArgumentNullOrEmptyException(
	int hresult,
	string paramName,
	string message
)
```

**VB**<br />
``` VB
Public Sub New ( 
	hresult As Integer,
	paramName As String,
	message As String
)
```

**C++**<br />
``` C++
public:
CodedArgumentNullOrEmptyException(
	int hresult, 
	String^ paramName, 
	String^ message
)
```


#### Parameters
&nbsp;<dl><dt>hresult</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The HRESULT that describes the error.</dd><dt>paramName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the parameter that caused the current exception.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The error message that explains the reason for the exception.</dd></dl>

## Remarks

This constructor initializes the <a href="http://msdn2.microsoft.com/en-us/library/9btwf6wk" target="_blank">Message</a> property of the new instance using the value of the *message* parameter. The content of the message parameter is intended to be understood by humans. The caller of this constructor is required to ensure that this string has been localized for the current system culture.

This constructor initializes the <a href="http://msdn2.microsoft.com/en-us/library/69xy8t8x" target="_blank">ParamName</a> property of the new instance using *paramName*. The content of *paramName* is intended to be understood by humans.

See the <a href="http://msdn.microsoft.com/en-us/library/cc231198.aspx">HRESULT definition at MSDN</a> for more information about the definition of HRESULT values.


## See Also


#### Reference
<a href="7491ffe7-12d2-ceee-5217-f07db484f9c1">CodedArgumentNullOrEmptyException Class</a><br /><a href="221693d5-4452-0497-f08d-1e65f24ce6ec">CodedArgumentNullOrEmptyException Overload</a><br /><a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions Namespace</a><br />
