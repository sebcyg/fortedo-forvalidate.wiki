## NotNull ##
Is valid if property is not null (Nothing in VB) e.i. object property must be set to any object instance and value nullable property (Int32?, Decimal?, etc.) must be set to valid not-null value. There is no point in using this condition with standard value property which can never be set to null.
Verbose syntax (object constructor)
```vb
Dim rule = New FvRule("ValidatedProperty")
Dim condition = New NotNullCondition()
rule.AddCondition(condition)
```
Fluent syntax (extension method)
```vb
AddRule("ValidatedProperty").NotNull()
```
Declarative syntax (property attribute - ''feature in progress'')
```vb
<NotNull()> _
Public Property ValidatedProperty() As String
```
## NotEmpty ##
Is valid if property is not set to its default value, e.i. object property must be set to any object instance (like in [NotNull](#NotNull) condition) and value property (Int32, Decimal, etc.) must be set to valid value other than the default one specific for property type (e.g. for number is 0, for string is zero-length text).
Verbose syntax (object constructor)
```vb
Dim rule = New FvRule("ValidatedProperty")
Dim condition = New NotEmptyCondition()
rule.AddCondition(condition)
```
Fluent syntax (extension method)
```vb
AddRule("ValidatedProperty").NotEmpty()
```
Declarative syntax (property attribute - ''feature in progress'')
```vb
<NotEmpty()> _
Public Property ValidatedProperty() As String
```

## Length (min, max) ##
Can be used only with string property and is valid if the length of this string is inclusive between '''min''' and '''max'' parameters.

Verbose syntax (object constructor)
```vb
Dim rule = New FvRule("ValidatedStringProperty")
Dim condition = New LengthCondition(10, 15)
rule.AddCondition(condition)
```

Fluent syntax (extension method)
```vb
AddRule("ValidatedStringProperty").Length(10, 15)
```

Declarative syntax (property attribute - ''feature in progress'')
```vba
<Length(10, 15)> _
Public Property ValidatedStringProperty() As String
```

## Matches (pattern) ## #Matches

Can be used only with string property and is valid if this string matches provided regular expression '''pattern'''. Property text is validated by the standard [http://msdn.microsoft.com/en-us/library/hs600312.aspx .NET Framework Regular Expressions library].

Verbose syntax (object constructor)
```vba

Dim rule = New FvRule("ValidatedStringProperty")
Dim condition = New MatchesCondition("^([0-9]{11}|)$")
rule.AddCondition(condition)
}}}

Fluent syntax (extension method)
```vba

AddRule("ValidatedStringProperty").Matches("^([0-9]{11}|)$")
}}}

Declarative syntax (property attribute - ''feature in progress'')
```vba

<Matches("^([0-9]{11}|)$")> _
Public Property ValidatedStringProperty() As String
}}}

## !NotEqual (value) ## #NotEqual

Is valid if validated property is not equal to provider '''value'''.

Verbose syntax (object constructor)
```vba

Dim rule = New FvRule("ValidatedProperty")
Dim condition = New NotEqualCondition(100)
rule.AddCondition(condition)
}}}

Fluent syntax (extension method)
```vba

AddRule("ValidatedProperty").NotEqual(100)
}}}

Declarative syntax (property attribute - ''feature in progress'')
```vba

<NotEqual(100)> _
Public Property ValidatedProperty() As Int32
}}}

## Test (function(object) : boolean) ## #Test

When system needs to validate the property with this condition it invokes provider '''function''' with its parameter set to entire validated object. If function returns true, condition is treated as valid, otherwise it is not valid and standard error message is added to validation result.

If you want to provide some custom message it is possible using [MsgOperator Msg] operator (as with any other condition). Although validating function gets entire validated object, it's a matter of developer's discipline to rather check only the property assigned to the current rule.

Provided function can be of any form supported by the used programming language (anonymous functions, delegates, lambdas in C# and delegates and lambdas in VB).

Verbose syntax (object constructor)
```vba

Dim rule = New ValidationRule("ValidatedProperty")
Dim condition = New TestCondition(Of BusinessObject)(Function(o) o.ValidatedProperty < 100)
rule.AddCondition(condition)
}}}

Fluent syntax (extension method)
```vba

AddRule("ValidatedProperty").Test(Of BusinessObject)(Function(o) o.ValidatedProperty < 100)
}}}

Declarative syntax (property attribute - __is not supported for this condition__)

## Ensure (function(property) : boolean) ## #TestProp

When system needs to validate the property with this condition in invokes the specified '''function''' with its parameter set to a value of validated property. If function returns true, condition is treated as valid, otherwise it is not and an error message is added to validation result.

If you want to provide some custom message it is possible using the [MsgOperator Msg] operator (as with any other condition). It is worth noting this condition is similar to the [#Test Test] condition but here only the property value is provided for function not the entire object.

Provided function can be of any form supported by the used programming language (anonymous functions, delegates, lambdas in C# and delegates and lambdas in VB).

Verbose syntax (object constructor)
```vba

Dim rule = New FvRule("ValidatedProperty")
Dim condition = New EnsureCondition(Function(p) p < 100)
rule.AddCondition(condition)
}}}

Fluent syntax (extension method)
```vba

AddRule("ValidatedProperty").Ensure(Function(p) p < 100)
}}}

Declarative syntax (property attribute - __is not supported for this condition__)