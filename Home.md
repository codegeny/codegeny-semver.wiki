The following table lists all checks that are performed, how the version is changed and where it is implemented.

Remark: patch changes are not implemented.

<table>
	<tr>
		<th colspan="4">API packages</th>
	</tr>
	<tr>
		<td>Add API package</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Delete API package</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Add API type to API package</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Delete API type from API package</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Add non-public (non-API) type to API package</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Delete non-public (non-API) type from API package</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change non-public (non-API) type in API package to make public (API)</td>
		<td>&mdash;</td>
		<td>minor</td>
		<td><code>ClassCheckers.TYPE_CHANGE_NON_PUBLIC_TO_PUBLIC</code></td>
	</tr>
	<tr>
		<td>Change public type in API package to make non-public</td>
		<td>&mdash;</td>
		<td>major</td>
		<td><code>ClassCheckers.TYPE_CHANGE_UBLIC_TO_NON_PUBLIC</code></td>
	</tr>
	<tr>
		<td>Change kind of API type (class, interface, enum, or annotation type)</td>
		<td>&mdash;</td>
		<td>major</td>
		<td><code>ClassCheckers.TYPE_CHANGE_KIND</code></td>
	</tr>
	<tr>
		<th colspan="4">API interfaces</th>
	</tr>
	<tr>
		<td rowspan="2">Add abstract method</td>
		<td>If method need not be implemented by Client</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If method must be implemented by Client</td>
		<td>major</td>
	</tr>
	<tr>
		<td rowspan="2">Add default method</td>
		<td>If interface not implementable by Clients</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If interface implementable by Clients</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Add static method</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Delete API method</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td rowspan="2">Move API method up type hierarchy</td>
		<td>If method in supertype need not be implemented by Client</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If method in supertype must be implemented by Client</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Move API method down type hierarchy</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td rowspan="2">Add API field</td>
		<td>If interface not implementable by Clients</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If interface implementable by Clients</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete API field</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Expand superinterface set (direct or inherited)</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Contract superinterface set (direct or inherited)</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Add, delete, or change static initializers</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td rowspan="2">Add API type member</td>
		<td>If interface not implementable by Clients</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If interface implementable by Clients</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete API type member</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Re-order field, method, and type member declarations</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td rowspan="2">Add type parameter</td>
		<td>If interface has no type parameters</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If interface has type parameters</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete type parameter</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Re-order type parameters</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Rename type parameter</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add, delete, or change type bounds of type parameter</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td rowspan="2">Add element to annotation type</td>
		<td>If element has a default value</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If element has no default value</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete element from annotation type</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<th colspan="4">API interfaces - API methods</th>
	</tr>
	<tr>
		<td>Change formal parameter name</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change method name</td>
		<td>&mdash;</td>
		<td>major</td>
		<td><em>considered as add+delete method</em></td>
	</tr>
	<tr>
		<td>Add or delete formal parameter</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change type of a formal parameter</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change result type (including void)</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Add checked exceptions thrown</td>
		<td>&mdash;</td>
		<td>major</td>
		<td><code>ExecutableCheckers.ADD_CHECKED_EXCEPTION</code></td>
	</tr>
	<tr>
		<td>Add unchecked exceptions thrown</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Delete checked exceptions thrown</td>
		<td>&mdash;</td>
		<td>major</td>
		<td><code>ExecutableCheckers.REMOVE_CHECKED_EXCEPTION</code></td>
	</tr>
	<tr>
		<td>Delete unchecked exceptions thrown</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Re-order list of exceptions thrown</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change static to non-static</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change non-static to static</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change default to abstract</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change abstract to default</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<td rowspan="2">Add type parameter</td>
		<td>If method has no type parameters</td>
		<td>minor</td>
		<td><code>GenericDeclarationCheckers.ADD_TYPE_PARAMETER</code></td>
	</tr>
	<tr>
		<td>If method has type parameters</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.ADD_TYPE_PARAMETER</code></td>
	</tr>
	<tr>
		<td>Delete type parameter</td>
		<td>&mdash;</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.DELETE_TYPE_PARAMETER</code></td>
	</tr>
	<tr>
		<td>Re-order type parameters</td>
		<td>&mdash;</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.RENAME_TYPE_PARAMETER</code> (!)</td>
	</tr>
	<tr>
		<td>Rename type parameter</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add, delete, or change type bounds of type parameter</td>
		<td>&mdash;</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.RENAME_TYPE_PARAMETER</code> (!)</td>
	</tr>
	<tr>
		<td>Change last parameter from array type T[] to variable arity T...</td>
		<td>&mdash;</td>
		<td>minor</td>
		<td><code>ExecutableCheckers.CHANGE_LAST_PARAMETER_FROM_ARRAY_TO_VARARGS</code></td>
	</tr>
	<tr>
		<td>Change last parameter from variable arity T... to array type T[]</td>
		<td>&mdash;</td>
		<td>major</td>
		<td><code>ExecutableCheckers.CHANGE_LAST_PARAMETER_FROM_VARARGS_TO_ARRAY</code></td>
	</tr>
	<tr>
		<td>Add default clause to annotation type element</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Change default clause on annotation type element</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Delete default clause from annotation type element</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<th colspan="4">API interfaces - API fields</th>
	</tr>
	<tr>
		<td>Change type of API field</td>
		<td>&mdash;</td>
		<td>major</td>
		<td><code>FieldCheckers.CHANGE_TYPE</code></td>
	</tr>
	<tr>
		<td rowspan="2">Change value of API field</td>
		<td>If field is compile-time constant value</td>
		<td>major</td>
	</tr>
	<tr>
		<td>If field is not compile-time constant value</td>
		<td>minor</td>
	</tr>
	<tr>
		<th colspan="4">API classes</th>
	</tr>
	<tr>
		<td rowspan="2">Add API method</td>
		<td>If method need not be reimplemented by Client</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If method must be reimplemented by Client</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete API method</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td rowspan="2">Move API method up type hierarchy</td>
		<td>If method in supertype need not be reimplemented by Client</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If method in supertype must be reimplemented by Client</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Move API method down type hierarchy</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td rowspan="2">Add API constructor</td>
		<td>If there are other constructors</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If this is only constructor</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete API constructor</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td rowspan="2">Add API field</td>
		<td>If class is not subclassable by Client</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If class is subclassable by Client</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete API field</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Expand superinterface set (direct or inherited)</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Contract superinterface set (direct or inherited)</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Expand superclass set (direct or inherited)</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Contract superclass set (direct or inherited)</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Add, delete, or change static or instance initializers</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td rowspan="2">Add API type member</td>
		<td>If class is not subclassable by Client</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If class is subclassable by Client</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete API type member</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Re-order field, method, constructor, and type member declarations</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add or delete non-API members; that is, private or default access fields, methods, constructors, and type members</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change abstract to non-abstract</td>
		<td>&mdash;</td>
		<td>minor</td>
		<td><code>ClassCheckers.TYPE_CHANGE_ABSTRACT_TO_NON_ABSTRACT</code></td>
	</tr>
	<tr>
		<td>Change non-abstract to abstract</td>
		<td>&mdash;</td>
		<td>major</td>
		<td><code>ClassCheckers.TYPE_CHANGE_NON_ABSTRACT_TO_ABSTRACT</code></td>
	</tr>
	<tr>
		<td>Change final to non-final</td>
		<td>&mdash;</td>
		<td>minor</td>
		<td><code>ClassCheckers.TYPE_CHANGE_FINAL_TO_NON_FINAL</code></td>
	</tr>
	<tr>
		<td>Change non-final to final</td>
		<td>&mdash;</td>
		<td>major</td>
		<td><code>ClassCheckers.TYPE_CHANGE_NON_FINAL_TO_FINAL</code></td>
	</tr>
	<tr>
		<td rowspan="2">Add type parameter</td>
		<td>If class has no type parameters</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If class has type parameters</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete type parameter</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Re-order type parameters</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Rename type parameter</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add, delete, or change type bounds of type parameter</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Rename enum constant</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Add, change, or delete enum constant arguments</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add, change, or delete enum constant class body</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add enum constant</td>
		<td>&mdash;</td>
		<td>minor</td>
		<td><code>ClassCheckers.ENUM_ADD_CONSTANT</code></td>
	</tr>
	<tr>
		<td>Delete enum constant</td>
		<td>&mdash;</td>
		<td>major</td>
		<td><code>ClassCheckers.ENUM_DELETE_CONSTANT</code></td>
	</tr>
	<tr>
		<td>Re-order enum constants</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><code>ClassCheckers.ENUM_REORDER_CONSTANT</code></td>
	</tr>
	<tr>
		<th colspan="4">API classes - API methods and constructors</th>
	</tr>
	<tr>
		<td>Change body of method or constructor</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change formal parameter name</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change method name</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Add or delete formal parameter</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change type of a formal parameter</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change result type (including void)</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Add checked exceptions thrown</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Add unchecked exceptions thrown</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Delete checked exceptions thrown</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete unchecked exceptions thrown</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Re-order list of exceptions thrown</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Decrease access; that is, from protected access to default or private access; or from public access to protected, default, or private access</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Increase access; that is, from protected access to public access</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Change abstract to non-abstract</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Change non-abstract to abstract</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change final to non-final</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<td rowspan="2">Change non-final to final</td>
		<td>If method not reimplementable by Clients</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If method reimplementable by Clients</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change static to non-static</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change non-static to static</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change native to non-native</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change non-native to native</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change synchronized to non-synchronized</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change non-synchronized to synchronized</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td rowspan="2">Add type parameter</td>
		<td>If method has no type parameters</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If method has type parameters</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete type parameter</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Re-order type parameters</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Rename type parameter</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add, delete, or change type bounds of type parameter</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change last parameter from array type T[] to variable arity T...</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Change last parameter from variable arity T... to array type T[]</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<th colspan="4">API classes - API fields</th>
	</tr>
	<tr>
		<td>Change type of API field</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td rowspan="2">Change value of API field</td>
		<td>If field is compile-time constant</td>
		<td>major</td>
	</tr>
	<tr>
		<td>If field is not compile-time constant</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Decrease access; that is, from protected access to default or private access; or from public access to protected, default, or private access</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Increase access; that is, from protected access to public access</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<td rowspan="3">Change final to non-final</td>
		<td>If field is non-static</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>If field is static with compile-time constant value</td>
		<td>major</td>
	</tr>
	<tr>
		<td>If field is static with non-compile-time constant value</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Change non-final to final</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change static to non-static</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change non-static to static</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change transient to non-transient</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change non-transient to transient</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<th colspan="4">API classes - API type members</th>
	</tr>
	<tr>
		<td>Decrease access; that is, from protected access to default or private access; or from public access to protected, default, or private access</td>
		<td>&mdash;</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Increase access; that is, from protected access to public access</td>
		<td>&mdash;</td>
		<td>minor</td>
	</tr>
	<tr>
		<th colspan="4">non-API packages</th>
	</tr>
	<tr>
		<td>Add non-API package</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Delete non-API package</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add class or interface to non-API package</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Delete class or interface in a non-API package</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change existing class or interface in non-API package</td>
		<td>&mdash;</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
</table>