# CodedInvalidCastException Constructor (Int32, String)
 

Initializes a new instance of the <a href="f3c49857-ab9a-5353-c227-ad94257456da">CodedInvalidCastException</a> class with a specified HRESULT value and error message.

**Namespace:**&nbsp;<a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions</a><br />**Assembly:**&nbsp;NerdyDuck.CodedExceptions (in NerdyDuck.CodedExceptions.dll) Version: 1.3.1

## Syntax

**C#**<br />
``` C#
public CodedInvalidCastException(
	int hresult,
	string message
)
```

**VB**<br />
``` VB
Public Sub New ( 
	hresult As Integer,
	message As String
)
```

**C++**<br />
``` C++
public:
CodedInvalidCastException(
	int hresult, 
	String^ message
)
```


#### Parameters
&nbsp;<dl><dt>hresult</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The HRESULT that describes the error.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message that describes the error.</dd></dl>

## Remarks

This constructor initializes the <a href="http://msdn2.microsoft.com/en-us/library/9btwf6wk" target="_blank">Message</a> property of the new instance using the value of the *message* parameter. The content of the message parameter is intended to be understood by humans. The caller of this constructor is required to ensure that this string has been localized for the current system culture.

See the <a href="http://msdn.microsoft.com/en-us/library/cc231198.aspx">HRESULT definition at MSDN</a> for more information about the definition of HRESULT values.


## See Also


#### Reference
<a href="f3c49857-ab9a-5353-c227-ad94257456da">CodedInvalidCastException Class</a><br /><a href="f1ea6d60-66f1-42d4-ebd4-b89caa15c40f">CodedInvalidCastException Overload</a><br /><a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions Namespace</a><br />