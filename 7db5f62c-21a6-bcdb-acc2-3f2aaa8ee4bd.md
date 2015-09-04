# CodedArgumentOutOfRangeException Constructor (Int32)
Add header content 

Initializes a new instance of the <a href="c733ac80-e7ec-5f25-a0e8-1c4ba2817780">CodedArgumentOutOfRangeException</a> class with a specified HRESULT value and a system-supplied message that describes the error.

**Namespace:**&nbsp;<a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions</a><br />**Assembly:**&nbsp;NerdyDuck.CodedExceptions (in NerdyDuck.CodedExceptions.dll) Version: 1.0.0+build.2

## Syntax

**C#**<br />
``` C#
public CodedArgumentOutOfRangeException(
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
CodedArgumentOutOfRangeException(
	int hresult
)
```


#### Parameters
&nbsp;<dl><dt>hresult</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The HRESULT that describes the error.</dd></dl>

## Remarks

This constructor initializes the <a href="http://msdn2.microsoft.com/en-us/library/9btwf6wk" target="_blank">Message</a> property of the new instance to a system-supplied message that describes the error, such as "Nonnegative number required." This message takes into account the current system culture.

See the <a href="http://msdn.microsoft.com/en-us/library/cc231198.aspx">HRESULT definition at MSDN</a> for more information about the definition of HRESULT values.


## See Also


#### Reference
<a href="c733ac80-e7ec-5f25-a0e8-1c4ba2817780">CodedArgumentOutOfRangeException Class</a><br /><a href="45a08a27-2b5d-9dac-d705-565121e66091">CodedArgumentOutOfRangeException Overload</a><br /><a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions Namespace</a><br />