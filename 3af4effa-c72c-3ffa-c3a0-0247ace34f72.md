# CodedProtocolViolationException Constructor (String)
Add header content 

Initializes a new instance of the <a href="4af6c547-6a74-4b76-b4e3-be83fb38dc21">CodedProtocolViolationException</a> class with a specified error message.

**Namespace:**&nbsp;<a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions</a><br />**Assembly:**&nbsp;NerdyDuck.CodedExceptions (in NerdyDuck.CodedExceptions.dll) Version: 1.0.0+build.2

## Syntax

**C#**<br />
``` C#
public CodedProtocolViolationException(
	string message
)
```

**VB**<br />
``` VB
Public Sub New ( 
	message As String
)
```

**C++**<br />
``` C++
public:
CodedProtocolViolationException(
	String^ message
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message that describes the error.</dd></dl>

## Remarks
This constructor initializes the <a href="http://msdn2.microsoft.com/en-us/library/9btwf6wk" target="_blank">Message</a> property of the new instance using the value of the *message* parameter. The content of the message parameter is intended to be understood by humans. The caller of this constructor is required to ensure that this string has been localized for the current system culture.

## See Also


#### Reference
<a href="4af6c547-6a74-4b76-b4e3-be83fb38dc21">CodedProtocolViolationException Class</a><br /><a href="e5b7055b-f7d3-58da-967a-2361d17e1be6">CodedProtocolViolationException Overload</a><br /><a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions Namespace</a><br />