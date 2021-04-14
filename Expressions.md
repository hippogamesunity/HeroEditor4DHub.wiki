You'll find **Expressions** section of the `Character` script.
`Expressions` list is a list of all possible face expressions, each expression has `Name`, `Eyebrows`, `Eyes` and `Mouth` properties.
The following expressions are default and must be always present: **Default**, **Angry**, **Dead**, **Happy**.
You can add your custom expressions, just extend the list and assign all required sprites.

Use `Character.SetExpression` to switch expressions. You can also switch expressions directly from animation clips, just create a custom event and call `SetExpression`.