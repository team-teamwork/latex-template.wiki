# Derivation tree/parse tree

This specific code has been used to create a [derivation tree](https://en.wikipedia.org/wiki/Parse_tree) but could be modified to many types of trees

## Code

```latex
\Tree
    [.S % Root node (order 0)
      \textit{(} % Left-most child (order 1)
      [.S % Next child (Order 1) is a root node...
        [.A 
          [.B
            \textit{(} % Left-most child (Order 4)
                   [.A [.A [.B a ] ] +  [.A [.B b ] ] ]
            \textit{)}
          ] ] % Please note: scope must be closed with " ]" (with space)
        $\cdot$
        [.S \textit{(}
          [.S \textit{(} [.A [.A [.B a ] ] +  [.A [.B b ] ] ]  \textit{)} $^{*}$ ]
            \textit{)} 
        ]
      ]
      \textit{)}
    ]
```

## Result
A derivation tree.
![](https://raw.githubusercontent.com/team-teamwork/latex-template/master/wiki/images/parse-tree.png)

# How to use \Tree

* Nodes are defined within brackets separated by space, ex. `[nodeOne nodeTwo nodeThree ]`
* **End bracket (`]`) _must_ be prepended by a space character**
* If the first node within brackets is prepended by a period(`.`), this node will be parent for the other nodes defined , ex. `[.parentNode childOne childTwo ]`

# More

* [Qtree documentation](http://www.ling.upenn.edu/advice/latex/qtree/qtreenotes.pdf)