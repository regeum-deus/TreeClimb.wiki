# DOCUMENTATION

***
## branches and the root
`syntax: branch [name] [condition] [inheritant]`

Imagine your code is a tree and the interpreter just climbs up the tree eating fruits. The branch command is well, the branches of the tree

```
branch root root

end root
```

root is the branch that your code starts climbing from
without the branch command, the interpreter can't really
climb the tree.

so `branch` creates the branch then `root root` names
the branch root and makes it inherit from root (itself)

the `end` command basically ends the branch it is in
`end root` just ends the root branch

branches can also take conditions
```
branch root root

trunk birch type_out_please root

branch isout out root

trunk flush !input! isout

end isout

trunk oak !input! root

end root
```
dont worry about the `trunk` statements for now.
all you need to know is that 

`trunk birch type_out_please root` takes input
and 

`trunk flush !input! isout` clears the
output if you typed 'out' and

`trunk oak !input! root` just prints the
output.

the line `branch isout out root` creates
a branch named 'isout' and checks if
the output is equal to out and inherits
root

***
## inheritance

all commands in treeclimb inherit from a branch
typically this will be the ending statement

```
branch root root

trunk null l root
branch br l root

end root
```
the line `trunk null l root` sets the output
to 'l' and inherits from root

the line `branch br l root` creates a branch
that is named br, checks if the output is 'l'
and inherits from root

***
## trunks

a trunk in treeclimb is essentially a command
the syntax for a trunk is as follows:
```
trunk [trunk type] [input] [inheritant]
```

### trunk types
#### oak
```
trunk oak hello_world! inheritant

~prints 'hello world!'
```
underscores are used instead of spaces
oak basically just prints the input
oak does not push to output
#### birch
```
trunk birch name? inheritant

~takes some input and pushes it to output
```
birch prints the input and takes
console input and pushes it to
the output
#### spruce
```
trunk spruce _ inheritant

~just waits until the user presses enter
```
takes input but does not use it
good for a pause
#### null
```
trunk null hello_world inheritant

~pushes 'hello_world' directly to output
```
just spits whatever is in it directly to output
#### flush
```
trunk flush !input! inheritant

~clears output
```

note the argument for flush HAS TO BE !input!
I will get into why in the special arguments
section

clears output
can be replaced by `trunk spruce !input! [inheritant]`

#### acacia
```
trunk acacia 1000 inheritant

~waits for 1 second
```

waits for [input] milliseconds

#### jungle
```
trunk jungle 0_10 inheritant

~random between 0 and ten is added to output
```

this one just adds a random number to output
you write the range as `min_max` as the input
***
## the output
***
the output is basically where all the trunks
dump there output and what the branches read
from. Manipulating the output is pretty
important