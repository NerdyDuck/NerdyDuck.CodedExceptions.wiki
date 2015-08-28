# CodedFileExistsException Constructor (String)
Add header content 

Initializes a new instance of the <a href="2f074e52-aa6f-4530-5e9e-5c6b218d04fe">CodedFileExistsException</a> class with with its message string set to *message*, its HRESULT set to COR_E_IO, and its inner exception set to a null reference (`Nothing` in Visual Basic).

**Namespace:**&nbsp;<a href="7910591a-b2c8-9485-3dd0-3317e36753fc">NerdyDuck.CodedExceptions.IO</a><br />**Assembly:**&nbsp;NerdyDuck.CodedExceptions (in NerdyDuck.CodedExceptions.dll) Version: 1.0.0+build.2

## Syntax

**C#**<br />
``` C#
public CodedFileExistsException(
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
CodedFileExistsException(
	String^ message
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A description of the error. The content of *message* is intended to be understood by humans. The caller of this constructor is required to ensure that this string has been localized for the current system culture.</dd></dl>

## Remarks
This constructor initializes the <a href="http://msdn2.microsoft.com/en-us/library/9btwf6wk" target="_blank">Message</a> property of the new instance using *message*.

## See Also


#### Reference
<a href="2f074e52-aa6f-4530-5e9e-5c6b218d04fe">CodedFileExistsException Class</a><br /><a href="df8680a5-54a2-4111-15a8-4bc5cd47b4c8">CodedFileExistsException Overload</a><br /><a href="7910591a-b2c8-9485-3dd0-3317e36753fc">NerdyDuck.CodedExceptions.IO Namespace</a><br />