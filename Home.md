# Welcome to the Labnesia wiki!

<sub>
Jump to:

* [Overview](https://github.com/MistahFiggins/Labnesia/wiki#overview)

* [List of commands](https://github.com/MistahFiggins/Labnesia/wiki#list-of-commands)

  * [IP Manipulation](https://github.com/MistahFiggins/Labnesia/wiki#ip-manipulation)

  * [Mathematical Operators](https://github.com/MistahFiggins/Labnesia/wiki#mathematical-operators)

  * [Source Code Manipulation](https://github.com/MistahFiggins/Labnesia/wiki#source-code-manipulation)

  * [I/O](https://github.com/MistahFiggins/Labnesia/wiki#io)

  * [Others/Misc](https://github.com/MistahFiggins/Labnesia/wiki#othersmisc)

* [Examples](https://github.com/MistahFiggins/Labnesia/wiki#examples)

  * [Shifting](https://github.com/MistahFiggins/Labnesia/wiki#shifting)
</sub>

## Overview

Labnesia is a 2 dimensional esoteric language with a toroidal topology. When a Labnesia program is run, it first pads the code with null bytes (ASCII 0) to be the smallest bounding rectangle on all the characters, including whitespace. The Instructional Pointer (henceforth "IP") starts in the upper left and moves right along the top row, at least until it's direction is changed.

The most unique thing about Labnesia is that it has no memory model separate from the source code itself.

Labnesia has a variety of commands, each with up to 2 parameters, found on the space to the left and right of the IP. When taking parameters from the source code, the ASCII value of the adjacent spaces are read. By default, the first is taken from the left, and the second from the right. We'll call these `a` and `b` respectively. 

For example, when executing the `-` command going right (see below), it would evaluate to `40`, because `ASCII value of Y - ASCII value of 1 = 89 - 49 = 40`. It evaluates to `Y - 1` because `Y` is on the left of the IP executing the `-` command. If executing it from the other direction, it would instead evaluate to `-40`):

    Y
    -
    1

When doing any operation with a return value, the result is put on the grid, replacing the command that gave that value. For the example above, the grid after executing `-` going right would look like this (because `(` is the character with an ASCII value of 40):

    Y
    (
    1

This means that in order to do another `-` command, you would have to somehow put another `-` on the grid somewhere.

## List of commands

Any unrecognized ASCII value, including negative ones, will be ignored when trying to execute them.

***This is an incomplete list.***

### IP manipulation

Cmd | Effect
--- | ------
`>` | **Go right.** Sets the direction of the IP to right (East).
`<` | **Go left.** Sets the direction of the IP to left (West).
`v` | **Go down.** Sets the direction of the IP to down (South).
`^` | **Go up.** Sets the direction of the IP to up (North).
`$` | **Skip.** Does not execute the next command.
`!` | **Conditional skip.** Skips the next command if `a > b`. Otherwise, it does nothing.
`;` | **Skip Mode.** Skips commands until the next `;`
`/` | **NE-SW Mirror.** Changes the IP direction: `N <-> E and S <-> W`.
`\` | **NW-SE Mirror.** Changes the IP direction: `N <-> W and S <-> E`.
`&` | **Switch.** Switches the order that the parameters are taken in for the rest of the program, or until changed back.
`@` | **Quit.** Ends the program.

### Mathematical operators

Cmd | Effect
--- | ------
`+` | **Add.** Replaces itself with `a + b`.
`-` | **Subtract.** Replaces itself with `a - b`.
`*` | **Multiply.** Replaces itself with `a * b`.
`=` | **Divide.** Replaces itself with `a / b`.
`%` | **Modulo.** Replaces itself with `a % b`.
`(` | **Decrement.** Subtract 1 from the first parameter.
`)` | **Increment.** Add 1 to the first parameter.

### Source code manipulation

When shifting rows and columns, the character that gets pushed off of the grid wraps around to fill the hole left by the row in order to conserve the rectangle shape of the code. All shifts also carry the IP with it unless stated otherwise.

When using get or put, the upper left character from the beginning

Cmd | Effect
--- | ------
`R` | **Self Shift Right.** Shifts the row that the IP is on right one.
`U` | **Self Shift Up.** Shifts the column that the IP is on up one.
`L` | **Self Shift Left.** Shifts the row that the IP is on left one.
`D` | **Self Shift Down.** Shifts the column that the IP is on down one.
`r` | **Parameter/Next Shift Right.** If the IP is going horizontally, moves the row that the first parameter is on right one. If the IP is going vertically, it moves the row directly in front of the IP right one.
`u` | **Parameter/Next Shift Up.** If the IP is going vertically, moves the column that the first parameter is on up one. If the IP is going horizontally, it moves the column directly in front of the IP up one.
`l` | **Parameter/Next Shift Left.** If the IP is going horizontally, moves the row that the first parameter is on left one. If the IP is going vertically, it moves the row directly in front of the IP left one.
`d` | **Parameter/Next Shift Down.** If the IP is going vertically, moves the column that the first parameter is on down one. If the IP is going horizontally, it moves the column directly in front of the IP down one.
`g` | **Get.** Replaces itself with the character at `(a, b)`.
`p` | **Put.** Replaces the character at (a, b) with the next character that the IP would execute. Then, skip the next command. This has the option to expand the 
`:` | **Self-copy.** Replaces itself with the first parameter.
`.` | **Copy.** Replaces the second parameter with the first.
`,` | **Conditional Copy.** Replaces the second parameter with the first. If they are the same, skip the next instruction.

### I/O

Cmd | Effect
--- | ------
`?` | **Input.** Replaces itself with the next character from input.
`~` | **Integer output.** Instead of executing the next command, prints the ASCII value associated with it followed by a space.
`'` | **Character output.** Instead of executing the next command, prints the character associated with it.
<code>`</code> | **Backwards character output.** print the character associated with the character directly behind the IP. Useful after mathematical operations.
`"` | **Print mode.** Toggles print mode, which prints the character of every commend instead of executing it up until the next `"`

### Others/Misc

All ASCII values under and including 32 are designated no-ops. In other words, there will (very, very, likely) not be a future update to this language that adds functionality to these values.

Cmd | Effect
--- | ------
 `0-9` | **Sub-program.** Declares or executes a sub-program. See below for specifics. [**not implemented/described yet**]
`\|` | **Vertical connector.** Links with other vertical or all way connectors to bond rows. See the section of connectors for more info.
`_` | **Horizontal connector.** Links with other horizontal or all way connectors to bond columns. See the section of connectors for more info.
`#` | **All way connector.**  Links with other connectors to bond rows and/or columns. See the section of connectors for more info.
`j` | **Jump.** Do not execute the next a commands
`k` | **Repeat.** Execute the next command a times. If the command changes during repetition, the new command will be executed instead of the old. This applies to sub-programs too.

## Examples

### Shifting

In these examples, the `@` will be the IP, and arrows (`->`, `<-`, `v`, and `^`) will represent which rows/columns will be shifted and how. The `#` is the space the first parameter is in.

#### IP going right

        Uu
        ^^
    l<- #  ->r
    L<- @  ->R
        vv
        Dd

When going left, the `d` and `u` arrows would be on the left side of the IP. With the parameter side switched, the `l` and`r` arrows would be below the IP.

#### IP going up

        Uu
        ^^
    l<-    ->r
    L<- @# ->R
        vv
        Dd

When going down, the `d` and `u` arrows would be on the left side of the IP. With the parameter side switched, the `l` and`r` arrows would be below the IP.

A good way to thing about the parameter/next shifting commands is to imagine shifting the tile that is diagonally adjacent to the IP on the parameter and next command side. (if the IP is moving right with the parameter side above it, shift the tile to the upper-right of the IP)
