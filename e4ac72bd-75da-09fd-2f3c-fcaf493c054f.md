# CodedAggregateException Constructor (Int32, String, Exception[])
Add header content 

Initializes a new instance of the <a href="5c4eb200-4569-8f4c-f81d-de5ee89dba87">CodedAggregateException</a> class with a specified HRESULT value, an error message and references to the inner exceptions that are the cause of this exception.

**Namespace:**&nbsp;<a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions</a><br />**Assembly:**&nbsp;NerdyDuck.CodedExceptions (in NerdyDuck.CodedExceptions.dll) Version: 1.0.0+build.2

## Syntax

**C#**<br />
``` C#
public CodedAggregateException(
	int hresult,
	string message,
	params Exception[] innerExceptions
)
```

**VB**<br />
``` VB
Public Sub New ( 
	hresult As Integer,
	message As String,
	ParamArray innerExceptions As Exception()
)
```

**C++**<br />
``` C++
public:
CodedAggregateException(
	int hresult, 
	String^ message, 
	... array<Exception^>^ innerExceptions
)
```


#### Parameters
&nbsp;<dl><dt>hresult</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The HRESULT that describes the error.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message that describes the exception. The caller of this constructor is required to ensure that this string has been localized for the current system culture.</dd><dt>innerExceptions</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a>[]<br />The exceptions that are the cause of the current exception.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The *innerExceptions* argument is a null reference (`Nothing` in Visual Basic).</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>An element of *innerExceptions* is a null reference (`Nothing` in Visual Basic).</td></tr></table>

## Remarks
See the <a href="http://msdn.microsoft.com/en-us/library/cc231198.aspx">HRESULT definition at MSDN</a> for more information about the definition of HRESULT values.

## See Also


#### Reference
<a href="5c4eb200-4569-8f4c-f81d-de5ee89dba87">CodedAggregateException Class</a><br /><a href="207df54e-ce50-7526-266f-a4d8eea0fc8c">CodedAggregateException Overload</a><br /><a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions Namespace</a><br />