---
presentationID: 13m4Tvkj1YGFm-iw7wFrGXVwMdNIZp57Ht00MXiC0lf0
breaks: true
title: Go Static Analysis with the Single Static Assignment
---

# Go Static Analysis with <br> the Single Static Assignment
## GopherCon 2025<br>Takuya Ueda / @tenntenn<br>Newmo, Inc.<br>Slides: [tenn.in/gophercon25](https://tenn.in/gophercon25) 

<!--
Hello, Gophers.
I'm Takuya Ueda.
I work for Newmo in Tokyo, Japan.
I'm also a Google Developers Expert in the Go category.

My talk title is "Go Static Analysis with the Single Static Assignment".
-->

---

<!-- {"layout": "title-body"} -->

# Development Tools for Go

* Easy to develop tools for Go 
  * `go/ast`, `go/types`, `golang.org/x/tools/go` package
* Calling own tools via go vet command
  * ecosystem with `golang.org/x/go/analysis` package
  * `go vet -vettool $(which mytool) ./...`

```go
var Analyzer = &analysis.Analyzer{
	Name: "simple",
	Doc:  "simple is simple Analyzer",
	Run:  run,
}

func run(pass *analysis.Pass) (any, error) { /* ... */ }
```

<!--
Thanks to the go and x/tools/go packages, we can easily develop tools for your own codebase.
The x/go/analysis package provides an ecosystem for developing static analysis tools that are run by go vet.
But sometimes we need more powerful analysis techniques.
Today, I'll introduce SSA form, which helps us perform deeper static analysis.
-->

---

# Single Static Assignment (SSA) form

* Each variable is assigned only once
  * Used in gc (Go compiler)
    * Used for optimization
  * Also used in static analysis tools
    * golang.org/x/tools/go/ssa package
    * Different from the one used in gc

```go
n := 10
n += 10
```

```go
n0 := 10
n1 := n0 + 10
```

<!--
Single Static Assignment, or SSA, is a form where each variable is assigned exactly once.
This technique is used in the Go compiler, gc, for optimizations.
SSA is also valuable for static analysis tools.
The golang.org/x/tools/go/ssa package provides SSA functionality for static analysis.
Note that this implementation is different from the one used internally in gc.
-->

---

# Types in x/tools/go/ssa package

* Functions consist of basic blocks
* Basic blocks consist of instructions
* Instructions have multiple values as operands

```go
Program
+-- Package...
    +-- Function...
        +-- BasicBlock...
            +-- Instruction...
                +-- Value (operand)...
```

<!--
The x/tools/go/ssa package has a hierarchical structure.
Programs contain Packages, which contain Functions.
Functions are made up of BasicBlocks - sequences of instructions without branches.
Each Instruction operates on Values as operands.
-->

---

<!-- {"layout": "title-body"} -->

# Basic blocks and CFG

* Basic blocks: straight-line instruction sequences
* Control Flow Graph (CFG)
  * Basic blocks as nodes
  * Branches as edges

```go
func f(n int) {
   if n < 10 {
       println("n < 10")
   } else {
       println("n >= 10")
   }
}
```

```mermaid
flowchart LR
    B0["<b>Block 0</b><br>*ssa.BinOp<br/>*ssa.If"]
    B1["<b>Block 1</b><br>*ssa.Call<br/>*ssa.Jump"]
    B2["<b>Block 2</b><br>*ssa.Return"]
    B3["<b>Block 3</b><br>*ssa.Call<br/>*ssa.Jump"]

    B0 -->|then| B1
    B0 -->|else| B3
    B1 --> B2
    B3 --> B2
```

<!--
When we convert Go code to SSA form, we get a Control Flow Graph.
The graph shows how basic blocks connect to each other.
We can see the program's control flow clearly.
This helps us analyze the code statically.
Next, let me show you a concrete example of using SSA for static analysis.
-->

---

<!-- {"layout": "title-body"} -->

# Detecting Spanner Session Leaks

* The Go SDK for Spanner can cause session leaks
  * See [README](https://github.com/googleapis/google-cloud-go/tree/main/spanner#session-leak)
* [github.com/gcpug/zagane](https://github.com/gcpug/zagane) detects these leaks
  * Checks if `Stop` method (or `Do` method) is called on `spanner.RowIterator`

```go
// BAD: Missing Stop() call - causes session leak
iter := client.Single().Query(ctx, stmt)
// FIX: Add defer iter.Stop()
for {
	row, err := iter.Next()
	// ...
}
```

<!--
Cloud Spanner is a powerful distributed database, but you need to be careful when using the Go SDK.
By default, if the session count goes over 400, your application will block.
You might see logs about high session count at runtime, but that's too late after deployment.
This code example shows a session leak because no Stop method is called.
The fix is simple. Just add defer iter.Stop() after creating the iterator.
Zagane, a tool I developed, uses SSA analysis to detect these missing calls statically.
This way, we can catch the problem before deployment.
-->

---

# Treating CFG as a Directed Graph

* Visualize the CFG as a simple directed graph
  * Red=iterator creation, Blue=function exit, Green=Stop/Do calls
* Consider all paths from start node to end node
  * Check if every path contains at least one green node

<!--
Now let me explain how Zagane detects session leaks using SSA.
We treat the CFG as a directed graph and color the nodes.
Red nodes are where iterators are created.
Blue nodes are where functions exit.
Green nodes are where Stop or Do methods are called.
Then we check all possible paths from red to blue.
If there's any path that doesn't go through a green node, we've found a potential session leak.
This approach lets us catch leaks before runtime.
-->

---

# Remove Green Nodes from Graph

* Remove green nodes calling `Stop` or `Do` methods
* Check if start (red) can reach end (blue)
* If reachable → potential session leak

> Algorithm by Yuya Watanabe.


<!--
Checking all paths from red to blue can be complex and expensive.
So we use a different approach.
Instead of listing all paths, we remove the green nodes from the graph.
Green nodes are where Stop or Do is called.
Then we check if there's still a path from red to blue.
If there is, it means there's a way to execute without calling Stop or Do.
That's a session leak.
This approach is much simpler and more efficient.
-->

---

# Conclusion

* SSA enables powerful static analysis
* CFG makes program flow analysis easy
* Simple graph algorithms solve complex problems
* Zagane's algorithm works for "do X after Y" cases
* Can also work for "do X before Y" cases
* Catches bugs before deployment

<!--
In conclusion, SSA form gives us powerful tools for static analysis.
The Control Flow Graph makes it easy to understand and analyze program flow.
By applying simple graph algorithms, we can solve complex analysis problems.
Zagane's algorithm works for cases where you need to do X after Y happens.
But it can also work in reverse, for cases where you need to do X before Y happens.
Tools like Zagane show how SSA can help us catch bugs before they reach production.
I hope this gives you ideas for building your own static analysis tools.
Thank you for listening.
-->

