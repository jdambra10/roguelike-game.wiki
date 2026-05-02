This page serves to describe the coding standards for work within this project.

**NOTE:** My coding background is mostly Ada, Java, Python, and Bash. This project will probably be a big mishmash of all of the standards of those languages that I've learned over the years + whatever I feel makes sense.

# Naming Conventions
## Assets
Since assets are already sorted into specific directories per asset type, asset names do not need to start with the common asset abbreviation.

Similar to Python classes, assets should be written in `CamelCase` with the common asset abbreviation appended to the end:
```js
// Objects
PlayerObj
WallObj

// Rooms
StartingAreaRm

// Scripts
GameDataScr
LevelCurveScr
MacrosScr

// Sprites
HUDSprite
PlayerSprite
SlimeSprite
```

## Enums
Enums should be stylized in all caps:
```js
enum ELEMENTAL_VALUE {
	LIGHTNING,
	POISON,
	FIRE,
	ICE,
	NONE
}
```

## Macros
Since these are constants, they should be stylized in all caps:
```js
#macro RIGHT 0
#macro UP 1
#macro LEFT 2
#macro DOWN 3
```
## Variables
Style-wise, variables names should be written in `lower_case_with_underscores`:
```js
var _counter = 1
attack_speed = 5
```

### Local Variables
All local variables should have a preceding underscore to help differentiate local variables from instance variables:
```js
var _hp = 10
```

# Code Layout
## Variables
- When referencing a local variable, since they should have a preceding underscore, it is not necessary to reference them with `self.`.
- While it is possible to reference a static variable before the line where it is instantiated, this is bad practice. Static variables should always be instantiated prior to any references to them.

# Programming Conventions
## Usage of Semicolons
While the usage of semicolons to end a line of code is not required, they should be always be added as this is good practice and the usage of semicolons is required by many other languages.

## General Code Comments
Prefer the usage of single line comments (`//`) over multi-line comments (`/* */`) since, unlike a language like Java, multi-line comments are not connected with additional asterisks (`*`) and a single misplaced `/*` can erroneously comment out all code that comes after it.

## Functions
When creating a function, a proper docstring should be added:
```js
/// @fuction                Give the player experience & level up.
/// @pram {real} experience How much experience was gained
function player_gain_exp(experience){
    //do something
}
```
**NOTE:** The formatting of a function docstring is subject to change.