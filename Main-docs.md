# DOCUMENTATION

***
## branches and the root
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

***