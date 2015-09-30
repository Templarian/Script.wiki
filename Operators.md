All the basic operators are listed below.

#### Arithmetic Operators

```text
+   Addition           30 = 20 + 10
-   Subtraction        10 = 20 - 10
*   Multiplication    200 = 20 * 10
/   Division            2 = 20 / 10
%   Modulus             0 = 20 % 10
++  Increment               i++
--  Decrement               i--
```

#### Comparison Operators

```text
==  Equal to             false = (20 == 10)
!=  Not equal to          true = (20 != 10)
>   Greater Than          true = (20 > 10)
<   Less Than            false = (20 < 10)
>=  Greater Than Equal    true = (20 >= 10)
<=  Less Than Equal      false = (20 <= 10)
!   Negate Boolean        true = !false
```

#### Assign Operators

```text
=   Set value
+=  Add to current value
-=  Subtract from current value
*=  Multiply by current value
/=  Divide by current value
```

#### Shorthand If Statement

```text
bool ? trueCondition : falseCondition
int foo = true ? 10 : 20
# foo = 10
```

### Data Types

Some operators only work with certain data types. Invalid use will cause an exception.

#### Integer

Supports all operators.

#### Double

Supports all operators

#### String

Supports the `+` operator.

#### Boolean

Only the negate `!` is allowed.

#### List

Lists do not support any operators.
