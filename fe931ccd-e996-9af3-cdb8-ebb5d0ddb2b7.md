# CodedDataException Constructor (Int32)
Add header content 

Initializes a new instance of the <a href="b5c1902d-72a5-a374-8706-1e2fe5a992b3">CodedDataException</a> class with the specified HRESULT value.

**Namespace:**&nbsp;<a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions</a><br />**Assembly:**&nbsp;NerdyDuck.CodedExceptions (in NerdyDuck.CodedExceptions.dll) Version: 1.0.0+build.2

## Syntax

**C#**<br />
``` C#
public CodedDataException(
	int hresult
)
```

**VB**<br />
``` VB
Public Sub New ( 
	hresult As Integer
)
```

**C++**<br />
``` C++
public:
CodedDataException(
	int hresult
)
```


#### Parameters
&nbsp;<dl><dt>hresult</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The HRESULT that describes the error.</dd></dl>

## Remarks

The constructor initializes the <a href="http://msdn2.microsoft.com/en-us/library/9btwf6wk" target="_blank">Message</a> property of the new instance to a system-supplied message that describes the error, such as "Could not find the specified directory." This message takes into account the current system culture.

See the <a href="http://msdn.microsoft.com/en-us/library/cc231198.aspx">HRESULT definition at MSDN</a> for more information about the definition of HRESULT values.


## See Also


#### Reference
<a href="b5c1902d-72a5-a374-8706-1e2fe5a992b3">CodedDataException Class</a><br /><a href="3033069e-866f-24bb-7ad1-477fb2c34bc3">CodedDataException Overload</a><br /><a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions Namespace</a><br />