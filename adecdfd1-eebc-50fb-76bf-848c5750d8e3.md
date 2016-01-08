# CodedArgumentNullOrWhiteSpaceException Constructor (SerializationInfo, StreamingContext)
 

Initializes a new instance of the <a href="6327f32c-62fe-f45e-69a7-d1a166b8a0f7">CodedArgumentNullOrWhiteSpaceException</a> class with serialized data.

**Namespace:**&nbsp;<a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions</a><br />**Assembly:**&nbsp;NerdyDuck.CodedExceptions (in NerdyDuck.CodedExceptions.dll) Version: 1.1.2.0 (1.1.2.0)

## Syntax

**C#**<br />
``` C#
protected CodedArgumentNullOrWhiteSpaceException(
	SerializationInfo info,
	StreamingContext context
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	info As SerializationInfo,
	context As StreamingContext
)
```

**C++**<br />
``` C++
protected:
CodedArgumentNullOrWhiteSpaceException(
	SerializationInfo^ info, 
	StreamingContext context
)
```


#### Parameters
&nbsp;<dl><dt>info</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">System.Runtime.Serialization.SerializationInfo</a><br />The object that holds the serialized object data.</dd><dt>context</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">System.Runtime.Serialization.StreamingContext</a><br />The contextual information about the source or destination.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The *info* argument is a null reference (`Nothing` in Visual Basic).</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_blank">SerializationException</a></td><td>The exception could not be deserialized correctly.</td></tr></table>

## See Also


#### Reference
<a href="6327f32c-62fe-f45e-69a7-d1a166b8a0f7">CodedArgumentNullOrWhiteSpaceException Class</a><br /><a href="2b04b9e2-bb5d-565e-c853-1cbe234c2e35">CodedArgumentNullOrWhiteSpaceException Overload</a><br /><a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions Namespace</a><br />
