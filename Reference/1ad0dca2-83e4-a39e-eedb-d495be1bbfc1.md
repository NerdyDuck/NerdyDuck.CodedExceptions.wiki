# CodedSerializationException Methods
Add header content 

The <a href="0ef1db92-8404-1988-a9c4-d79b2d3c2857">CodedSerializationException</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/49kcee3b" target="_blank">GetBaseException</a></td><td>
When overridden in a derived class, returns the <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> that is the root cause of one or more subsequent exceptions.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fwb1489e" target="_blank">GetObjectData</a></td><td>
When overridden in a derived class, sets the <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with information about the exception.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/44zb316t" target="_blank">GetType</a></td><td>
Gets the runtime type of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="7c63e3de-b37b-82f3-3e91-fc55a78c8f38">ToString</a></td><td>
Returns the fully qualified name of this exception, the <a href="http://msdn2.microsoft.com/en-us/library/sh5cw61c" target="_blank">HResult</a> and possibly the error message, the name of the inner exception, and the stack trace.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/es4y6f7e" target="_blank">Exception.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#codedserializationexception-methods">Back to Top</a>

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
<a href="#codedserializationexception-methods">Back to Top</a>

## See Also


#### Reference
<a href="0ef1db92-8404-1988-a9c4-d79b2d3c2857">CodedSerializationException Class</a><br /><a href="c0566e7e-865b-dff1-dbdd-06484039cbf4">NerdyDuck.CodedExceptions Namespace</a><br />