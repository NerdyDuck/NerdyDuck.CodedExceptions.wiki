# CodedArgumentException Constructor (String, String)
Add header content 

Initializes a new instance of the <a href="8312ff00-0c4d-6525-7112-9d96e7c471fd">CodedArgumentException</a> class with a specified error message and the name of the parameter that causes this exception.

**Namespace:**&nbsp;<a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions</a><br />**Assembly:**&nbsp;NerdyDuck.CodedExceptions (in NerdyDuck.CodedExceptions.dll) Version: 1.0.0+build.2

## Syntax

**C#**<br />
``` C#
public CodedArgumentException(
	string message,
	string paramName
)
```

**VB**<br />
``` VB
Public Sub New ( 
	message As String,
	paramName As String
)
```

**C++**<br />
``` C++
public:
CodedArgumentException(
	String^ message, 
	String^ paramName
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The error message that explains the reason for the exception.</dd><dt>paramName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the parameter that caused the current exception.</dd></dl>

## Remarks

This constructor initializes the <a href="http://msdn2.microsoft.com/en-us/library/9btwf6wk" target="_blank">Message</a> property of the new instance using the value of the *message* parameter. The content of the message parameter is intended to be understood by humans. The caller of this constructor is required to ensure that this string has been localized for the current system culture.

This constructor initializes the <a href="http://msdn2.microsoft.com/en-us/library/69xy8t8x" target="_blank">ParamName</a> property of the new instance using *paramName*. The content of *paramName* is intended to be understood by humans.


## See Also


#### Reference
<a href="8312ff00-0c4d-6525-7112-9d96e7c471fd">CodedArgumentException Class</a><br /><a href="5a5c1774-7864-a2cf-bf38-2650a49dde1a">CodedArgumentException Overload</a><br /><a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions Namespace</a><br />