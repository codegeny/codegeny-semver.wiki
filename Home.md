The following table lists all checks that are performed, how the version is changed and where it is implemented.

Remark: patch changes are not implemented.

<table>
	<tr>
		<th colspan="3">API packages</th>
	</tr>
	<tr>
		<td>Add API package</td>
		<td>minor</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Delete API package</td>
		<td>major</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add API type to API package</td>
		<td>minor</td>
		<td><code>ClassCheckers.ADD_TYPE</code></td>
	</tr>
	<tr>
		<td>Delete API type from API package</td>
		<td>major</td>
		<td><code>ClassCheckers.DELETE_TYPE</code></td>
	</tr>
	<tr>
		<td>Add non-public (non-API) type to API package</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Delete non-public (non-API) type from API package</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change non-public (non-API) type in API package to make public (API)</td>
		<td>minor</td>
		<td><code>ClassCheckers.INCREASE_ACCESS</code></td>
	</tr>
	<tr>
		<td>Change public type in API package to make non-public</td>
		<td>major</td>
		<td><code>ClassCheckers.DECREASE_ACCESS</code></td>
	</tr>
	<tr>
		<td>Change kind of API type (class, interface, enum, or annotation type)</td>
		<td>major</td>
		<td><code>ClassCheckers.TYPE_CHANGE_KIND</code></td>
	</tr>
	<tr>
		<th colspan="3">API interfaces</th>
	</tr>
	<tr>
		<td>Add abstract method if method need not be implemented by Client</td>
		<td>minor</td>
		<td><code>MethodCheckers.ADD_NON_DEFAULT_METHOD_NOT_IMPLEMENTABLE_BY_CLIENT</code></td>
	</tr>
	<tr>
		<td>Add abstract method if method must be implemented by Client</td>
		<td>major</td>
		<td><code>MethodCheckers.ADD_NON_DEFAULT_METHOD_IMPLEMENTABLE_BY_CLIENT</code></td>
	</tr>
	<tr>
		<td>Add default method if interface not implementable by Client</td>
		<td>minor</td>
		<td><code>MethodCheckers.ADD_DEFAULT_METHOD_NOT_IMPLEMENTABLE_BY_CLIENT</code></td>
	</tr>
	<tr>
		<td>Add default method if interface implementable by Client</td>
		<td>major</td>
		<td><code>MethodCheckers.ADD_DEFAULT_METHOD_IMPLEMENTABLE_BY_CLIENT</code></td>
	</tr>
	<tr>
		<td>Add static method</td>
		<td>minor</td>
		<td><code>MethodCheckers.ADD_STATIC_METHOD</code></td>
	</tr>
	<tr>
		<td>Delete API method</td>
		<td>major</td>
		<td><code>MemberCheckers.DELETE_MEMBER</code></td>
	</tr>
	<tr>
		<td>Move API method up type hierarchy if method in supertype need not be implemented by Client</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Move API method up type hierarchy if method in supertype must be implemented by Client</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Move API method down type hierarchy</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Add API field if interface not implementable by Client</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Add API field if interface implementable by Clients</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete API field</td>
		<td>major</td>
		<td><code>MemberCheckers.DELETE_MEMBER</code></td>
	</tr>
	<tr>
		<td>Expand superinterface set (direct or inherited)</td>
		<td>minor</td>
		<td><code>ClassCheckers.EXPAND_SUPERTYPES_SET</code></td>
	</tr>
	<tr>
		<td>Contract superinterface set (direct or inherited)</td>
		<td>major</td>
		<td><code>ClassCheckers.CONTRACT_SUPERTYPES_SET</code></td>
	</tr>
	<tr>
		<td>Add, delete, or change static initializers</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add API type member if interface not implementable by Clients</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Add API type member if interface implementable by Clients</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete API type member</td>
		<td>major</td>
		<td><code>ClassCheckers.DELETE_TYPE</code></td>
	</tr>
	<tr>
		<td>Re-order field, method, and type member declarations</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add type parameter if interface has no type parameters</td>
		<td>minor</td>
		<td><code>GenericDeclarationCheckers.ADD_TYPE_PARAMETER_WHEN_NO_PARAMETERS_EXIST</code></td>
	</tr>
	<tr>
		<td>Add type parameter if interface has type parameters</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.ADD_TYPE_PARAMETER_WHEN_OTHER_PARAMETERS_EXIST</code></td>
	</tr>
	<tr>
		<td>Delete type parameter</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.DELETE_TYPE</code></td>
	</tr>
	<tr>
		<td>Re-order type parameters</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.CHANGE_TYPE_PARAMETERS_BOUNDS</code></td>
	</tr>
	<tr>
		<td>Rename type parameter</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add, delete, or change type bounds of type parameter</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.CHANGE_TYPE_PARAMETERS_BOUNDS</code></td>
	</tr>
	<tr>
		<td>Add element to annotation type if element has a default value</td>
		<td>minor</td>
		<td><code>MethodCheckers.ADD_ANNOTATION_ELEMENT_WITH_DEFAULT_VALUE</code></td>
	</tr>
	<tr>
		<td>Add element to annotation type if element has no default value</td>
		<td>major</td>
		<td><code>MethodCheckers.ADD_ANNOTATION_ELEMENT_WITHOUT_DEFAULT_VALUE</code></td>
	</tr>
	<tr>
		<td>Delete element from annotation type</td>
		<td>major</td>
		<td><code>MemberCheckers.DELETE_MEMBER</code></td>
	</tr>
	<tr>
		<th colspan="3">API interfaces - API methods</th>
	</tr>
	<tr>
		<td>Change formal parameter name</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change method name</td>
		<td>major</td>
		<td><em>considered as add+delete (methods are matched on [name, paramTypes])</em></td>
	</tr>
	<tr>
		<td>Add or delete formal parameter</td>
		<td>major</td>
		<td><em>considered as add+delete (methods are matched on [name, paramTypes])</em></td>
	</tr>
	<tr>
		<td>Change type of a formal parameter</td>
		<td>major</td>
		<td><code>MethodCheckers.CHANGE_GENERIC_PARAMETER_TYPE</code></td>
	</tr>
	<tr>
		<td>Change result type (including void)</td>
		<td>major</td>
		<td><code>MethodCheckers.CHANGE_RESULT_TYPE</code></td>
	</tr>
	<tr>
		<td>Add checked exceptions thrown</td>
		<td>major</td>
		<td><code>ExecutableCheckers.ADD_CHECKED_EXCEPTION</code></td>
	</tr>
	<tr>
		<td>Add unchecked exceptions thrown</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Delete checked exceptions thrown</td>
		<td>major</td>
		<td><code>ExecutableCheckers.REMOVE_CHECKED_EXCEPTION</code></td>
	</tr>
	<tr>
		<td>Delete unchecked exceptions thrown</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Re-order list of exceptions thrown</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change static to non-static</td>
		<td>major</td>
		<td><code>MemberCheckers.CHANGE_STATIC_TO_NON_STATIC</code></td>
	</tr>
	<tr>
		<td>Change non-static to static</td>
		<td>major</td>
		<td><code>MemberCheckers.CHANGE_NON_STATIC_TO_STATIC</code></td>
	</tr>
	<tr>
		<td>Change default to abstract</td>
		<td>major</td>
		<td><code>MemberCheckers.CHANGE_DEFAULT_TO_ABSTRACT</code></td>
	</tr>
	<tr>
		<td>Change abstract to default</td>
		<td>minor</td>
		<td><code>MemberCheckers.CHANGE_ABSTRACT_TO_DEFAULT</code></td>
	</tr>
	<tr>
		<td>Add type parameter if method has no type parameters</td>
		<td>minor</td>
		<td><code>GenericDeclarationCheckers.ADD_TYPE_PARAMETER_WHEN_NO_PARAMETERS_EXIST</code></td>
	</tr>
	<tr>
		<td>Add type parameter if method has type parameters</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.ADD_TYPE_PARAMETER_WHEN_OTHER_PARAMETERS_EXIST</code></td>
	</tr>
	<tr>
		<td>Delete type parameter</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.DELETE_TYPE_PARAMETER</code></td>
	</tr>
	<tr>
		<td>Re-order type parameters</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.CHANGE_TYPE_PARAMETERS_BOUNDS</code></td>
	</tr>
	<tr>
		<td>Rename type parameter</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add, delete, or change type bounds of type parameter</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.CHANGE_TYPE_PARAMETERS_BOUNDS</code></td>
	</tr>
	<tr>
		<td>Change last parameter from array type T[] to variable arity T...</td>
		<td>minor</td>
		<td><code>ExecutableCheckers.CHANGE_LAST_PARAMETER_FROM_ARRAY_TO_VARARGS</code></td>
	</tr>
	<tr>
		<td>Change last parameter from variable arity T... to array type T[]</td>
		<td>major</td>
		<td><code>ExecutableCheckers.CHANGE_LAST_PARAMETER_FROM_VARARGS_TO_ARRAY</code></td>
	</tr>
	<tr>
		<td>Add default clause to annotation type element</td>
		<td>minor</td>
		<td><code>MethodCheckers.ADD_DEFAULT_CLAUSE</code></td>
	</tr>
	<tr>
		<td>Change default clause on annotation type element</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Delete default clause from annotation type element</td>
		<td>major</td>
		<td><code>MethodCheckers.REMOVE_DEFAULT_CLAUSE</code></td>
	</tr>
	<tr>
		<th colspan="3">API interfaces - API fields</th>
	</tr>
	<tr>
		<td>Change type of API field</td>
		<td>major</td>
		<td><code>FieldCheckers.CHANGE_TYPE</code></td>
	</tr>
	<tr>
		<td>Change value of API field if field is compile-time constant value</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change value of API field if field is not compile-time constant value</td>
		<td>minor</td>
	</tr>
	<tr>
		<th colspan="3">API classes</th>
	</tr>
	<tr>
		<td>Add API method if method need not be reimplemented by Client</td>
		<td>minor</td>
		<td><code>MethodCheckers.ADD_NON_DEFAULT_METHOD_NOT_IMPLEMENTABLE_BY_CLIENT</code></td>
	</tr>
	<tr>
		<td>Add API method if method must be reimplemented by Client</td>
		<td>major</td>
		<td><code>MethodCheckers.ADD_NON_DEFAULT_METHOD_IMPLEMENTABLE_BY_CLIENT</code></td>
	</tr>
	<tr>
		<td>Delete API method</td>
		<td>major</td>
		<td><code>MemberCheckers.DELETE_MEMBER</code></td>
	</tr>
	<tr>
		<td>Move API method up type hierarchy if method in supertype need not be reimplemented by Client</td>
		<td>minor</td>
		<td><code>MethodCheckers.MOVE_UP_IN_HIERARCHY_IF_METHOD_NOT_IMPLEMENTABLE_BY_CLIENT</code></td>
	</tr>
	<tr>
		<td>Move API method up type hierarchy if method in supertype must be reimplemented by Client</td>
		<td>major</td>
		<td><code>MethodCheckers.MOVE_UP_IN_HIERARCHY_IF_METHOD_IMPLEMENTABLE_BY_CLIENT</code></td>
	</tr>
	<tr>
		<td>Move API method down type hierarchy</td>
		<td>major</td>
		<td><code>MethodCheckers.MOVE_DOWN_IN_HIERARCHY</code></td>
	</tr>
	<tr>
		<td>Add API constructor if there are other constructors</td>
		<td>minor</td>
		<td><code>ConstructorCheckers.ADD_CONSTRUCTOR_IF_OTHER_CONSTRUCTORS_EXISTS</code></td>
	</tr>
	<tr>
		<td>Add API constructor if this is only constructor</td>
		<td>major</td>
		<td><code>ConstructorCheckers.ADD_CONSTRUCTOR_IF_NO_CONSTRUCTORS_EXISTS</code></td>
	</tr>
	<tr>
		<td>Delete API constructor</td>
		<td>major</td>
		<td><code>MemberCheckers.DELETE_MEMBER</code></td>
	</tr>
	<tr>
		<td>Add API field if class is not subclassable by Client</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Add API field if class is subclassable by Client</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete API field</td>
		<td>major</td>
		<td><code>MemberCheckers.DELETE_MEMBER</code></td>
	</tr>
	<tr>
		<td>Expand superinterface set (direct or inherited)</td>
		<td>minor</td>
		<td><code>ClassCheckers.EXPAND_SUPERTYPES_SET</code></td>
	</tr>
	<tr>
		<td>Contract superinterface set (direct or inherited)</td>
		<td>major</td>
		<td><code>ClassCheckers.CONTRACT_SUPERTYPES_SET</code></td>
	</tr>
	<tr>
		<td>Expand superclass set (direct or inherited)</td>
		<td>minor</td>
		<td><code>ClassCheckers.EXPAND_SUPERTYPES_SET</code></td>
	</tr>
	<tr>
		<td>Contract superclass set (direct or inherited)</td>
		<td>major</td>
		<td><code>ClassCheckers.CONTRACT_SUPERTYPES_SET</code></td>
	</tr>
	<tr>
		<td>Add, delete, or change static or instance initializers</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add API type member if class is not subclassable by Client</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Add API type member if class is subclassable by Client</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Delete API type member</td>
		<td>major</td>
		<td><code>ClassCheckers.DELETE_TYPE</code></td>
	</tr>
	<tr>
		<td>Re-order field, method, constructor, and type member declarations</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add or delete non-API members; that is, private or default access fields, methods, constructors, and type members</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change abstract to non-abstract</td>
		<td>minor</td>
		<td><code>ClassCheckers.TYPE_CHANGE_ABSTRACT_TO_NON_ABSTRACT</code></td>
	</tr>
	<tr>
		<td>Change non-abstract to abstract</td>
		<td>major</td>
		<td><code>ClassCheckers.TYPE_CHANGE_NON_ABSTRACT_TO_ABSTRACT</code></td>
	</tr>
	<tr>
		<td>Change final to non-final</td>
		<td>minor</td>
		<td><code>ClassCheckers.TYPE_CHANGE_FINAL_TO_NON_FINAL</code></td>
	</tr>
	<tr>
		<td>Change non-final to final</td>
		<td>major</td>
		<td><code>ClassCheckers.TYPE_CHANGE_NON_FINAL_TO_FINAL</code></td>
	</tr>
	<tr>
		<td>Add type parameter if class has no type parameters</td>
		<td>minor</td>
		<td><code>GenericDeclarationCheckers.ADD_TYPE_PARAMETER_WHEN_NO_PARAMETERS_EXIST</code></td>
	</tr>
	<tr>
		<td>Add type parameter if class has type parameters</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.ADD_TYPE_PARAMETER_WHEN_OTHER_PARAMETERS_EXIST</code></td>
	</tr>
	<tr>
		<td>Delete type parameter</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.DELETE_TYPE_PARAMETER</code></td>
	</tr>
	<tr>
		<td>Re-order type parameters</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.CHANGE_TYPE_PARAMETERS_BOUNDS</code></td>
	</tr>
	<tr>
		<td>Rename type parameter</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add, delete, or change type bounds of type parameter</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.CHANGE_TYPE_PARAMETERS_BOUNDS</code></td>
	</tr>
	<tr>
		<td>Rename enum constant</td>
		<td>major</td>
		<td><em>considered as add+delete enum constant</em></td>
	</tr>
	<tr>
		<td>Add, change, or delete enum constant arguments</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add, change, or delete enum constant class body</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add enum constant</td>
		<td>minor</td>
		<td><code>ClassCheckers.ENUM_ADD_CONSTANT</code></td>
	</tr>
	<tr>
		<td>Delete enum constant</td>
		<td>major</td>
		<td><code>ClassCheckers.ENUM_DELETE_CONSTANT</code></td>
	</tr>
	<tr>
		<td>Re-order enum constants</td>
		<td>patch</td>
		<td><code>ClassCheckers.ENUM_REORDER_CONSTANT</code></td>
	</tr>
	<tr>
		<th colspan="3">API classes - API methods and constructors</th>
	</tr>
	<tr>
		<td>Change body of method or constructor</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change formal parameter name</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change method name</td>
		<td>major</td>
		<td><em>considered as add+delete (methods are matched on [name, paramTypes])</em></td>
	</tr>
	<tr>
		<td>Add or delete formal parameter</td>
		<td>major</td>
		<td><em>considered as add+delete (methods are matched on [name, paramTypes])</em></td>
	</tr>
	<tr>
		<td>Change type of a formal parameter</td>
		<td>major</td>
		<td><em>considered as add+delete (methods are matched on [name, paramTypes])</em></td>
	</tr>
	<tr>
		<td>Change result type (including void)</td>
		<td>major</td>
		<td><code>MethodCheckers.CHANGE_RESULT_TYPE</code></td>
	</tr>
	<tr>
		<td>Add checked exceptions thrown</td>
		<td>major</td>
		<td><code>ExecutableCheckers.ADD_CHECKED_EXCEPTION</code></td>
	</tr>
	<tr>
		<td>Add unchecked exceptions thrown</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Delete checked exceptions thrown</td>
		<td>major</td>
		<td><code>ExecutableCheckers.REMOVE_CHECKED_EXCEPTION</code></td>
	</tr>
	<tr>
		<td>Delete unchecked exceptions thrown</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Re-order list of exceptions thrown</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Decrease access; that is, from protected access to default or private access; or from public access to protected, default, or private access</td>
		<td>major</td>
		<td><code>MemberCheckers.DECREASE_ACCESS</code></td>
	</tr>
	<tr>
		<td>Increase access; that is, from protected access to public access</td>
		<td>minor</td>
		<td><code>MemberCheckers.INCREASE_ACCESS</code></td>
	</tr>
	<tr>
		<td>Change abstract to non-abstract</td>
		<td>minor</td>
		<td><code>MethodCheckers.CHANGE_ABSTRACT_TO_NON_ABSTRACT</code></td>
	</tr>
	<tr>
		<td>Change non-abstract to abstract</td>
		<td>major</td>
		<td><code>MethodCheckers.CHANGE_NON_ABSTRACT_TO_ABSTRACT</code></td>
	</tr>
	<tr>
		<td>Change final to non-final</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Change non-final to final if method not reimplementable by Clients</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Change non-final to final if method reimplementable by Clients</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change static to non-static</td>
		<td>major</td>
		<td><code>MemberCheckers.CHANGE_STATIC_TO_NON_STATIC</code></td>
	</tr>
	<tr>
		<td>Change non-static to static</td>
		<td>major</td>
		<td><code>MemberCheckers.CHANGE_NON_STATIC_TO_STATIC</code></td>
	</tr>
	<tr>
		<td>Change native to non-native</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change non-native to native</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change synchronized to non-synchronized</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change non-synchronized to synchronized</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add type parameter if method has no type parameters</td>
		<td>minor</td>
		<td><code>GenericDeclarationCheckers.ADD_TYPE_PARAMETER_WHEN_NO_PARAMETERS_EXIST</code></td>
	</tr>
	<tr>
		<td>Add type parameter if method has type parameters</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.ADD_TYPE_PARAMETER_WHEN_OTHER_PARAMETERS_EXIST</code></td>
	</tr>
	<tr>
		<td>Delete type parameter</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.DELETE_TYPE_PARAMETER</code></td>
	</tr>
	<tr>
		<td>Re-order type parameters</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.CHANGE_TYPE_PARAMETER_BOUNDS</code></td>
	</tr>
	<tr>
		<td>Rename type parameter</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add, delete, or change type bounds of type parameter</td>
		<td>major</td>
		<td><code>GenericDeclarationCheckers.CHANGE_TYPE_PARAMETER_BOUNDS</code></td>
	</tr>
	<tr>
		<td>Change last parameter from array type T[] to variable arity T...</td>
		<td>minor</td>
		<td><code>ExecutableCheckers.CHANGE_LAST_PARAMETER_FROM_ARRAY_TO_VARARGS</code></td>
	</tr>
	<tr>
		<td>Change last parameter from variable arity T... to array type T[]</td>
		<td>major</td>
		<td><code>ExecutableCheckers.CHANGE_LAST_PARAMETER_FROM_VARARGS_TO_ARRAY</code></td>
	</tr>
	<tr>
		<th colspan="3">API classes - API fields</th>
	</tr>
	<tr>
		<td>Change type of API field</td>
		<td>major</td>
		<td><code>FieldCheckers.CHANGE_TYPE</code></td>
	</tr>
	<tr>
		<td>Change value of API field if field is compile-time constant</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change value of API field if field is not compile-time constant</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Decrease access; that is, from protected access to default or private access; or from public access to protected, default, or private access</td>
		<td>major</td>
		<td><code>MemberCheckers.DECREASE_ACCESS</code></td>
	</tr>
	<tr>
		<td>Increase access; that is, from protected access to public access</td>
		<td>minor</td>
		<td><code>MemberCheckers.INCREASE_ACCESS</code></td>
	</tr>
	<tr>
		<td>Change final to non-final if field is non-static</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Change final to non-final if field is static with compile-time constant value</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change final to non-final if field is static with non-compile-time constant value</td>
		<td>minor</td>
	</tr>
	<tr>
		<td>Change non-final to final</td>
		<td>major</td>
	</tr>
	<tr>
		<td>Change static to non-static</td>
		<td>major</td>
		<td><code>MemberCheckers.CHANGE_STATIC_TO_NON_STATIC</code></td>
	</tr>
	<tr>
		<td>Change non-static to static</td>
		<td>major</td>
		<td><code>MemberCheckers.CHANGE_NON_STATIC_TO_STATIC</code></td>
	</tr>
	<tr>
		<td>Change transient to non-transient</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change non-transient to transient</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<th colspan="3">API classes - API type members</th>
	</tr>
	<tr>
		<td>Decrease access; that is, from protected access to default or private access; or from public access to protected, default, or private access</td>
		<td>major</td>
		<td><code>ClassCheckers.DECREASE_ACCESS</code></td>
	</tr>
	<tr>
		<td>Increase access; that is, from protected access to public access</td>
		<td>minor</td>
		<td><code>ClassCheckers.INCREASE_ACCESS</code></td>
	</tr>
	<tr>
		<th colspan="3">non-API packages</th>
	</tr>
	<tr>
		<td>Add non-API package</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Delete non-API package</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Add class or interface to non-API package</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Delete class or interface in a non-API package</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
	<tr>
		<td>Change existing class or interface in non-API package</td>
		<td>patch</td>
		<td><em>not implemented</em></td>
	</tr>
</table>