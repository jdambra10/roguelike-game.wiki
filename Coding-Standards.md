This page serves to describe the coding standards for work within this project.

**NOTE:** My coding background is mostly Ada, Java, Python, and Bash. This project will probably be a big mishmash of all of the standards of those languages that I've learned over the years + whatever I feel makes sense.

# Naming Conventions
## Macros
Since these are constants, they should be stylized in all caps.
```js
#macro RIGHT 0
#macro UP 1
#macro LEFT 2
#macro DOWN 3
```
## Variables
Style-wise, variables names should be written in `lower_case_with_underscores`. Ex:
```js
var _counter = 1
attack_speed = 5
```

### Local Variables
All local variables should have a preceding underscore to help differentiate local variables from instance variables.
```js
var _hp = 10
```

# Code Layout
## Variables
- When referencing a local variable, since they should have a preceding underscore, it is not necessary to reference them with `self.`.
- While it is possible to reference a static variable before the line where it is instantiated, this is bad practice. Static variables should always be instantiated prior to any references to them.