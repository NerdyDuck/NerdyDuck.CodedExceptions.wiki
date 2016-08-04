# CodedTypeLoadException Class
 

The exception that is thrown when type-loading failures occur. This exception provides constructors to set custom <a href="http://msdn2.microsoft.com/en-us/library/sh5cw61c" target="_blank">HResult</a> values.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/z3h75xk6" target="_blank">System.SystemException</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/36t0y8dh" target="_blank">System.TypeLoadException</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NerdyDuck.CodedExceptions.CodedTypeLoadException<br />
**Namespace:**&nbsp;<a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions</a><br />**Assembly:**&nbsp;NerdyDuck.CodedExceptions (in NerdyDuck.CodedExceptions.dll) Version: 1.3.1

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
[CodedExceptionAttribute]
[ComVisibleAttribute(true)]
public class CodedTypeLoadException : TypeLoadException
```

**VB**<br />
``` VB
<SerializableAttribute>
<CodedExceptionAttribute>
<ComVisibleAttribute(true)>
Public Class CodedTypeLoadException
	Inherits TypeLoadException
```

**C++**<br />
``` C++
[SerializableAttribute]
[CodedExceptionAttribute]
[ComVisibleAttribute(true)]
public ref class CodedTypeLoadException : public TypeLoadException
```

The CodedTypeLoadException type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="2fc227dc-76b0-750c-13e1-f8e8856db4b7">CodedTypeLoadException()</a></td><td>
Initializes a new instance of the CodedTypeLoadException class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="7b452d8a-fb6b-1b31-4e3a-8f0f8d172d45">CodedTypeLoadException(Int32)</a></td><td>
Initializes a new instance of the CodedTypeLoadException class with a specified HRESULT value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="c6a80aaa-781b-a80b-5acf-ace20340a4d8">CodedTypeLoadException(String)</a></td><td>
Initializes a new instance of the CodedTypeLoadException class with a specified error message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="3e2e40ff-6b7a-8a3c-d4c0-26ff1cfbd300">CodedTypeLoadException(Int32, String)</a></td><td>
Initializes a new instance of the CodedTypeLoadException class with a specified HRESULT value and error message.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="27486f0a-a1ab-2dd5-4c74-95d7d757e38f">CodedTypeLoadException(SerializationInfo, StreamingContext)</a></td><td>
Initializes a new instance of the CodedTypeLoadException class with serialized data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="11903d85-57ee-1218-575b-652643bfe3fb">CodedTypeLoadException(String, Exception)</a></td><td>
Initializes a new instance of the CodedTypeLoadException class with a specified error message and a reference to the inner exception that is the cause of this exception.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="a1884b54-62ce-c11d-86b6-281739b8dfd2">CodedTypeLoadException(Int32, String, Exception)</a></td><td>
Initializes a new instance of the CodedTypeLoadException class with a specified HRESULT value, error message and a reference to the inner exception that is the cause of this exception.</td></tr></table>&nbsp;
<a href="#codedtypeloadexception-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2wyfbc48" target="_blank">Data</a></td><td>
Gets a collection of key/value pairs that provide additional user-defined information about the exception.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/71tawy4s" target="_blank">HelpLink</a></td><td>
Gets or sets a link to the help file associated with this exception.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sh5cw61c" target="_blank">HResult</a></td><td>
Gets or sets HRESULT, a coded numerical value that is assigned to a specific exception.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/902sca80" target="_blank">InnerException</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> instance that caused the current exception.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/55y27f3a" target="_blank">Message</a></td><td>
Gets the error message for this exception.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/36t0y8dh" target="_blank">TypeLoadException</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/85weac5w" target="_blank">Source</a></td><td>
Gets or sets the name of the application or the object that causes the error.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dxzhy005" target="_blank">StackTrace</a></td><td>
Gets a string representation of the immediate frames on the call stack.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2wchw354" target="_blank">TargetSite</a></td><td>
Gets the method that throws the current exception.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2wh8d4kc" target="_blank">TypeName</a></td><td>
Gets the fully qualified name of the type that causes the exception.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/36t0y8dh" target="_blank">TypeLoadException</a>.)</td></tr></table>&nbsp;
<a href="#codedtypeloadexception-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/49kcee3b" target="_blank">GetBaseException</a></td><td>
When overridden in a derived class, returns the <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> that is the root cause of one or more subsequent exceptions.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6w3xh2cx" target="_blank">GetObjectData</a></td><td>
Sets the <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> object with the class name, method name, resource ID, and additional exception information.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/36t0y8dh" target="_blank">TypeLoadException</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/44zb316t" target="_blank">GetType</a></td><td>
Gets the runtime type of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="da127e8e-f6b4-409d-7a27-c67f747fcca6">ToString</a></td><td>
Returns the fully qualified name of this exception, the <a href="http://msdn2.microsoft.com/en-us/library/sh5cw61c" target="_blank">HResult</a> and possibly the error message, the name of the inner exception, and the stack trace.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/es4y6f7e" target="_blank">Exception.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#codedtypeloadexception-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected event](media/protevent.gif "Protected event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ee332915" target="_blank">SerializeObjectState</a></td><td>
Occurs when an exception is serialized to create an exception state object that contains serialized data about the exception.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.)</td></tr></table>&nbsp;
<a href="#codedtypeloadexception-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="91888513-d0f4-4a13-925f-7b0bcb74311f">GetErrorId</a></td><td>
Gets the error identifier part of a <a href="http://msdn2.microsoft.com/en-us/library/sh5cw61c" target="_blank">HResult</a>.
 (Defined by <a href="fffff212-d45c-97c7-db11-1c101f2ce554">ExceptionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="e3c8fcca-8a8f-6a97-2d3a-be082342446d">GetFacilityId</a></td><td>
Gets the facility (= the assembly) identifier part of an <a href="http://msdn2.microsoft.com/en-us/library/sh5cw61c" target="_blank">HResult</a>.
 (Defined by <a href="fffff212-d45c-97c7-db11-1c101f2ce554">ExceptionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="38cb9de4-d5a0-2109-acd8-13ef26fd524c">IsCodedException</a></td><td>
Checks if the type of the specified instance of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> or a derived class has a <a href="9680deb6-645f-3766-02be-b317c9bccd31">CodedExceptionAttribute</a>.
 (Defined by <a href="fffff212-d45c-97c7-db11-1c101f2ce554">ExceptionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="e0f7fcd2-0d83-360d-7961-5a4dda2af550">IsCustomHResult</a></td><td>
Checks if the <a href="http://msdn2.microsoft.com/en-us/library/sh5cw61c" target="_blank">HResult</a> of the exception is a custom error value.
 (Defined by <a href="fffff212-d45c-97c7-db11-1c101f2ce554">ExceptionExtensions</a>.)</td></tr></table>&nbsp;
<a href="#codedtypeloadexception-class">Back to Top</a>

## See Also


#### Reference
<a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions Namespace</a><br />