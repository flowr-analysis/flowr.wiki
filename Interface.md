_<span title="an overview of flowR's interface">Generated</span> from '[wiki-interface.ts](https://github.com/flowr-analysis/flowr/tree/main/src/documentation/wiki-interface.ts "src/documentation/wiki-interface.ts")' on 2026-12-26, 07:26:13 UTC (v2.17.23, R v4.5.0), do not edit directly._

Although far from being as detailed as the in-depth explanation of [_flowR_](https://github.com/flowr-analysis/flowr/wiki/Core),
this wiki page explains how to interface with _flowR_ in more detail.
In general, command line arguments and other options provide short descriptions on hover over.

* [💻 Using the REPL](#using-the-repl)
* [⚙️ Configuring FlowR](#configuring-flowr)
* [⚒️ Writing Code](#writing-code)
* [💬 Communicating with the Server](#communicating-with-the-server)

<a id='using-the-repl'></a>
## 💻 Using the REPL

> [!NOTE]
> To execute arbitrary R commands with a repl request, _flowR_ has to be started explicitly with <span title="Description (Command Line Argument): Allow to access the underlying R session when using flowR (security warning: this allows the execution of arbitrary R code!)">`--r-session-access`</span>.
> Please be aware that this introduces a security risk and note that this relies on the [`r-shell` engine](https://github.com/flowr-analysis/flowr/wiki/Engines) .

Although primarily meant for users to explore,
there is nothing which forbids calling _flowR_ as a subprocess to use standard-in, -output, and -error
for communication (although you can access the REPL using the server as well,
with the [REPL Request](#message-request-repl-execution) message).

The read-eval-print loop&nbsp;(REPL) works relatively simple.
You can submit an expression (using <kbd>Enter</kbd>),
which is interpreted as an R&nbsp;expression by default but interpreted as a *command* if it starts with a colon (`:`).
The best command to get started with the REPL is <span title="Description (Repl Command): Show help information (aliases: :h, :?)">`:help`</span>.
Besides, you can leave the REPL either with the command <span title="Description (Repl Command): End the repl (aliases: :q, :exit)">`:quit`</span> or by pressing <kbd>Ctrl</kbd>+<kbd>C</kbd> twice.
When writing a *command*, you may press <kbd>Tab</kbd> to get a list of completions, if available.
Multiple commands can be entered in a single line by separating them with a semicolon (`;`), e.g. `:parse "x<-2"; :df*`.
If a command is given without R code, the REPL will re-use R code given in a previous command.
The prior example will hence return first the parsed AST of the program and then the dataflow graph for `"x <- 2"`.

> [!NOTE]
> If you develop flowR, you may want to launch the repl using the `npm run main-dev` command, this way, you get a non-minified version of flowR with debug information and hot-reloading of source files.

<details>
<summary>Available Commands</summary>

We currently offer the following commands (this with a `[*]` suffix are available with and without the star):

| Command | Description |
| ------- | ----------- |
| **<span title="Description (Repl Command): End the repl (aliases: :q, :exit)">:quit</span>** | End the repl (aliases: **:<span title="Alias of ':quit'. End the repl">q</span>**, **:<span title="Alias of ':quit'. End the repl">exit</span>**) |
| **<span title="Description (Repl Command): Execute the given code as R code. This requires the `--r-session-access` flag to be set and requires the r-shell engine. (aliases: :e, :r)">:execute</span>** | Execute the given code as R code. This requires the `--r-session-access` flag to be set and requires the r-shell engine. (aliases: **:<span title="Alias of ':execute'. Execute the given code as R code. This requires the `--r-session-access` flag to be set and requires the r-shell engine.">e</span>**, **:<span title="Alias of ':execute'. Execute the given code as R code. This requires the `--r-session-access` flag to be set and requires the r-shell engine.">r</span>**) |
| **<span title="Description (Repl Command): Get mermaid code for the control-flow graph of R code (aliases: :cfg, :cf)">:controlflow[*]</span>** | Get mermaid code for the control-flow graph of R code (star: Returns the URL to mermaid.live) (aliases: **:<span title="Alias of ':controlflow'. Get mermaid code for the control-flow graph of R code">cfg</span>**, **:<span title="Alias of ':controlflow'. Get mermaid code for the control-flow graph of R code">cf</span>**) |
| **<span title="Description (Repl Command): Get mermaid code for the control-flow graph with basic blocks (aliases: :cfgb, :cfb)">:controlflowbb[*]</span>** | Get mermaid code for the control-flow graph with basic blocks (star: Returns the URL to mermaid.live) (aliases: **:<span title="Alias of ':controlflowbb'. Get mermaid code for the control-flow graph with basic blocks">cfgb</span>**, **:<span title="Alias of ':controlflowbb'. Get mermaid code for the control-flow graph with basic blocks">cfb</span>**) |
| **<span title="Description (Repl Command): Get mermaid code for the dataflow graph (aliases: :d, :df)">:dataflow[*]</span>** | Get mermaid code for the dataflow graph (star: Returns the URL to mermaid.live) (aliases: **:<span title="Alias of ':dataflow'. Get mermaid code for the dataflow graph">d</span>**, **:<span title="Alias of ':dataflow'. Get mermaid code for the dataflow graph">df</span>**) |
| **<span title="Description (Repl Command): Get mermaid code for the normalized AST of R code (aliases: :n)">:normalize[*]</span>** | Get mermaid code for the normalized AST of R code (star: Returns the URL to mermaid.live) (alias: **:<span title="Alias of ':normalize'. Get mermaid code for the normalized AST of R code">n</span>**) |
| **<span title="Description (Repl Command): Get mermaid code for the simplified dataflow graph (aliases: :ds, :dfs)">:dataflowsimple[*]</span>** | Get mermaid code for the simplified dataflow graph (star: Returns the URL to mermaid.live) (aliases: **:<span title="Alias of ':dataflowsimple'. Get mermaid code for the simplified dataflow graph">ds</span>**, **:<span title="Alias of ':dataflowsimple'. Get mermaid code for the simplified dataflow graph">dfs</span>**) |
| **<span title="Description (Repl Command): Inspect and extend the signature database: `query` (identical to :query @signature), `info <name>` for where a function comes from (identical to :query @signature --origins), `add <path>` to mount another database/source, `download` to fetch the full-history database. (aliases: :sig)">:signature</span>** | Inspect and extend the signature database: `query` (identical to :query @signature), `info <name>` for where a function comes from (identical to :query @signature --origins), `add <path>` to mount another database/source, `download` to fetch the full-history database. (alias: **:<span title="Alias of ':signature'. Inspect and extend the signature database: `query` (identical to :query @signature), `info <name>` for where a function comes from (identical to :query @signature --origins), `add <path>` to mount another database/source, `download` to fetch the full-history database.">sig</span>**) |
| **<span title="Description (Repl Command): Just calculates the DFG, but only prints summary info (aliases: :d#, :df#)">:dataflowsilent</span>** | Just calculates the DFG, but only prints summary info (aliases: **:<span title="Alias of ':dataflowsilent'. Just calculates the DFG, but only prints summary info">d#</span>**, **:<span title="Alias of ':dataflowsilent'. Just calculates the DFG, but only prints summary info">df#</span>**) |
| **<span title="Description (Repl Command): Prints ASCII Art of the parsed, unmodified AST (aliases: :p)">:parse</span>** | Prints ASCII Art of the parsed, unmodified AST (alias: **:<span title="Alias of ':parse'. Prints ASCII Art of the parsed, unmodified AST">p</span>**) |
| **<span title="Description (Repl Command): Prints the version of flowR as well as the current version of R">:version</span>** | Prints the version of flowR as well as the current version of R
| **<span title="Description (Repl Command): Query the given R code (use 'help' for more information)">:query[*]</span>** | Query the given R code (use 'help' for more information) (star: Similar to query, but returns the output in json format.)
| **<span title="Description (Repl Command): Returns an ASCII representation of the dataflow graph (aliases: :df!)">:dataflowascii</span>** | Returns an ASCII representation of the dataflow graph (alias: **:<span title="Alias of ':dataflowascii'. Returns an ASCII representation of the dataflow graph">df!</span>**) |
| **<span title="Description (Repl Command): Returns summarization stats for the normalized AST (aliases: :n#)">:normalize#</span>** | Returns summarization stats for the normalized AST (alias: **:<span title="Alias of ':normalize#'. Returns summarization stats for the normalized AST">n#</span>**) |
| **<span title="Description (Repl Command): Show help information (aliases: :h, :?)">:help</span>** | Show help information (aliases: **:<span title="Alias of ':help'. Show help information">h</span>**, **:<span title="Alias of ':help'. Show help information">?</span>**) |

</details>

> [!TIP]
> 
> As indicated by the examples before, all REPL commands that operate on code keep track of the state.
> Hence, if you run a command like <span title="Description (Repl Command, starred version): Returns the URL to mermaid.live; Base Command: Get mermaid code for the dataflow graph (aliases: :d*, :df*)">`:dataflow*`</span> without providing R code,
> the REPL will re-use the R code provided in a previous command.
> Likewise, doing this will benefit from incrementality!
> If you request the dataflow graph with `:df* x <- 2 * y` and then want to see the parsed AST with `:parse`,
> the REPL will re-use previously obtained information and not re-parse the code again.
> 		

Generally, many commands offer shortcut versions in the REPL. Many queries, for example, offer a shortened format (see the example below).
Of special note, the [Config Query](https://github.com/flowr-analysis/flowr/wiki/%5BQuery%5D-Config)
can be used to also modify the currently active configuration of _flowR_ within the REPL (see the [wiki page](https://github.com/flowr-analysis/flowr/wiki/%5BQuery%5D-Config) for more information).

### Example: Retrieving the Dataflow Graph

To retrieve a URL to the [mermaid](https://mermaid.js.org/) diagram of the dataflow of a given expression,
use <span title="Description (Repl Command, starred version): Returns the URL to mermaid.live; Base Command: Get mermaid code for the dataflow graph (aliases: :d*, :df*)">`:dataflow*`</span> (or <span title="Description (Repl Command): Get mermaid code for the dataflow graph (aliases: :d, :df)">`:dataflow`</span> to get the mermaid code in the cli):

```shell
$ docker run -it --rm eagleoutice/flowr # or npm run flowr 
flowR repl v2.17.23, R grammar v14 (tree-sitter engine)
R> :dataflow* y <- 1 + x
```

<details>
<summary style='color:gray'>Output</summary>

```text
https://mermaid.live/view#base64:eyJjb2RlIjoiZmxvd2NoYXJ0IFREXG4gICAgMXt7XCJgKiM5MTtSTnVtYmVyIzkzOyogKioxKipcbiAgICAgICoxLjYqICgqKmlkOiAxKiopYFwifX1cbiAgICAyKFtcImAqIzkxO1JTeW1ib2wjOTM7KiAqKngqKlxuICAgICAgKjEuMTAqICgqKmlkOiAyKiopYFwiXSlcbiAgICAzW1tcImAqIzkxO1JCaW5hcnlPcCM5MzsqIGJhc2UjNTg7IzU4OyoqIzQzOyoqXG4gICAgICAqMS42LTEwKiAoKippZDogMyoqKVxuICAgIGFyZzogKDEsIDIpYFwiXV1cbiAgICBidWlsdC1pbjpfNDNfW1wiYEJ1aWx0LUluOlxuIzQzO2BcIl1cbiAgICBzdHlsZSBidWlsdC1pbjpfNDNfIHN0cm9rZTpncmF5LGZpbGw6Z3JheSxzdHJva2Utd2lkdGg6MnB4LG9wYWNpdHk6Ljg7XG4gICAgMFtcImAqIzkxO1JTeW1ib2wjOTM7KiAqKnkqKlxuICAgICAgKjEuMSogKCoqaWQ6IDAqKiwgdjogMylgXCJdXG4gICAgNFtbXCJgKiM5MTtSQmluYXJ5T3AjOTM7KiBiYXNlIzU4OyM1ODsqKiM2MDsjNDU7KipcbiAgICAgICoxLjEtMTAqICgqKmlkOiA0KiopXG4gICAgYXJnOiAoMCwgMylgXCJdXVxuICAgIGJ1aWx0LWluOl82MF8tW1wiYEJ1aWx0LUluOlxuIzYwOyM0NTtgXCJdXG4gICAgc3R5bGUgYnVpbHQtaW46XzYwXy0gc3Ryb2tlOmdyYXksZmlsbDpncmF5LHN0cm9rZS13aWR0aDoycHgsb3BhY2l0eTouODtcbiAgICAxIC0uLT58XCJmbG93XCJ8IDJcbiAgICBsaW5rU3R5bGUgMCBzdHJva2U6Z3JheSxjb2xvcjpncmF5O1xuICAgIDIgLS4tPnxcImZsb3dcInwgM1xuICAgIGxpbmtTdHlsZSAxIHN0cm9rZTpncmF5LGNvbG9yOmdyYXk7XG4gICAgMyAtLT58XCJyZWFkcywgYXJnXCJ8IDFcbiAgICAzIC0tPnxcInJlYWRzLCBhcmdcInwgMlxuICAgIDMgLS4tPnxcImZsb3dcInwgMFxuICAgIGxpbmtTdHlsZSA0IHN0cm9rZTpncmF5LGNvbG9yOmdyYXk7XG4gICAgMyAtLi0+fFwicmVhZHMsIGNhbGxzXCJ8IGJ1aWx0LWluOl80M19cbiAgICBsaW5rU3R5bGUgNSBzdHJva2U6Z3JheTtcbiAgICAwIC0tPnxcImRlZmluZWQtYnksIGZsb3dcInwgNFxuICAgIDAgLS0+fFwiZGVmaW5lZC1ieVwifCAzXG4gICAgNCAtLT58XCJyZWFkcywgYXJnXCJ8IDNcbiAgICA0IC0tPnxcInJldHVybnMsIGFyZ1wifCAwXG4gICAgNCAtLi0+fFwicmVhZHMsIGNhbGxzXCJ8IGJ1aWx0LWluOl82MF8tXG4gICAgbGlua1N0eWxlIDEwIHN0cm9rZTpncmF5OyIsIm1lcm1haWQiOiJ7XCJhdXRvU3luY1wiOnRydWV9In0=
```

Retrieve the dataflow graph of the expression `y <- 1 + x`. It looks like this:

```mermaid
flowchart LR
    1{{"`*#91;RNumber#93;* **1**
      *1.6* (**id: 1**)`"}}
    2(["`*#91;RSymbol#93;* **x**
      *1.10* (**id: 2**)`"])
    3[["`*#91;RBinaryOp#93;* base#58;#58;**#43;**
      *1.6-10* (**id: 3**)
    arg: (1, 2)`"]]
    built-in:_43_["`Built-In:
#43;`"]
    style built-in:_43_ stroke:gray,fill:gray,stroke-width:2px,opacity:.8;
    0["`*#91;RSymbol#93;* **y**
      *1.1* (**id: 0**, v: 3)`"]
    4[["`*#91;RBinaryOp#93;* base#58;#58;**#60;#45;**
      *1.1-10* (**id: 4**)
    arg: (0, 3)`"]]
    built-in:_60_-["`Built-In:
#60;#45;`"]
    style built-in:_60_- stroke:gray,fill:gray,stroke-width:2px,opacity:.8;
    1 -.->|"flow"| 2
    linkStyle 0 stroke:gray,color:gray;
    2 -.->|"flow"| 3
    linkStyle 1 stroke:gray,color:gray;
    3 -->|"reads, arg"| 1
    3 -->|"reads, arg"| 2
    3 -.->|"flow"| 0
    linkStyle 4 stroke:gray,color:gray;
    3 -.->|"reads, calls"| built-in:_43_
    linkStyle 5 stroke:gray;
    0 -->|"defined-by, flow"| 4
    0 -->|"defined-by"| 3
    4 -->|"reads, arg"| 3
    4 -->|"returns, arg"| 0
    4 -.->|"reads, calls"| built-in:_60_-
    linkStyle 10 stroke:gray;
```

<details>

<summary style="color:gray">R Code of the Dataflow Graph</summary>

The analysis ran (parse and normalize with the [tree-sitter](https://github.com/flowr-analysis/flowr/wiki/Engines) engine) in the generation environment. No [signature database](https://github.com/flowr-analysis/flowr/wiki/Signature-Database) is mounted, so `library()` attaches no exports (base-R names are still qualified, e.g., `stats::acf`). 
We encountered no unknown side effects during the analysis.

```r
y <- 1 + x
```

</details>

</details>

For small graphs like this, <span title="Description (Repl Command): Returns an ASCII representation of the dataflow graph (aliases: :df!)">`:dataflowascii`</span> also provides an ASCII representation directly in the REPL:

```shell
$ docker run -it --rm eagleoutice/flowr # or npm run flowr 
flowR repl v2.17.23, R grammar v14 (tree-sitter engine)
R> :df! y <- 1 + x
```

<details open>
<summary style='color:gray'>Output</summary>

```text
                        v<0>v
 c<4>c──────────────────| y |
 |<- |     ┌────────────v---v
 c---c     │
    │   c<3>c   0<1>0
    └───| + |───| 1 |───u<2>u
        c---c   0---0   | x |
           └────────────u---u
Edges:
3 -> 1: reads, arg          3 -> 2: reads, arg
3 -> 0: flows-to            1 -> 2: flows-to
2 -> 3: flows-to            4 -> 3: reads, arg
4 -> 0: returns, arg        0 -> 4: defined-by, flows-to
0 -> 3: defined-by
```

Retrieve the dataflow graph of the expression `y <- 1 + x` as ASCII art.

</details>

For the slicing with <span title="Description (Repl Command): Static backwards executable slicer for R">`:slicer`</span>, you have access to the same [magic comments](#slice-magic-comments) as with the [slice request](#message-request-slice).
Pass `--inline` to splice resolvable `source()` calls into the reconstruction so the slice is a single self-contained R text (the same as the static slice query's `inlineSources` flag).
See `--help` for more flags!

### Example: Interfacing with the File System

Many commands that allow for an R-expression (like <span title="Description (Repl Command, starred version): Returns the URL to mermaid.live; Base Command: Get mermaid code for the dataflow graph (aliases: :d*, :df*)">`:dataflow*`</span>) allow for a file as well
if the argument starts with `file://`.
If you are working from the root directory of the _flowR_ repository, the following gives you the parsed AST of the example file using the <span title="Description (Repl Command): Prints ASCII Art of the parsed, unmodified AST (aliases: :p)">`:parse`</span> command:

> **Watch mode**: Replace `file://` with `watch://` to enter watch mode.
> flowR runs the command immediately and then re-runs it every time the file (or any file inside the folder) changes.
> Enter any other command to leave watch mode.
> For example: `:df watch://analysis.R`. A path with spaces can be quoted as in a shell, as in `:df watch://"my project"/analysis.R`.

```shell
$ docker run -it --rm eagleoutice/flowr # or npm run flowr 
flowR repl v2.17.23, R grammar v14 (tree-sitter engine)
R> :parse file://test/testfiles/example.R
```

<details>
<summary style='color:gray'>Output</summary>

```text
File: test/testfiles/example.R

program
├ binaryoperator
│ ├ identifier "sum" (1:1─4)
│ ├ <- "<-" (1:5─7)
│ ╰ float "0" (1:8─9)
├ binaryoperator
│ ├ identifier "product" (2:1─8)
│ ├ <- "<-" (2:9─11)
│ ╰ float "1" (2:12─13)
├ binaryoperator
│ ├ identifier "w" (3:1─2)
│ ├ <- "<-" (3:3─5)
│ ╰ float "7" (3:6─7)
├ binaryoperator
│ ├ identifier "N" (4:1─2)
│ ├ <- "<-" (4:3─5)
│ ╰ float "10" (4:6─8)
├ forstatement
│ ├ for "for" (6:1─4)
│ ├ ( "(" (6:5─6)
│ ├ identifier "i" (6:6─7)
│ ├ in "in" (6:8─10)
│ ├ binaryoperator
│ │ ├ float "1" (6:11─12)
│ │ ├ : ":" (6:12─13)
│ │ ╰ parenthesizedexpression
│ │   ├ ( "(" (6:13─14)
│ │   ├ binaryoperator
│ │   │ ├ identifier "N" (6:14─15)
│ │   │ ├ - "-" (6:15─16)
│ │   │ ╰ float "1" (6:16─17)
│ │   ╰ ) ")" (6:17─18)
│ ├ ) ")" (6:18─19)
│ ╰ bracedexpression
│   ├ { "{" (6:20─21)
│   ├ binaryoperator
│   │ ├ identifier "sum" (7:3─6)
│   │ ├ <- "<-" (7:7─9)
│   │ ╰ binaryoperator
│   │   ├ binaryoperator
│   │   │ ├ identifier "sum" (7:10─13)
│   │   │ ├ + "+" (7:14─15)
│   │   │ ╰ identifier "i" (7:16─17)
│   │   ├ + "+" (7:18─19)
│   │   ╰ identifier "w" (7:20─21)
│   ├ binaryoperator
│   │ ├ identifier "product" (8:3─10)
│   │ ├ <- "<-" (8:11─13)
│   │ ╰ binaryoperator
│   │   ├ identifier "product" (8:14─21)
│   │   ├  "" (8:22─23)
│   │   ╰ identifier "i" (8:24─25)
│   ╰ } "}" (9:1─2)
├ call
│ ├ identifier "cat" (11:1─4)
│ ╰ arguments
│   ├ ( "(" (11:4─5)
│   ├ argument
│   │ ╰ string
│   │   ├ stringopen "\"" (11:5─6)
│   │   ├ stringcontent "Sum:" (11:6─10)
│   │   ╰ stringclose "\"" (11:10─11)
│   ├ comma "," (11:11─12)
│   ├ argument
│   │ ╰ identifier "sum" (11:13─16)
│   ├ comma "," (11:16─17)
│   ├ argument
│   │ ╰ string
│   │   ├ stringopen "\"" (11:18─19)
│   │   ├ stringcontent
│   │   │ ╰ escapesequence "\\n" (11:19─21)
│   │   ╰ stringclose "\"" (11:21─22)
│   ╰ ) ")" (11:22─23)
╰ call
  ├ identifier "cat" (12:1─4)
  ╰ arguments
    ├ ( "(" (12:4─5)
    ├ argument
    │ ╰ string
    │   ├ stringopen "\"" (12:5─6)
    │   ├ stringcontent "Product:" (12:6─14)
    │   ╰ stringclose "\"" (12:14─15)
    ├ comma "," (12:15─16)
    ├ argument
    │ ╰ identifier "product" (12:17─24)
    ├ comma "," (12:24─25)
    ├ argument
    │ ╰ string
    │   ├ stringopen "\"" (12:26─27)
    │   ├ stringcontent
    │   │ ╰ escapesequence "\\n" (12:27─29)
    │   ╰ stringclose "\"" (12:29─30)
    ╰ ) ")" (12:30─31)
```

Retrieve the parsed AST of the example file.

<details>

<summary>File Content</summary>

```r
sum <- 0
product <- 1
w <- 7
N <- 10

for (i in 1:(N-1)) {
  sum <- sum + i + w
  product <- product * i
}

cat("Sum:", sum, "\n")
cat("Product:", product, "\n")
```

</details>

As _flowR_ directly transforms this AST the output focuses on being human-readable instead of being machine-readable.
		
</details>

### Example: Run a Query

You can run any query supported by _flowR_ using the <span title="Description (Repl Command): Query the given R code (use 'help' for more information)">`:query`</span> command.
For example, to obtain the shapes of all data frames in a given piece of code, you can run:

```shell
$ docker run -it --rm eagleoutice/flowr # or npm run flowr 
flowR repl v2.17.23, R grammar v14 (tree-sitter engine)
R> :query @absint df-shape "x <- data.frame(a = 1:10, b = 1:10)\ny <- x$a"
```

<details open>
<summary style='color:gray'>Output</summary>

```text
Query: absint (4 ms)
   ╰ $12: (colnames: [{"a", "b"}, {}], cols: [2, 2], rows: [10, 10])
   ╰ $0: (colnames: [{"a", "b"}, {}], cols: [2, 2], rows: [10, 10])
```

Retrieve the shapes of all data frames in the given code.

</details>

To run the linter on a file, you can use (in this example, we just issue the `dead-code` linter on a small piece of code):

```shell
$ docker run -it --rm eagleoutice/flowr # or npm run flowr 
flowR repl v2.17.23, R grammar v14 (tree-sitter engine)
R> :query @linter rules:dead-code "if(FALSE) x <- 2"
```

<details open>
<summary style='color:gray'>Output</summary>

```text
Query: linter (4 ms)
   ╰ Dead Code (dead-code):
       ╰ certain:
           ╰ Code at 1.11-16 (1 quick fix(es) available)
```

Run the linter on the given code, with only the `dead-code` rule enabled.

</details>

For more information on the available queries, please check out the [Query API](https://github.com/flowr-analysis/flowr/wiki/Query-API).

<a id='configuring-flowr'></a>
## ⚙️ Configuring FlowR

When running _flowR_, you may want to specify some behaviors with a dedicated configuration file.
By default, flowR looks for a file named `flowr.json` in the current working directory (or any higher directory).
You can also specify a different file with <span title="Description (Command Line Argument): The name of the configuration file to use">`--config-file`</span> or pass the configuration inline using <span title="Description (Command Line Argument): The flowR configuration to use, as a JSON string">`--config-json`</span>.
A `flowr.json` found this way belongs to the analyzed project, so flowR ignores its options that decide what flowR executes or loads
(`defaultPlugins.*.1`, `repl.plugins.*.1`, `server.regexTimeout`, `engines.*.wasmPath`, `engines.*.treeSitterWasmPath`, `engines.*.rPath`, `solver.sigdb.additionalPaths`, `solver.sigdb.downloadRepo`, `solver.sigdb.autoSync`, `solver.sigdb.installedLibrary.paths`, `solver.sigdb.onDemand.enabled`, `solver.sigdb.onDemand.repositories`, `solver.sigdb.onDemand.cranMirror`, `solver.sigdb.onDemand.bioconductorMirror`, `solver.sigdb.onDemand.cacheDir`, `solver.instrument.dataflowExtractors`),
unless you pass <span title="Description (Command Line Argument): Keep the security-sensitive options (e.g., the R executable) of the flowr.json found in the working directory or a parent. Only use this for projects you trust.">`--trust-config`</span>.
To analyze code you do not trust, use the secure mode (<span title="Description (Command Line Argument): Run in secure mode for analyzing untrusted code: flowR does not start R (or any other process), does not access the network, does not search for project configs, and ignores security-sensitive options in every config. Cannot be disabled once enabled. Can also be enabled with the environment variable {italic FLOWR_SECURE_MODE=1}.">`--secure`</span>, see the [security policy](https://github.com/flowr-analysis/flowr/blob/main/.github/SECURITY.md)).
To inspect the current configuration, you can run flowr with the <span title="Description (Command Line Argument): Run with verbose logging (will be passed to the corresponding script)">`--verbose`</span> flag, or use the `config` [Query](https://github.com/flowr-analysis/flowr/wiki/Query-API).
Within the REPL this works by running the following:

```shell
:query @config
```

To work with the <a href="https://github.com/flowr-analysis/flowr/tree/main/src/config.ts#L165"><code>FlowrConfig</code></a> you can use the provided helper objects alongside its methods like
<a href="https://github.com/flowr-analysis/flowr/tree/main/src/config.ts#L1046"><code><span title="Creates a new flowr config that has the updated values.">FlowrConfig::<b>amend</b></span></code></a>.
The schema below documents every option; the ones you most likely want are:

- <a href="https://github.com/flowr-analysis/flowr/wiki/Interface#configuring-flowr" title="Configuration Option (boolean): Whether source calls should be ignored, causing {@link processSourceCall}'s behavior to be skipped.">ignoreSourceCalls</a>: ignore source calls when analyzing the code, i.e., ignore the inclusion of other files.
- <a href="https://github.com/flowr-analysis/flowr/wiki/Interface#configuring-flowr" title="Configuration Option (boolean): Whether load calls should be ignored, causing {@link processLoadCall}'s behavior to be skipped.">ignoreLoadCalls</a>: ignore load calls when analyzing the code, i.e., ignore the loading of r-data files.
- <a href="https://github.com/flowr-analysis/flowr/wiki/Interface#configuring-flowr" title="Configuration Option (object): Do you want to overwrite (parts) of the builtin definition?">semantics.environment.overwriteBuiltIns</a>: overwrite _flowR_'s handling of built-in functions, or clear the preset definitions entirely.
  See [Configure BuiltIn Semantics](#configure-builtin-semantics) for more information.
- <a href="https://github.com/flowr-analysis/flowr/wiki/Interface#configuring-flowr" title="Configuration Option (boolean): Whether calls drawing on a graphics device (e.g., `plot`) count as writing to it, which the ambient state queries then report.">semantics.ambient.drawingWritesDevice</a>: whether calls drawing on a graphics device (e.g., `plot`) count as writing the device in the ambient state queries.
- <a href="https://github.com/flowr-analysis/flowr/wiki/Interface#configuring-flowr" title="Configuration Option (boolean): Whether a sourced file flowR cannot read may bind S3/S4 methods that later calls dispatch to. This is sound, but chains every later call that may dispatch, so it is off by default.">solver.resolveSource.unseenMethods</a>: whether a sourced file _flowR_ cannot read may bind S3/S4 methods that later calls dispatch to (sound, but chains every such call, off by default).
- <a href="https://github.com/flowr-analysis/flowr/wiki/Interface#configuring-flowr" title="Configuration Option (string): How to resolve variables and their values. (one of &quot;disabled&quot;, &quot;alias&quot;, &quot;builtin&quot;)">solver.variables</a>: how to resolve variables and their values (`disabled`, `alias`, `builtin`).
- <a href="https://github.com/flowr-analysis/flowr/wiki/Interface#configuring-flowr" title="Configuration Option (array): The engine or set of engines to use for interacting with R code. An empty array means all available engines will be used.">engines</a> and <a href="https://github.com/flowr-analysis/flowr/wiki/Interface#configuring-flowr" title="Configuration Option (string): The default engine to use for interacting with R code. If this is undefined, an arbitrary engine from the specified list will be used. (one of &quot;tree-sitter&quot;, &quot;r-shell&quot;)">defaultEngine</a>: the engines used to interact with R code, see the [Engines wiki page](https://github.com/flowr-analysis/flowr/wiki/Engines).
- <a href="https://github.com/flowr-analysis/flowr/wiki/Interface#configuring-flowr" title="Configuration Option (array): Files a framework loads on its own, without any source() call (e.g. global.R in a shiny app), in the order they are loaded; flowR orders the matching project files accordingly and analyzes them as one program. Entries are case-insensitive globs matched against the file path, a plain name matches any file with that name, and entries matching no project file are warned about. Usually set per project kind via specializeConfig.">project.implicitSources</a>: the files a framework loads without any `source()` call, in the order in which they are
  loaded. Entries are globs (e.g. `R/*.R`) matched against the file path ignoring capitalization; one matching no file is reported.
- <a href="https://github.com/flowr-analysis/flowr/wiki/Interface#configuring-flowr" title="Configuration Option (object): Overwrite (parts of) the configuration depending on the project kind flowR detects, e.g. to give a shiny app its implicit sources.">specializeConfig</a>: overwrite (parts of) the configuration depending on the kind of project _flowR_ detects
  (e.g. `shiny-app`), which is how a shiny app gets its implicit sources by default. What you configure directly wins.
- <a href="https://github.com/flowr-analysis/flowr/wiki/Interface#configuring-flowr" title="Configuration Option (string): Overwrite the project kind flowR would otherwise infer from the analyzed files, e.g. when auto-detection guesses wrong. (one of &quot;package&quot;, &quot;script&quot;, &quot;shiny-app&quot;, &quot;notebook&quot;, &quot;project&quot;, &quot;unknown&quot;)">project.useProjectType</a>: skip that detection and force a project kind yourself, when auto-detection guesses wrong.
- <a href="https://github.com/flowr-analysis/flowr/wiki/Interface#configuring-flowr" title="Configuration Option (array): The default plugins to load when creating a new instance of FlowrAnalyzer">defaultPlugins</a> and <a href="https://github.com/flowr-analysis/flowr/wiki/Interface#configuring-flowr" title="Configuration Option (array): The plugins to load in REPL mode">repl.plugins</a>: the plugins to load for a new <a href="https://github.com/flowr-analysis/flowr/tree/main/src/project/flowr-analyzer.ts#L241"><code><span title="Central class for conducting analyses with FlowR. Use the FlowrAnalyzerBuilder to create a new instance. If you want the original pattern of creating a pipeline and running all steps, you can still do this with FlowrAnalyzer#runFull . To inspect the context of the analyzer, use FlowrAnalyzer#inspectContext (if you are a plugin and need to modify it, use FlowrAnalyzer#context instead).">FlowrAnalyzer</span></code></a> and in the REPL
  (use `flowr:default` to reference the former).

So you can configure _flowR_ by adding a file like the following:

<details>

<summary>Example Configuration File</summary>

```json
{
  "ignoreSourceCalls": true,
  "ignoreLoadCalls": true,
  "semantics": {
    "environment": {
      "overwriteBuiltIns": {
        "definitions": [
          {
            "type": "function",
            "names": [
              "foo"
            ],
            "processor": "builtin:assign",
            "config": {}
          }
        ]
      }
    }
  },
  "defaultPlugins": [
    "file:description",
    "versions:description"
  ],
  "repl": {
    "quickStats": false,
    "dfProcessorHeat": false,
    "hints": true,
    "plugins": [
      "flowr:default"
    ]
  },
  "project": {
    "resolveUnknownPathsOnDisk": true,
    "implicitSources": [
      "global.R",
      "app.R"
    ]
  },
  "notebook": {
    "inlineCells": "block",
    "runsPerCell": {
      "code": "once",
      "inline": "once"
    },
    "moves": "any",
    "countedOrders": 256,
    "countedStates": 200000,
    "shownOrders": 4,
    "downloadedOrders": 100000,
    "orderSearchSeconds": 5,
    "estimateProbes": 1000
  },
  "linter": {
    "disabledRules": []
  },
  "specializeConfig": {
    "shiny-app": {
      "project": {
        "implicitSources": [
          "global.R",
          "ui.R",
          "server.R",
          "app.R"
        ]
      }
    }
  },
  "engines": [
    {
      "type": "r-shell"
    }
  ],
  "solver": {
    "variables": "alias",
    "evalStrings": true,
    "trackEnvironments": true,
    "sigdb": {
      "enabled": true,
      "loadProjectDependencies": true,
      "eagerlyLoad": false,
      "eagerlyLoadExports": false,
      "linkBaseR": false,
      "linkDescriptionDependencies": false
    },
    "resolveSource": {
      "dropPaths": "no",
      "ignoreCapitalization": true,
      "inferWorkingDirectory": "active-script",
      "searchPath": []
    },
    "instrument": {},
    "slicer": {
      "threshold": 50
    }
  },
  "abstractInterpretation": {
    "wideningThreshold": 4,
    "followCalls": true,
    "dataFrame": {
      "maxColNames": 20,
      "readLoadedData": {
        "readExternalFiles": true,
        "maxReadLines": 1000000
      }
    }
  },
  "incremental": {
    "alwaysIncremental": false,
    "parsing": {
      "activated": false,
      "heuristics": {
        "activated": true,
        "mtime": true,
        "linesFrom": 500,
        "bytesFrom": 50000,
        "alwaysWithEdits": false,
        "minFiles": 1
      }
    },
    "dataflow": {
      "reuse": true,
      "activated": false,
      "checkpoints": 2,
      "minStatements": 0
    }
  },
  "gas": {
    "thresholds": {
      "memory": {
        "problematic": 0.7,
        "critical": 0.9
      },
      "timeMs": {
        "problematic": 100000,
        "critical": 120000
      }
    },
    "features": {}
  }
}
```

</details>

<details>
<a id='configure-builtin-semantics'></a>
<summary>Configure Built-In Semantics</summary>

`semantics/environment/overwriteBuiltins` accepts two keys:

- `loadDefaults` (boolean, initially `true`): If set to `true`, the default built-in definitions are loaded before applying the custom definitions. Setting this flag to `false` explicitly disables the loading of the default definitions.
- `definitions` (array, initially empty): Allows to overwrite or define new built-in elements. Each object within must have a `type` which is one of the below. Furthermore, they may define a string array of `names` which specifies the identifiers to bind the definitions to. You may use `assumePrimitive` to specify whether _flowR_ should assume that this is a primitive non-library definition (so you probably just do not want to specify the key).

  | Type            | Description                                                                                                                                                                                                                                                                                              | Example                                                                                                    |
  | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
  | `constant`    | Additionally allows for a `value` this should resolve to.                                                                                                                                                                                                                                                | `{ type: 'constant', names: ['NULL', 'NA'],  value: null }`                                                |
  | `function`    | Is a rather flexible way to define and bind built-in functions. For the time, we do not have extensive documentation to cover all the cases, so please either consult the sources with the `default-builtin-config/` folder or open a [new issue](https://github.com/flowr-analysis/flowr/issues/new/choose). | `{ type: 'function', names: ['next'], processor: 'builtin:d', config: { cfg: ExitPointType.Next } }` |
  | `replacement` | A comfortable way to specify replacement functions like `$<-` or `names<-`. They are named by the getter, so `names` registers `names<-`, which R runs for `names(x) <<- v` as well. | `{ type: 'replacement', names: ['[', '[['] }` |

</details>

<details>

<summary style='color:gray'>Full Configuration-File Schema</summary>

- _The configuration file format for flowR._ (object)
    - **logLevel** [optional] _flowR's global minimum log level, applied when the config is loaded._ (string)
        Only allows: 'silly', 'trace', 'debug', 'info', 'warn', 'error', 'fatal'
    - **ignoreSourceCalls** [optional] _Whether source calls should be ignored, causing {@link processSourceCall}'s behavior to be skipped._ (boolean)
    - **ignoreLoadCalls** [optional] _Whether load calls should be ignored, causing {@link processLoadCall}'s behavior to be skipped._ (boolean)
    - **semantics** _Configure language semantics and how flowR handles them._ (object)
        - **environment** [optional] _Semantics regarding how to handle the R environment._ (object)
            - **overwriteBuiltIns** [optional] _Do you want to overwrite (parts) of the builtin definition?_ (object)
                - **loadDefaults** [optional] _Should the default configuration still be loaded?_ (boolean)
                - **definitions** [optional] _The definitions to load/overwrite._ (array)
                Valid item types:
                    - (object)
        - **ambient** [optional] _Semantics regarding the global state (options, devices, files, ...) calls access._ (object)
            - **drawingWritesDevice** [optional] _Whether calls drawing on a graphics device (e.g., `plot`) count as writing to it, which the ambient state queries then report._ (boolean)
    - **defaultPlugins** [optional] _The default plugins to load when creating a new instance of FlowrAnalyzer_ (array)
    Valid item types:
        - (alternatives)
            - (string)
            - (array)
    - **repl** _Configuration options for the REPL._ (object)
        - **quickStats** [optional] _Whether to show quick stats in the REPL after each evaluation, with `fancyOut` including how much each phase contributed._ (boolean)
        - **dfProcessorHeat** [optional] _This instruments the dataflow processors to count how often each processor is called._ (boolean)
        - **hints** [optional] _Whether to show dim inline hints on the empty prompt (automatically disabled on non-interactive terminals)._ (boolean)
        - **plugins** [optional] _The plugins to load in REPL mode_ (array)
        Valid item types:
            - (alternatives)
                - (string)
                - (array)
        - **autoUseFileProtocol** [optional] _Prepend the file protocol to a repl input that looks like a path, instead of only warning about it._ (boolean)
        - **queryStats** [optional] _Whether `:query` closes with the line stating how long the queries took (`:query*` never prints it)._ (boolean)
        - **showPlugins** [optional] _Whether `:version` grays out the plugins that did not activate during the last analysis._ (boolean)
        - **fancyOut** [optional] _Whether a status line tells what the analysis is currently busy with, e.g. the file and line the dataflow analysis is at (automatically disabled on non-interactive terminals)._ (boolean)
        - **respectProtocols** [optional] _Whether `file://`, `watch://`, and URLs (or what looks like a path) in a repl input name what to load (default), everything is taken as code otherwise._ (boolean)
        - **query** [optional] _How `:query` presents results._ (object)
            - **limits** [optional] _Limits how much of the result of a query is listed._ (object)
                - **bullets** [optional] _How many top-level bullets to list (default 20), 0 lists all._ (number)
                - **subbullets** [optional] _How many bullets to list below another one (default 10), 0 lists all._ (number)
    - **server** [optional] _Configuration options for the server._ (object)
        - **regexTimeout** [optional] _For how many milliseconds matching the regular expressions of requests may block the server at once (default 1000), 0 does not limit them. The same holds for everything else in the process of the server, but nothing outside of it._ (number)
    - **project** _Project specific configuration options._ (object)
        - **resolveUnknownPathsOnDisk** [optional] _Whether to resolve unknown paths loaded by the r project disk when trying to source/analyze files._ (boolean)
        - **failOnInaccessiblePath** [optional] _Whether a directory that cannot be traversed during file discovery (e.g. due to permissions) aborts the analysis; when false (the default) such paths are logged and skipped._ (boolean)
        - **basePackages** [optional] _The packages considered part of R itself (base and recommended); if unset, flowR uses its built-in list._ (array)
        Valid item types:
            - (string)
        - **implicitSources** [optional] _Files a framework loads on its own, without any source() call (e.g. global.R in a shiny app), in the order they are loaded; flowR orders the matching project files accordingly and analyzes them as one program. Entries are case-insensitive globs matched against the file path, a plain name matches any file with that name, and entries matching no project file are warned about. Usually set per project kind via specializeConfig._ (array)
        Valid item types:
            - (string)
        - **useProjectType** [optional] _Overwrite the project kind flowR would otherwise infer from the analyzed files, e.g. when auto-detection guesses wrong._ (string)
            Only allows: 'package', 'script', 'shiny-app', 'notebook', 'project', 'unknown'
        - **assumeImplicitEcho** [optional] _Whether the top level of the analyzed code is echoed, so that every visible result printed there is collected as an output by the dependencies query (default true, false for a package)._ (boolean)
        - **discovery** [optional] _Scoping options for the default project discovery._ (object)
            - **full** [optional] _Collect every file below the project root (greedy) instead of only the files the detected project kind needs (default false)._ (boolean)
            - **perKind** [optional] _Per-kind include/exclude glob overrides layered on the default scoping._ (object)
            - **ignore** [optional] _Case-insensitive globs that drop matching files from the intelligent discovery, regardless of kind (e.g. .Renviron to ignore environment files)._ (array)
            Valid item types:
                - (string)
        - **classification** [optional] _Overrides for the signals flowR uses to classify the project kind._ (object)
            - **shinyDescriptionTypes** [optional] _DESCRIPTION Type: values that mark a shiny app._ (array)
            Valid item types:
                - (string)
            - **shinyEntryFiles** [optional] _File names a shiny app is assembled from._ (array)
            Valid item types:
                - (string)
            - **shinyUsagePattern** [optional] _Regex source evidencing shiny usage in an entry file._ (string)
            - **notebookExtensions** [optional] _File extensions marking a notebook._ (array)
            Valid item types:
                - (string)
    - **notebook** [optional] _How flowR splits notebooks into cells and how many orders of their cells it works through._ (object)
        - **inlineCells** [optional] _Whether the inline code of a notebook's text forms one cell per text block between two code chunks (`block`) or one per line (`line`)._ (string)
            Only allows: 'block', 'line'
        - **runsPerCell** [optional] _How often an order runs each cell._ (object)
            - **code** [optional] _How often an order runs each code cell: exactly once (`once`, as knitting does), `at-most-once`, `at-least-once`, or any number of times (`any`), as a live session may._ (string)
                Only allows: 'once', 'at-most-once', 'at-least-once', 'any'
            - **inline** [optional] _How often an order runs each inline code of the text, with the same choices as for code cells._ (string)
                Only allows: 'once', 'at-most-once', 'at-least-once', 'any'
        - **moves** [optional] _Which cell an order may run next after the last one: any, never one above it (`never-jump-back`), never more than the next one (`never-jump-ahead`), or only the last again or one that did not run yet (`blocks`)._ (string)
            Only allows: 'any', 'never-jump-back', 'never-jump-ahead', 'blocks'
        - **countedOrders** [optional] _How many orders of the cells the cell-order query and the playground count at most._ (number)
        - **countedStates** [optional] _How many states of the session the cell-order query at most goes through to count exactly the orders that run all cells once._ (number)
        - **estimateProbes** [optional] _How many random walks through the orders the cell-order query makes to estimate their number when it could not count them all._ (number)
        - **shownOrders** [optional] _How many of the orders that run all cells the playground shows._ (number)
        - **downloadedOrders** [optional] _How many orders that run all cells the playground saves at most when downloading them._ (number)
        - **orderSearchSeconds** [optional] _How many seconds the cell-order query at most counts the orders that run all cells, searches for the first of them, and for a statement to move out of a cycle, and the playground searches for them before it saves those it found as a file._ (number)
        - **evalBindsAny** [optional] _Whether a cell evaluating code flowR cannot see may bind any name, see the cell-order query; unset, only that query assumes it._ (boolean)
    - **linter** _Linter configuration options._ (object)
        - **disabledRules** _Linting rule names excluded from the default rule set (a rule requested explicitly via a linter query still runs). They add to what the kind of project disables, an empty list replaces that. Usually set per project kind via specializeConfig._ (array)
        Valid item types:
            - (string)
        - **disabledTags** [optional] _Linting rule tags whose rules are excluded from the default rule set (a rule requested explicitly via a linter query still runs). By default the cmd-check rules are disabled for everything but a package; a configured list replaces that default._ (array)
        Valid item types:
            - (string)
    - **inputSources** [optional] _Further frameworks the input-sources analysis should know about; entries are added to flowR's defaults._ (object)
        - **pure** [optional] _Functions that only pass the constantness of their arguments on._ (array)
        Valid item types:
            - (string)
        - **param** [optional] _Functions whose result is a 'param' input._ (array)
        Valid item types:
            - (string)
        - **file** [optional] _Functions whose result is a 'file' input._ (array)
        Valid item types:
            - (string)
        - **tempfile** [optional] _Functions whose result is a 'tempfile' input._ (array)
        Valid item types:
            - (string)
        - **glob** [optional] _Functions whose result is a 'glob' input._ (array)
        Valid item types:
            - (string)
        - **net** [optional] _Functions whose result is a 'net' input._ (array)
        Valid item types:
            - (string)
        - **rand** [optional] _Functions whose result is a 'rand' input._ (array)
        Valid item types:
            - (string)
        - **system** [optional] _Functions whose result is a 'system' input._ (array)
        Valid item types:
            - (string)
        - **ffi** [optional] _Functions whose result is a 'ffi' input._ (array)
        Valid item types:
            - (string)
        - **lang** [optional] _Functions whose result is a 'lang' input._ (array)
        Valid item types:
            - (string)
        - **options** [optional] _Functions whose result is a 'options' input._ (array)
        Valid item types:
            - (string)
        - **cmdline** [optional] _Functions whose result is a 'cmdline' input._ (array)
        Valid item types:
            - (string)
        - **user** [optional] _Functions whose result is a 'user' input._ (array)
        Valid item types:
            - (string)
        - **const** [optional] _Functions whose result is a 'const' input._ (array)
        Valid item types:
            - (string)
        - **scope** [optional] _Functions whose result is a 'scope' input._ (array)
        Valid item types:
            - (string)
        - **dconst** [optional] _Functions whose result is a 'dconst' input._ (array)
        Valid item types:
            - (string)
        - **unknown** [optional] _Functions whose result is a 'unknown' input._ (array)
        Valid item types:
            - (string)
        - **linkedObjects** [optional] _Objects a framework provides without a definition in the code, e.g. shiny's input._ (array)
        Valid item types:
            - (object)
        - **linkedEntryPoints** [optional] _Calls that hand a function to a framework, which binds its objects to the parameters by position._ (array)
        Valid item types:
            - (object)
    - **specializeConfig** [optional] _Overwrite (parts of) the configuration depending on the project kind flowR detects, e.g. to give a shiny app its implicit sources._ (object)
    - **engines** _The engine or set of engines to use for interacting with R code. An empty array means all available engines will be used._ (array)
    Valid item types:
        - (alternatives)
            - _The configuration for the tree sitter engine._ (object)
                - **type** [required] _Use the tree sitter engine._ (string)
                    Only allows: 'tree-sitter'
                - **wasmPath** [optional] _The path to the tree-sitter-r WASM binary to use. If this is undefined, this uses the default path._ (string)
                - **treeSitterWasmPath** [optional] _The path to the tree-sitter WASM binary to use. If this is undefined, this uses the default path._ (string)
                - **lax** [optional] _Whether to use the lax parser for parsing R code (allowing for syntax errors). If this is undefined, the strict parser will be used._ (boolean)
            - _The configuration for the R shell engine._ (object)
                - **type** [required] _Use the R shell engine._ (string)
                    Only allows: 'r-shell'
                - **rPath** [optional] _The path to the R executable to use. If this is undefined, this uses the default path._ (string)
                - **pipeBind** [optional] _Whether to enable R's experimental pipe-bind operator "=>" by setting _R_USE_PIPEBIND_ for the R session (default false); R itself keeps this off by default, as it is experimental and has never shipped in a release version of R._ (boolean)
    - **defaultEngine** [optional] _The default engine to use for interacting with R code. If this is undefined, an arbitrary engine from the specified list will be used._ (string)
        Only allows: 'tree-sitter', 'r-shell'
    - **solver** _How to resolve constants, constraints, cells, ..._ (object)
        - **variables** _How to resolve variables and their values._ (string)
            Only allows: 'disabled', 'alias', 'builtin'
        - **evalStrings** _Should we include eval(parse(text="...")) calls in the dataflow graph?_ (boolean)
        - **trackEnvironments** [optional] _Track user-created environments (new.env, assign/get/local with envir=, dollar-assign, attach). When false, all envir-style calls fall through conservatively._ (boolean)
        - **sigdb** _Resolving library exports from a signature database._ (object)
            - **enabled** [optional] _Resolve library()/use() exports from a signature database (default true); when false no database is consulted._ (boolean)
            - **loadProjectDependencies** [optional] _Load the project's declared dependencies from its metadata files (DESCRIPTION Imports/Depends, rproject.toml, uvr.toml, rig rproj.toml and script blocks, renv.lock, rv.lock, uvr.lock, rig lockfiles) (default true); when false these files are not read for dependencies._ (boolean)
            - **eagerlyLoad** [optional] _Parse the database up front rather than on the first package load (default false, ignored if disabled)._ (boolean)
            - **eagerlyLoadExports** [optional] _Add a vertex for every export on load rather than on demand (default false); keeps the dataflow graph small._ (boolean)
            - **assumedRVersion** [optional] _R version assumed when resolving versioned (base-R) exports: a pin like "4.5" or "auto" to detect the installed R (default "auto")._ (string)
            - **linkBaseR** [optional] _Eagerly attach base-R namespaces so bare base calls resolve without library() (default false)._ (boolean)
            - **linkBaseRCalls** [optional] _Add a lightweight Reads edge from a bare base-R call to its signature-database function vertex (default false; base-R qualification is edge-free otherwise)._ (boolean)
            - **linkPackageCalls** [optional] _Add a lightweight Reads edge from a resolved package call to its signature-database function vertex (default false)._ (boolean)
            - **linkDescriptionDependencies** [optional] _Eagerly attach the namespaces of the project's declared DESCRIPTION dependencies (Imports/Depends) so their exports resolve without an explicit library() (default false)._ (boolean)
            - **warmInBackground** [optional] _Decompress the hot shards (base + most-downloaded) in a background task on startup so the first library() lookup is warm (default false; for long-running servers/REPLs)._ (boolean)
            - **additionalPaths** [optional] _Extra directories or bundle/manifest files searched for signature databases (alongside the shipped default and $FLOWR_SIGDB_DIR); a downloaded full-history bundle placed here is mounted automatically._ (array)
            Valid item types:
                - (string)
            - **downloadRepo** [optional] _GitHub owner/repo the full-history bundle is downloaded from via ":signature download" (default "flowr-analysis/flowr"; the release tag comes from the committed sigdb.remote.json unless a version is given)._ (string)
            - **autoSync** [optional] _On startup, re-download shards whose committed sigdb.remote.json hash no longer matches the cache, in the background (default false; opt-in network sync after a git pull)._ (boolean)
            - **installedLibrary** [optional] _Recovering packages no signature database knows from the copy installed on this machine._ (object)
                - **enabled** [required] _Recover packages no signature database knows from their installed copy (default false)._ (boolean)
                - **paths** [optional] _Library directories to search; when empty they are discovered from the environment and the project._ (array)
                Valid item types:
                    - (string)
                - **useEnvironment** [optional] _Search the libraries R_LIBS_USER/R_LIBS/R_LIBS_SITE name (default true)._ (boolean)
                - **useProjectLibrary** [optional] _Search a project-local renv/packrat library (default true)._ (boolean)
                - **maxDepth** [optional] _How far to descend into the nested layout of a project-local library (default 3)._ (number)
                - **packages** [optional] _Only recover packages whose name matches one of these regular expressions; empty means any._ (array)
                Valid item types:
                    - (string)
            - **onDemand** [optional] _Recovering packages no signature database knows from their sources on CRAN, Bioconductor, or GitHub._ (object)
                - **enabled** [required] _Fetch and recover the sources of packages no signature database knows when the analyzed code uses them (default false, accesses the network)._ (boolean)
                - **sources** [optional] _Where to look, in order: github, cran, bioconductor, or a source a plugin adds (default ["github", "cran", "bioconductor"])._ (array)
                Valid item types:
                    - (string)
                - **repositories** [optional] _GitHub repositories (owner/repo[/subdir][@ref]) to fetch packages from, by package name. The analyzed project may name more (DESCRIPTION Remotes, install_github calls)._ (object)
                - **packages** [optional] _Only recover packages whose name matches one of these regular expressions, empty means any._ (array)
                Valid item types:
                    - (string)
                - **cranMirror** [optional] _The CRAN src/contrib/ to fetch from, over https (default https://cloud.r-project.org/src/contrib/). It may be on the local network._ (string)
                - **bioconductorMirror** [optional] _The Bioconductor host, over https (default https://bioconductor.org). It may be on the local network._ (string)
                - **bioconductorRelease** [optional] _The Bioconductor release to fetch from: release, devel, or a number like 3.20 (default release)._ (string)
                - **githubMirrors** [optional] _Use the GitHub mirrors of CRAN (cran/<pkg>) and Bioconductor (bioc/<pkg>) (default true)._ (boolean)
                - **maxPackages** [optional] _The most packages to fetch for one analysis (default 25)._ (number)
                - **maxArchiveMb** [optional] _The most MiB a package archive may have (default 32). It may unpack to three times that, at most 128 MiB._ (number)
                - **offline** [optional] _Only use what was fetched before, never the network (default false)._ (boolean)
                - **retryAfterHours** [optional] _How many hours to wait before asking again for a package no source had (default 24)._ (number)
                - **cacheDir** [optional] _Where to cache what was fetched (default the on-demand directory of the signature cache)._ (string)
            - **blobCacheBudgetMb** [optional] _How many MiB of decoded package blobs every open bundle may hold together (default 16)._ (number)
            - **versionSelection** [optional] _When a project constrains a dependency, resolve to the newest (default), oldest, or system-installed version satisfying it; system needs R and falls back to newest. Base-R packages always resolve against the assumed R version._ (string)
                Only allows: 'newest', 'oldest', 'system'
            - **versionOverrides** [optional] _Force an exact version for specific packages (name -> version), overriding both the project constraint and the versionSelection policy (default {})._ (object)
        - **versionManagement** _Policies for reasoning about dependency versions._ (object)
            - **linkedVersionGroups** [optional] _Groups of packages that must resolve to the same version; version guessing intersects each group so its members stay mutually compatible (default [])._ (array)
            Valid item types:
                - (array)
                Valid item types:
                    - (string)
        - **assumeAttachedPackages** [optional] _Packages to treat as attached without a `library()` call, so what the built-in configuration states about them applies to the analyzed code. The base packages R attaches on startup already resolve without it._ (array)
        Valid item types:
            - (string)
        - **transitiveSideEffectRounds** [optional] _How many rounds the transitive side-effect fixpoint may run before it is cut off (default 32); the propagation stops on its own as soon as a round adds nothing._ (number)
        - **maxOverlayDepth** [optional] _How many binding overlays may stack on one environment frame before a write flattens them (default 4); a pure performance knob, trading lookup cost against copy cost without changing any result._ (number)
        - **instrument** (object)
            - **dataflowExtractors** [optional] _These keys are only intended for use within code, allowing to instrument the dataflow analyzer!_ (any)
        - **resolveSource** [optional] _If lax source calls are active, flowR searches for sourced files much more freely, based on the configurations you give it. This option is only in effect if `ignoreSourceCalls` is set to false._ (object)
            - **dropPaths** _Allow to drop the first or all parts of the sourced path, if it is relative._ (string)
                Only allows: 'no', 'once', 'all'
            - **ignoreCapitalization** _Search for filenames matching in the lowercase._ (boolean)
            - **inferWorkingDirectory** _Try to infer the working directory from the main or any script to analyze._ (string)
                Only allows: 'no', 'main-script', 'active-script', 'any-script'
            - **searchPath** _Additionally search in these paths._ (array)
            Valid item types:
                - (string)
            - **repeatedSourceLimit** [optional] _How often the same file can be sourced within a single run? Please be aware: in case of cyclic sources this may not reach a fixpoint so give this a sensible limit._ (number)
            - **applyReplacements** _Provide name replacements for loaded files_ (array)
            Valid item types:
                - (object)
            - **assumeFilesExist** [optional] _Assume a sourced file is always there, making what it defines certain instead of conditional on the source call._ (boolean)
            - **unseenMethods** [optional] _Whether a sourced file flowR cannot read may bind S3/S4 methods that later calls dispatch to. This is sound, but chains every later call that may dispatch, so it is off by default._ (boolean)
        - **slicer** [optional] _The configuration for the slicer._ (object)
            - **threshold** [optional] _The maximum number of iterations to perform on a single function call during slicing._ (number)
            - **autoExtend** [optional] _If set, the slicer will gain an additional post-pass._ (boolean)
    - **abstractInterpretation** _The configuration options for abstract interpretation._ (object)
        - **wideningThreshold** _The threshold for the number of visitations of a node at which widening should be performed to ensure the termination of the fixpoint iteration._ (number)
        - **followCalls** _Whether the abstract interpretation is interprocedural, i.e. whether it steps into the functions a call may dispatch to._ (boolean)
        - **dataFrame** _The configuration of the shape inference for data frames._ (object)
            - **maxColNames** _The maximum number of columns names to infer for data frames before over-approximating the column names to top._ (number)
            - **readLoadedData** _Configuration options for reading data frame shapes from loaded external data files, such as CSV files._ (object)
                - **readExternalFiles** _Whether data frame shapes should be extracted from loaded external files, such as CSV files._ (boolean)
                - **maxReadLines** _The maximum number of lines to read when extracting data frame shapes from loaded files, such as CSV files._ (number)
    - **incremental** (object)
        - **alwaysIncremental** _Always take the incremental path, regardless of heuristics._ (boolean)
        - **parsing** (object)
            - **activated** _If set, incremental parsing will be used._ (boolean)
            - **heuristics** (object)
                - **activated** [optional] _If set, the heuristics for incremental parsing will be used._ (boolean)
                - **mtime** [optional] _Skip reparsing entirely if the file's modification time is unchanged since the last parse._ (boolean)
                - **linesFrom** [optional] _Only consider incremental parsing for files with at least this many lines._ (number)
                - **bytesFrom** [optional] _Only consider incremental parsing for files with at least this many bytes._ (number)
                - **alwaysWithEdits** [optional] _Always take the incremental path whenever there is a computed edit region, regardless of the other thresholds._ (boolean)
                - **minFiles** [optional] _Only apply these heuristics once the project has at least this many files loaded._ (number)
        - **dataflow** (object)
            - **reuse** [optional] _Hand out the last dataflow analysis again if the files did not change besides their comments._ (boolean)
            - **activated** _Resume the analysis of a file after its last unchanged top-level statement, from checkpoints the analysis before kept._ (boolean)
            - **checkpoints** [optional] _After how many of the last top-level statements to keep a checkpoint to resume from (each copies the graph)._ (number)
            - **minStatements** [optional] _Keep checkpoints only for files with at least this many top-level statements._ (number)
    - **gas** [optional] _Resource-usage guard (gas) configuration. All feature factors default to 0 (disabled). See https://github.com/flowr-analysis/flowr/wiki/Core#gas-resource-guard._ (object)
        - **thresholds** [optional] _Thresholds for all gas checks (scaled by per-feature factor), boundable per feature._ (object)
            - **memory** [optional] _Heap-usage fraction thresholds (0-1), either shared or given per feature key (with `default` covering the rest)._ (object)
                - **problematic** [optional] _Heap fraction (0-1) above which Problematic is returned, for every feature without an entry of its own._ (number)
                - **critical** [optional] _Heap fraction (0-1) above which Critical is returned, for every feature without an entry of its own._ (number)
            - **timeMs** [optional] _Elapsed analysis time thresholds in milliseconds, either shared or given per feature key (with `default` covering the rest)._ (object)
                - **problematic** [optional] _Elapsed ms above which Problematic is returned, for every feature without an entry of its own._ (number)
                - **critical** [optional] _Elapsed ms above which Critical is returned, for every feature without an entry of its own._ (number)
            - **steps** [optional] _Processed-AST-node thresholds, counted rather than sampled; only a key that arms a budget (`dataflow`) reads them._ (object)
                - **problematic** [optional] _Processed AST nodes above which Problematic is returned, for every feature without an entry of its own._ (number)
                - **critical** [optional] _Processed AST nodes above which the extraction is cut short, for every feature without an entry of its own._ (number)
            - **vertices** [optional] _Created-dataflow-vertex thresholds, counted like `steps`._ (object)
                - **problematic** [optional] _Created dataflow vertices above which Problematic is returned, for every feature without an entry of its own._ (number)
                - **critical** [optional] _Created dataflow vertices above which the extraction is cut short, for every feature without an entry of its own._ (number)
        - **features** [optional] _Per-feature sensitivity factors. 0 or absent disables gas checking for that feature. A factor of 2 makes the feature twice as sensitive. Recognised keys: `source`, `side-effect-linking`, `linter`, `slicer`, `dataflow`._ (object)
        - **countedCheckEvery** [optional] _How many counted steps pass between two accountings of an armed check, be it a dataflow budget or the slicer's traversal (default 128); trades overshoot against the cost of the check._ (number)
        - **heapProvider** [optional] _Custom heap statistics source (programmatic configs only), overriding the built-in v8/performance.memory detection._ (function)

</details>

<a id='writing-code'></a>
## ⚒️ Writing Code

_flowR_ can be used as a [module](https://www.npmjs.com/package/@eagleoutice/flowr) and offers several main classes and interfaces that are interesting for extension writers 
(see the [Visual Studio Code extension](https://marketplace.visualstudio.com/items?itemName=code-inspect.vscode-flowr) or the [Core](https://github.com/flowr-analysis/flowr/wiki/Core) wiki page for more information).

### Creating Analyses with _flowR_

Nowadays, instances of the <a href="https://github.com/flowr-analysis/flowr/tree/main/src/project/flowr-analyzer.ts#L241"><code><span title="Central class for conducting analyses with FlowR. Use the FlowrAnalyzerBuilder to create a new instance. If you want the original pattern of creating a pipeline and running all steps, you can still do this with FlowrAnalyzer#runFull . To inspect the context of the analyzer, use FlowrAnalyzer#inspectContext (if you are a plugin and need to modify it, use FlowrAnalyzer#context instead).">FlowrAnalyzer</span></code></a> should be used as central frontend to get analysis results from _flowR_.
The entry points an analysis is written against are re-exported from the package root (`import { FlowrAnalyzerBuilder } from '@eagleoutice/flowr'`);
everything else stays reachable under its own path, as in `@eagleoutice/flowr/dataflow/graph/graph`.
For example, a program slice can be created like this:

```ts
const analyzer = await new FlowrAnalyzerBuilder()
    .setEngine('tree-sitter')
    .build();
analyzer.addRequest('x <- 1\ny <- x\nx');
const { slice, reconstruct } = await analyzer.query({ type: 'static-slice', criteria: ['3@x'] });
```

For more information, please have a look at the [Analyzer](https://github.com/flowr-analysis/flowr/wiki/Analyzer) wiki page, which explains how to construct and use the <a href="https://github.com/flowr-analysis/flowr/tree/main/src/project/flowr-analyzer.ts#L241"><code><span title="Central class for conducting analyses with FlowR. Use the FlowrAnalyzerBuilder to create a new instance. If you want the original pattern of creating a pipeline and running all steps, you can still do this with FlowrAnalyzer#runFull . To inspect the context of the analyzer, use FlowrAnalyzer#inspectContext (if you are a plugin and need to modify it, use FlowrAnalyzer#context instead).">FlowrAnalyzer</span></code></a> in more detail.
To work with specific perspectives, you can also consult the respective pages like the [Dataflow Graph](https://github.com/flowr-analysis/flowr/wiki/Dataflow-Graph) or the [Abstract Interpretation](https://github.com/flowr-analysis/flowr/wiki/Abstract-Interpretation) wiki pages.
### The Pipeline Executor (Low-Level Interface)

Once, in the beginning, _flowR_ was meant to produce a dataflow graph merely to provide *program slices*. 
However, with continuous updates, the [Dataflow Graph](https://github.com/flowr-analysis/flowr/wiki/Dataflow-Graph) repeatedly proves to be the more interesting part.
With this, we restructured _flowR_'s originally *hardcoded* pipeline to be far more flexible. 
Now, it can be theoretically extended or replaced with arbitrary steps, optional steps, and what we call 'decorations' of these steps. 
In short, a slicing pipeline using the <a href="https://github.com/flowr-analysis/flowr/tree/main/src/core/pipeline-executor.ts#L97"><code><span title="**Please note:** The PipelineExecutor is now considered to be a rather low-level API for flowR. While it still works and is the basis for all other layers, we strongly recommend using the FlowrAnalyzer and its builder to create and use an analyzer instance that is pre-configured for your use-case. The pipeline executor allows to execute arbitrary pipelines in a step-by-step fashion. If you are not...">PipelineExecutor</span></code></a> looks like this:

```ts

const slicer = new PipelineExecutor(DEFAULT_SLICING_PIPELINE, {
  parser:    new RShell(),
  request:   requestFromInput('x <- 1\nx + 1'),
  criterion: ['2@x']
})
const slice = await slicer.allRemainingSteps()
// console.log(slice.reconstruct.code)
```

<details><summary>More Information</summary>

If you compare this, with what you would have done with the old (and removed) `SteppingSlicer`, 
this essentially just requires you to replace the `SteppingSlicer` with the <a href="https://github.com/flowr-analysis/flowr/tree/main/src/core/pipeline-executor.ts#L97"><code><span title="**Please note:** The PipelineExecutor is now considered to be a rather low-level API for flowR. While it still works and is the basis for all other layers, we strongly recommend using the FlowrAnalyzer and its builder to create and use an analyzer instance that is pre-configured for your use-case. The pipeline executor allows to execute arbitrary pipelines in a step-by-step fashion. If you are not...">PipelineExecutor</span></code></a>
and to pass the <a href="https://github.com/flowr-analysis/flowr/tree/main/src/core/steps/pipeline/default-pipelines.ts#L15"><code>DEFAULT_SLICING_PIPELINE</code></a> as the first argument.
The <a href="https://github.com/flowr-analysis/flowr/tree/main/src/core/pipeline-executor.ts#L97"><code><span title="**Please note:** The PipelineExecutor is now considered to be a rather low-level API for flowR. While it still works and is the basis for all other layers, we strongly recommend using the FlowrAnalyzer and its builder to create and use an analyzer instance that is pre-configured for your use-case. The pipeline executor allows to execute arbitrary pipelines in a step-by-step fashion. If you are not...">PipelineExecutor</span></code></a>...

1. Provides structures to investigate the results of all intermediate steps
2. Can be executed step-by-step
3. Can repeat steps (e.g., to calculate multiple slices on the same input)

See the in-code documentation for more information.

</details>

### Using the <a href="https://github.com/flowr-analysis/flowr/tree/main/src/r-bridge/shell.ts#L133"><code><span title="The RShell represents an interactive session with the R interpreter. You can configure it by RShellOptions . At the moment we are using a live R session (and not networking etc.) to communicate with R easily, which allows us to install packages etc. However, this might and probably will change in the future (leaving this as a legacy mode :D)">RShell</span></code></a> to Interact with R

The <a href="https://github.com/flowr-analysis/flowr/tree/main/src/r-bridge/shell.ts#L133"><code><span title="The RShell represents an interactive session with the R interpreter. You can configure it by RShellOptions . At the moment we are using a live R session (and not networking etc.) to communicate with R easily, which allows us to install packages etc. However, this might and probably will change in the future (leaving this as a legacy mode :D)">RShell</span></code></a> class allows interfacing with the `R`&nbsp;ecosystem installed on the host system.
Please have a look at [flowR's Engines](https://github.com/flowr-analysis/flowr/wiki/Engines) for more information on alternatives (for example, the <a href="https://github.com/flowr-analysis/flowr/tree/main/src/r-bridge/lang-4.x/tree-sitter/tree-sitter-executor.ts#L27"><code><span title="Synchronous and (way) faster alternative to the RShell using tree-sitter.">TreeSitterExecutor</span></code></a>).

> [!IMPORTANT]
> 
> Each <a href="https://github.com/flowr-analysis/flowr/tree/main/src/r-bridge/shell.ts#L133"><code><span title="The RShell represents an interactive session with the R interpreter. You can configure it by RShellOptions . At the moment we are using a live R session (and not networking etc.) to communicate with R easily, which allows us to install packages etc. However, this might and probably will change in the future (leaving this as a legacy mode :D)">RShell</span></code></a> controls a new instance of the R&nbsp;interpreter, 
> make sure to call <code><a href="https://github.com/flowr-analysis/flowr/tree/main/src/r-bridge/shell.ts#L316"><span title="Close the current R session, makes the object effectively invalid (can no longer be reopened etc.)">RShell::<i>close</i></span></a>()</code> when you are done.

You can start a new "session" by constructing a new object with <code>new <a href="https://github.com/flowr-analysis/flowr/tree/main/src/r-bridge/shell.ts#L133"><span title="The RShell represents an interactive session with the R interpreter. You can configure it by RShellOptions . At the moment we are using a live R session (and not networking etc.) to communicate with R easily, which allows us to install packages etc. However, this might and probably will change in the future (leaving this as a legacy mode :D)">RShell</span></a>()</code>.

However, there are several options that may be of interest 
(e.g., to automatically revive the shell in case of errors or to control the name location of the R process on the system).

With a shell object (let's call it `shell`), you can execute R code by using <a href="https://github.com/flowr-analysis/flowr/tree/main/src/r-bridge/shell.ts#L197"><code><span title="sends the given command directly to the current R session will not do anything to alter input markers!">RShell::<i>sendCommand</i></span></code></a>,
for example <code>shell.<a href="https://github.com/flowr-analysis/flowr/tree/main/src/r-bridge/shell.ts#L197"><span title="sends the given command directly to the current R session will not do anything to alter input markers!">sendCommand</span></a>("1 + 1")</code>.
However, this does not return anything, so if you want to collect the output of your command, use
<a href="https://github.com/flowr-analysis/flowr/tree/main/src/r-bridge/shell.ts#L277"><code><span title="Send a command and collect the output">RShell::<i>sendCommandWithOutput</i></span></code></a> instead.

<a id='communicating-with-the-server'></a>
## 💬 Communicating with the Server

As explained in the [Overview](https://github.com/flowr-analysis/flowr/wiki/Overview), you can run the [TCP](https://de.wikipedia.org/wiki/Transmission_Control_Protocol)&nbsp;server by adding the <span title="Description (Command Line Argument): Do not drop into a repl, but instead start a server on the given port (default: 1042) and listen for messages.">`--server`</span> flag (and, due to the interactive mode, exit with the conventional <kbd>CTRL</kbd>+<kbd>C</kbd>).
Currently, every connection is handled by the same underlying `RShell` - so the server is not designed to handle many clients at a time.
Additionally, the server is not well guarded against attacks (e.g., you can theoretically spawn an arbitrary number of&nbsp;RShell sessions on the target machine).
However, matching the regular expressions of a request is limited in time, so a request fails if they take too long (see `server.regexTimeout` in the configuration, `0` disables this).

Every message has to be given in a single line (i.e., without a newline in-between) and end with a newline character (which is optional for a message of a WebSocket). Nevertheless, we will pretty-print example given in the following segments for the ease of reading.

> [!NOTE]
> 
> The default <span title="Description (Command Line Argument): Do not drop into a repl, but instead start a server on the given port (default: 1042) and listen for messages.">`--server`</span> uses a simple [TCP](https://de.wikipedia.org/wiki/Transmission_Control_Protocol)
> connection. If you want _flowR_ to expose a [WebSocket](https://de.wikipedia.org/wiki/WebSocket) server instead, add the <span title="Description (Command Line Argument): If the server flag is set, use websocket for messaging">`--ws`</span> flag (i.e., <span title="Description (Command Line Argument): Do not drop into a repl, but instead start a server on the given port (default: 1042) and listen for messages.">`--server`</span> <span title="Description (Command Line Argument): If the server flag is set, use websocket for messaging">`--ws`</span>) when starting _flowR_ from the command line.

<ul><li>
<a id="message-hello"></a>
<b>Hello</b> Message (<code>hello</code>) 
<details>

<summary style="color:gray"> View Details. <i>The server informs the client about the successful connection and provides Meta-Information.</i> </summary>

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Server

    
    Client-->Server: connects
    Server->>Client: hello
	
```

After launching _flowR_, for example, with <code>docker run -it --rm eagleoutice/flowr <span title="Description (Command Line Argument): Do not drop into a repl, but instead start a server on the given port (default: 1042) and listen for messages.">-<span/>-server</span></code>&nbsp;(🐳️), connecting should present you with a `hello` message, that amongst others should reveal the versions of&nbsp;_flowR_ and&nbsp;R, using the [semver 2.0](https://semver.org/spec/v2.0.0.html) versioning scheme.
The message looks like this:

```json
{
  "type": "hello",
  "clientName": "client-0",
  "versions": {
    "flowr": "2.17.23",
    "r": "4.5.0",
    "engine": "r-shell"
  }
}
```

There are currently a few messages that you can send after the hello message.
If you want to _slice_ a piece of R code you first have to send an [analysis request](#message-request-file-analysis), so that you can send one or multiple slice requests afterward.
Requests for the [REPL](#message-request-repl-execution) are independent of that.
	
<hr>

<details>
<summary style="color:gray">Message schema (<code>hello</code>)</summary>

For the definition of the hello message, please see it's implementation at [`./src/cli/repl/server/messages/message-hello.ts`](https://github.com/flowr-analysis/flowr/tree/main/src/cli/repl/server/messages/message-hello.ts).

- [required] (object)
    - **type** [required] _The type of the hello message._ (string)
        Only allows: 'hello'
    - **id** [forbidden] _The id of the message is always undefined (as it is the initial message and not requested)._ (any)
    - **clientName** [required] _A unique name that is assigned to each client. It has no semantic meaning and is only used/useful for debugging._ (string)
    - **versions** [required] (object)
        - **flowr** [required] _The version of the flowr server running in semver format._ (string)
        - **r** [required] _The version of the underlying R shell running in semver format._ (string)
        - **engine** [required] _The parser backend that is used to parse the R code._ (string)

</details>

<hr>

</details>
	</li>

<li>
<a id="message-request-file-analysis"></a>
<b>Analysis</b> Message (<code>request-file-analysis</code>) 
<details>

<summary style="color:gray"> View Details. <i>The server builds the dataflow graph for a given input file (or a set of files).</i> </summary>

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Server

    
    Client->>+Server: request-file-analysis

    alt
        Server-->>Client: response-file-analysis
    else
        Server-->>Client: error
    end
    deactivate  Server
	
```

The request allows the server to analyze a file and prepare it for slicing.
The message can contain a `filetoken`, which is used to identify the file in later slice or query requests (if you do not add one, the request will not be stored and therefore, it is not available for subsequent requests).

> **Please note!**\
> If you want to send and process a lot of analysis requests, but do not want to slice them, please do not pass the `filetoken` field. This will save the server a lot of memory allocation.

Furthermore, the request must contain either a `content` field to directly pass the file's content or a `filepath` field which contains the path to the file (this path must be accessible for the server to be useful).
If you add the `id` field, the answer will use the same `id` so you can match requests and the corresponding answers.
See the implementation of the request-file-analysis message for more information.

You can drop one or more stored file tokens by adding the `invalidateToken` field (a single token or an array of tokens).
The server frees the corresponding analyses _after_ it has answered the request.

> **Tip!**\
> If you only want to drop tokens, you do not need a separate message: send a `request-file-analysis` that contains _just_ the `invalidateToken` field (and no `content` or `filepath`).
> Such a request behaves like an empty file analysis and the server replies with an empty `results` object.
> Because invalidation happens after the response, you may even pass the _current_ `filetoken` in `invalidateToken` to analyze a file once and have the server forget it right after you received the results.

<details>
<summary>Example of the <code>request-file-analysis</code> Message</summary>

_Note:_ even though we pretty-print these messages, they are sent as a single line, ending with a newline.

The following lists all messages that were sent and received in case you want to reproduce the scenario:

<ol>
<li> <code>hello</code> (response)
<details> 

<summary> Show Details </summary>

The first message is always a hello message.

```json
{"type":"hello","clientName":"client-0","versions":{"flowr":"2.17.23","r":"4.5.0","engine":"r-shell"}}
```

</details>
</li>

<li> <b><code>request-file-analysis</code> (request)</b>
<details open> 

<summary> Show Details </summary>

Let's suppose you simply want to analyze the following script:
 
```r
x <- 1
x + 1
```

 For this, you can send the following request:

```json
{"type":"request-file-analysis","id":"1","filetoken":"x","content":"x <- 1\nx + 1"}
```

</details>
</li>

<li> <code>response-file-analysis</code> (response)
<details> 

<summary> Show Details </summary>

The `results` field of the response effectively contains three keys of importance:

- `parse`: which contains 1:1 the parse result in CSV format that we received from the `RShell` (i.e., the AST produced by the parser of the R interpreter).
- `normalize`: which contains the normalized AST, including ids (see the `info` field and the [Normalized AST](https://github.com/flowr-analysis/flowr/wiki/Normalized-AST) wiki page).
- `dataflow`: especially important is the `graph` field which contains the dataflow graph as a set of root vertices (see the [Dataflow Graph](https://github.com/flowr-analysis/flowr/wiki/Dataflow-Graph) wiki page).
			
_As the code is pretty long, we inhibit pretty printing and syntax highlighting (JSON, hiding built-in):_

```text
{"type":"response-file-analysis","format":"json","id":"1","results":{"parse":{"files":[{"parsed":"[1,1,1,6,7,0,\"expr\",false,\"x <- 1\"],[1,1,1,1,1,3,\"SYMBOL\",true,\"x\"],[1,1,1,1,3,7,\"expr\",false,\"x\"],[1,3,1,4,2,7,\"LEFT_ASSIGN\",true,\"<-\"],[1,6,1,6,4,5,\"NUM_CONST\",true,\"1\"],[1,6,1,6,5,7,\"expr\",false,\"1\"],[2,1,2,5,16,0,\"expr\",false,\"x + 1\"],[2,1,2,1,10,12,\"SYMBOL\",true,\"x\"],[2,1,2,1,12,16,\"expr\",false,\"x\"],[2,3,2,3,11,16,\"'+'\",true,\"+\"],[2,5,2,5,13,14,\"NUM_CONST\",true,\"1\"],[2,5,2,5,14,16,\"expr\",false,\"1\"]","filePath":"/tmp/tmp-5315-bPIri2YVNNcF-.R"}],".meta":{}},"normalize":{"ast":{"type":"RProject","files":[{"root":{"type":"RExpressionList","children":[{"type":"RBinaryOp","location":[1,3,1,4],"lhs":{"type":"RSymbol","location":[1,1,1,1],"content":"x","lexeme":"x","info":{"fullRange":[1,1,1,1],"adToks":[],"id":0,"parent":2,"role":"bin-l","index":0,"nest":0,"file":"/tmp/tmp-5315-bPIri2YVNNcF-.R"}},"rhs":{"location":[1,6,1,6],"lexeme":"1","info":{"fullRange":[1,6,1,6],"adToks":[],"id":1,"parent":2,"role":"bin-r","index":1,"nest":0,"file":"/tmp/tmp-5315-bPIri2YVNNcF-.R"},"type":"RNumber","content":{"num":1,"complexNumber":false,"markedAsInt":false}},"operator":"<-","lexeme":"<-","info":{"fullRange":[1,1,1,6],"adToks":[],"id":2,"parent":6,"nest":0,"file":"/tmp/tmp-5315-bPIri2YVNNcF-.R","index":0,"role":"el-c"}},{"type":"RBinaryOp","location":[2,3,2,3],"lhs":{"type":"RSymbol","location":[2,1,2,1],"content":"x","lexeme":"x","info":{"fullRange":[2,1,2,1],"adToks":[],"id":3,"parent":5,"role":"bin-l","index":0,"nest":0,"file":"/tmp/tmp-5315-bPIri2YVNNcF-.R"}},"rhs":{"location":[2,5,2,5],"lexeme":"1","info":{"fullRange":[2,5,2,5],"adToks":[],"id":4,"parent":5,"role":"bin-r","index":1,"nest":0,"file":"/tmp/tmp-5315-bPIri2YVNNcF-.R"},"type":"RNumber","content":{"num":1,"complexNumber":false,"markedAsInt":false}},"operator":"+","lexeme":"+","info":{"fullRange":[2,1,2,5],"adToks":[],"id":5,"parent":6,"nest":0,"file":"/tmp/tmp-5315-bPIri2YVNNcF-.R","index":1,"role":"el-c"}}],"info":{"adToks":[],"id":6,"nest":0,"file":"/tmp/tmp-5315-bPIri2YVNNcF-.R","role":"root","index":0}},"filePath":"/tmp/tmp-5315-bPIri2YVNNcF-.R"}],"info":{"id":7}},".meta":{}},"dataflow":{"unknownReferences":[],"in":[{"nodeId":2,"name":"<-","type":2},{"nodeId":5,"name":"+","type":2}],"out":[{"nodeId":0,"name":"x","type":4,"definedAt":2,"value":[1]}],"environment":{"level":0,"current":{"id":1471,"parent":"<BuiltInEnvironment>","memory":[["x",[{"nodeId":0,"name":"x","type":4,"definedAt":2,"value":[1]}]],["#sink:output",[{"nodeId":5,"name":"#sink:output","type":4,"definedAt":5,"cds":[]}]]],"globalEnv":true}},"graph":{"rootVertices":[1,0,2,3,4,5],"vertexInformation":[[1,{"tag":"value","id":1}],[0,{"tag":"vdef","id":0,"source":[1]}],[2,{"tag":"fcall","id":2,"name":"<-","onlyBuiltin":true,"args":[{"nodeId":0,"type":32},{"nodeId":1,"type":32}],"origin":["builtin:assign"]}],[3,{"tag":"use","id":3}],[4,{"tag":"value","id":4}],[5,{"tag":"fcall","id":5,"name":"+","onlyBuiltin":true,"args":[{"nodeId":3,"type":32},{"nodeId":4,"type":32}],"origin":["builtin:d"]}]],"edgeInformation":[[2,[[1,{"types":65}],[0,{"types":72}],["built-in:<-",{"types":5}],[3,{"types":4096}]]],[1,[[0,{"types":4096}]]],[0,[[2,{"types":4098}],[1,{"types":2}]]],[5,[[3,{"types":65}],[4,{"types":65}],["built-in:+",{"types":5}]]],[3,[[0,{"types":1}],[4,{"types":4096}]]],[4,[[5,{"types":4096}]]]],"_unknownSideEffects":[],"_ambientAccess":[[5,{"reads":["#options","#sink"],"writes":["#sink:output"],"assumed":[],"local":[],"kills":[]}]]},"entryPoint":2,"cfgEntry":1,"exitPoints":[{"type":0,"nodeId":5}],"hooks":[],".meta":{}}}}
```

</details>
</li>
</ol>

The complete round-trip covers validating the messages as well as starting and stopping the internal mock server.

</details>

You receive an error if, for whatever reason, the analysis fails (e.g., the message or code you sent contained syntax errors).
It contains a human-readable description *why* the analysis failed (see the error message implementation for more details).

<details>
<summary>Example Error Message</summary>

_Note:_ even though we pretty-print these messages, they are sent as a single line, ending with a newline.

The following lists all messages that were sent and received in case you want to reproduce the scenario:

<ol>
<li> <code>hello</code> (response)
<details> 

<summary> Show Details </summary>

The first message is always a hello message.

```json
{"type":"hello","clientName":"client-0","versions":{"flowr":"2.17.23","r":"4.5.0","engine":"r-shell"}}
```

</details>
</li>

<li> <code>request-file-analysis</code> (request)
<details> 

<summary> Show Details </summary>

```json
{"type":"request-file-analysis","id":"1","filename":"sample.R","content":"x <-"}
```

</details>
</li>

<li> <b><code>error</code> (response)</b>
<details open> 

<summary> Show Details </summary>

```json
{"id":"1","type":"error","fatal":false,"reason":"Error while analyzing file sample.R: GuardError: unable to parse R code (see the log for more information) for request {\"request\":\"text\",\"content\":\"x <-\"}}\n Report a Bug: https://github.com/flowr-analysis/flowr/issues/new?body=%3C!%2D%2D%20Please%20describe%20your%20issue%20in%20more%20detail%20below!%20%2D%2D%3E%0A%0A%0A%3C!%2D%2D%20Automatically%20generated%20issue%20metadata%2C%20please%20do%20not%20edit%20or%20delete%20content%20below%20this%20line%20%2D%2D%3E%0A%2D%2D%2D%0A%0AflowR%20version%3A%202.17.23%0Anode%20version%3A%20v25.6.1%0Anode%20arch%3A%20x64%0Anode%20platform%3A%20linux%0Amessage%3A%20%60unable%20to%20parse%20R%20code%20%28see%20the%20log%20for%20more%20information%29%20for%20request%20%7B%22request%22%3A%22text%22%2C%22content%22%3A%22x%20%3C%2D%22%7D%7D%60%0Astack%20trace%3A%0A%60%60%60%0A%20%20%20%20at%20guard%20%28%3C%3E%2Fsrc%2Futil%2Fassert.ts%3A127%3A9%29%0A%20%20%20%20at%20guardRetrievedOutput%20%28%3C%3E%2Fsrc%2Fr%2Dbridge%2Fretriever.ts%3A137%3A7%29%0A%20%20%20%20at%20%3C%3E%2Fsrc%2Fr%2Dbridge%2Fretriever.ts%3A106%3A4%0A%20%20%20%20at%20processTicksAndRejections%20%28node%3Ainternal%2Fprocess%2Ftask_queues%3A104%3A5%29%0A%20%20%20%20at%20async%20Object.parseRequests%20%5Bas%20processor%5D%20%28%3C%3E%2Fsrc%2Fr%2Dbridge%2Fparser.ts%3A112%3A19%29%0A%20%20%20%20at%20async%20PipelineExecutor.nextStep%20%28%3C%3E%2Fsrc%2Fcore%2Fpipeline%2Dexecutor.ts%3A173%3A25%29%0A%20%20%20%20at%20async%20FlowrAnalyzerCache.stepTapeUntil%20%28%3C%3E%2Fsrc%2Fproject%2Fcache%2Fflowr%2Danalyzer%2Dcache.ts%3A133%3A4%29%0A%60%60%60%0A%0A%2D%2D%2D%0A%09"}
```

</details>
</li>
</ol>

The complete round-trip covers validating the messages as well as starting and stopping the internal mock server.

</details>

&nbsp;

<a id="analysis-include-cfg"></a>
**Including the Control Flow Graph**

The control flow graph is a view on the dataflow graph: the dataflow analysis records the control flow while it walks
the program, and the graph projects those edges on demand. The server can expose that structure as well (please create
a [new issue](https://github.com/flowr-analysis/flowr/issues/new/choose) for any bug you may encounter).
For this, the analysis request may add `cfg: true` to its list of options.

<details>
<summary>Requesting a Control Flow Graph</summary>

_Note:_ even though we pretty-print these messages, they are sent as a single line, ending with a newline.

The following lists all messages that were sent and received in case you want to reproduce the scenario:

<ol>
<li> <code>hello</code> (response)
<details> 

<summary> Show Details </summary>

The first message is always a hello message.

```json
{"type":"hello","clientName":"client-0","versions":{"flowr":"2.17.23","r":"4.5.0","engine":"r-shell"}}
```

</details>
</li>

<li> <b><code>request-file-analysis</code> (request)</b>
<details open> 

<summary> Show Details </summary>

```json
{"type":"request-file-analysis","id":"1","filetoken":"x","content":"if(unknown > 0) { x <- 2 } else { x <- 5 }\nfor(i in 1:x) { print(x); print(i) }","cfg":true}
```

</details>
</li>

<li> <code>response-file-analysis</code> (response)
<details> 

<summary> Show Details </summary>

The response looks basically the same as a response sent without the `cfg` flag. However, additionally it contains a `cfg` field. 
If you are interested in a visual representation of the control flow graph, see the 
[visualization with mermaid](https://mermaid.live/view#base64:eyJjb2RlIjoiZmxvd2NoYXJ0IFREXG4gICAgbjAoW1wiYFJTeW1ib2wgKDApXG4qKnVua25vd24qKmBcIl0pXG4gICAgbjEoW1wiYFJOdW1iZXIgKDEpXG4qKjAqKmBcIl0pXG4gICAgbjIoW1wiYFJCaW5hcnlPcCAoMilcbioqdW5rbm93biAjNjI7IDAqKmBcIl0pXG4gICAgbjYoW1wiYFJOdW1iZXIgKDYpXG4qKjIqKmBcIl0pXG4gICAgbjUoW1wiYFJTeW1ib2wgKDUpXG4qKngqKmBcIl0pXG4gICAgbjdbXCJgUkJpbmFyeU9wICg3KVxuKip4ICM2MDsjNDU7IDIqKmBcIl1cbiAgICBuOChbXCJgUkV4cHJlc3Npb25MaXN0ICg4KWBcIl0pXG4gICAgbjEyKFtcImBSTnVtYmVyICgxMilcbioqNSoqYFwiXSlcbiAgICBuMTEoW1wiYFJTeW1ib2wgKDExKVxuKip4KipgXCJdKVxuICAgIG4xM1tcImBSQmluYXJ5T3AgKDEzKVxuKip4ICM2MDsjNDU7IDUqKmBcIl1cbiAgICBuMTQoW1wiYFJFeHByZXNzaW9uTGlzdCAoMTQpYFwiXSlcbiAgICBuMTVbXCJgUklmVGhlbkVsc2UgKDE1KVxuKippZih1bmtub3duICM2MjsgMCkgIzEyMzsgeCAjNjA7IzQ1OyAyICMxMjU7IGVsc2UgIzEyMzsgeCAjNjA7IzQ1OyA1ICMxMjU7KipgXCJdXG4gICAgbjE2KFtcImBSU3ltYm9sICgxNilcbioqaSoqYFwiXSlcbiAgICBuMTcoW1wiYFJOdW1iZXIgKDE3KVxuKioxKipgXCJdKVxuICAgIG4xOChbXCJgUlN5bWJvbCAoMTgpXG4qKngqKmBcIl0pXG4gICAgbjE5KFtcImBSQmluYXJ5T3AgKDE5KVxuKioxIzU4O3gqKmBcIl0pXG4gICAgbjIzKFtcImBSU3ltYm9sICgyMylcbioqeCoqYFwiXSlcbiAgICBuMjVbXCJgUkZ1bmN0aW9uQ2FsbCAoMjUpXG4qKnByaW50KHgpKipgXCJdXG4gICAgbjI3KFtcImBSU3ltYm9sICgyNylcbioqaSoqYFwiXSlcbiAgICBuMjlbXCJgUkZ1bmN0aW9uQ2FsbCAoMjkpXG4qKnByaW50KGkpKipgXCJdXG4gICAgbjMwKFtcImBSRXhwcmVzc2lvbkxpc3QgKDMwKWBcIl0pXG4gICAgbjMxW1wiYFJGb3JMb29wICgzMSlcbioqZm9yKGkgaW4gMSM1ODt4KSAjMTIzOyBwcmludCh4KTsgcHJpbnQoaSkgIzEyNTsqKmBcIl1cbiAgICBuMiAtLi0+fFwiYnJhbmNoIG9uIHVua25vd24gIzYyOyAwICgyKSBpZiBUXCJ8IG42XG4gICAgbjIgLS4tPnxcImJyYW5jaCBvbiB1bmtub3duICM2MjsgMCAoMikgaWYgRlwifCBuMTJcbiAgICBuMCAtLT58XCJmbG93cyB0b1wifCBuMVxuICAgIG4xIC0tPnxcImZsb3dzIHRvXCJ8IG4yXG4gICAgbjcgLS0+fFwiZmxvd3MgdG9cInwgbjhcbiAgICBuNiAtLT58XCJmbG93cyB0b1wifCBuNVxuICAgIG41IC0tPnxcImZsb3dzIHRvXCJ8IG43XG4gICAgbjggLS0+fFwiZmxvd3MgdG9cInwgbjE1XG4gICAgbjE1IC0tPnxcImZsb3dzIHRvXCJ8IG4xN1xuICAgIG4xMyAtLT58XCJmbG93cyB0b1wifCBuMTRcbiAgICBuMTIgLS0+fFwiZmxvd3MgdG9cInwgbjExXG4gICAgbjExIC0tPnxcImZsb3dzIHRvXCJ8IG4xM1xuICAgIG4xNCAtLT58XCJmbG93cyB0b1wifCBuMTVcbiAgICBuMTkgLS0+fFwiZmxvd3MgdG9cInwgbjE2XG4gICAgbjE4IC0tPnxcImZsb3dzIHRvXCJ8IG4xOVxuICAgIG4xNyAtLT58XCJmbG93cyB0b1wifCBuMThcbiAgICBuMjUgLS0+fFwiZmxvd3MgdG9cInwgbjI3XG4gICAgbjIzIC0tPnxcImZsb3dzIHRvXCJ8IG4yNVxuICAgIG4yOSAtLT58XCJmbG93cyB0b1wifCBuMzBcbiAgICBuMjcgLS0+fFwiZmxvd3MgdG9cInwgbjI5XG4gICAgbjMwIC0tPnxcImZsb3dzIHRvXCJ8IG4xNlxuICAgIG4xNiAtLi0+fFwiYnJhbmNoIG9uIGkgKDE2KSBpZiBGXCJ8IG4zMVxuICAgIG4xNiAtLi0+fFwiYnJhbmNoIG9uIGkgKDE2KSBpZiBUXCJ8IG4yM1xuICAgIHN0eWxlIG4wIHN0cm9rZTpjeWFuLHN0cm9rZS13aWR0aDo2LjVweDsgICAgc3R5bGUgbjMxIHN0cm9rZTpncmVlbixzdHJva2Utd2lkdGg6Ni41cHg7IiwibWVybWFpZCI6IntcImF1dG9TeW5jXCI6dHJ1ZX0ifQ==).
			
_As the code is pretty long, we inhibit pretty printing and syntax highlighting (JSON, hiding built-in):_

```text
{"type":"response-file-analysis","format":"json","id":"1","cfg":{"graph":{"roots":[0,1,2,6,5,7,8,12,11,13,14,15,16,17,18,19,23,25,27,29,30,31],"vtxInfos":[[0,[2,0]],[1,[2,1]],[2,[2,2]],[6,[2,6]],[5,[2,5]],[7,[1,7]],[8,[2,8]],[12,[2,12]],[11,[2,11]],[13,[1,13]],[14,[2,14]],[15,[1,15]],[16,[2,16]],[17,[2,17]],[18,[2,18]],[19,[2,19]],[23,[2,23]],[25,[1,25]],[27,[2,27]],[29,[1,29]],[30,[2,30]],[31,[1,31]]],"bbChildren":[],"edgeInfos":[[2,[[6,{"id":15,"when":true}],[12,{"id":15,"when":false}]]],[0,[[1,0]]],[1,[[2,0]]],[7,[[8,0]]],[6,[[5,0]]],[5,[[7,0]]],[8,[[15,0]]],[15,[[17,0]]],[13,[[14,0]]],[12,[[11,0]]],[11,[[13,0]]],[14,[[15,0]]],[19,[[16,0]]],[18,[[19,0]]],[17,[[18,0]]],[25,[[27,0]]],[23,[[25,0]]],[29,[[30,0]]],[27,[[29,0]]],[30,[[16,0]]],[16,[[31,{"id":31,"when":false}],[23,{"id":31,"when":true}]]]],"mayHaveBasicBlocks":false},"entryPoints":[0],"exitPoints":[31],"returns":[],"breaks":[],"nexts":[]},"results":{"parse":{"files":[{"parsed":"[1,1,1,42,38,0,\"expr\",false,\"if(unknown > 0) { x <- 2 } else { x <- 5 }\"],[1,1,1,2,1,38,\"IF\",true,\"if\"],[1,3,1,3,2,38,\"'('\",true,\"(\"],[1,4,1,14,9,38,\"expr\",false,\"unknown > 0\"],[1,4,1,10,3,5,\"SYMBOL\",true,\"unknown\"],[1,4,1,10,5,9,\"expr\",false,\"unknown\"],[1,12,1,12,4,9,\"GT\",true,\">\"],[1,14,1,14,6,7,\"NUM_CONST\",true,\"0\"],[1,14,1,14,7,9,\"expr\",false,\"0\"],[1,15,1,15,8,38,\"')'\",true,\")\"],[1,17,1,26,22,38,\"expr\",false,\"{ x <- 2 }\"],[1,17,1,17,12,22,\"'{'\",true,\"{\"],[1,19,1,24,19,22,\"expr\",false,\"x <- 2\"],[1,19,1,19,13,15,\"SYMBOL\",true,\"x\"],[1,19,1,19,15,19,\"expr\",false,\"x\"],[1,21,1,22,14,19,\"LEFT_ASSIGN\",true,\"<-\"],[1,24,1,24,16,17,\"NUM_CONST\",true,\"2\"],[1,24,1,24,17,19,\"expr\",false,\"2\"],[1,26,1,26,18,22,\"'}'\",true,\"}\"],[1,28,1,31,23,38,\"ELSE\",true,\"else\"],[1,33,1,42,35,38,\"expr\",false,\"{ x <- 5 }\"],[1,33,1,33,25,35,\"'{'\",true,\"{\"],[1,35,1,40,32,35,\"expr\",false,\"x <- 5\"],[1,35,1,35,26,28,\"SYMBOL\",true,\"x\"],[1,35,1,35,28,32,\"expr\",false,\"x\"],[1,37,1,38,27,32,\"LEFT_ASSIGN\",true,\"<-\"],[1,40,1,40,29,30,\"NUM_CONST\",true,\"5\"],[1,40,1,40,30,32,\"expr\",false,\"5\"],[1,42,1,42,31,35,\"'}'\",true,\"}\"],[2,1,2,36,84,0,\"expr\",false,\"for(i in 1:x) { print(x); print(i) }\"],[2,1,2,3,41,84,\"FOR\",true,\"for\"],[2,4,2,13,53,84,\"forcond\",false,\"(i in 1:x)\"],[2,4,2,4,42,53,\"'('\",true,\"(\"],[2,5,2,5,43,53,\"SYMBOL\",true,\"i\"],[2,7,2,8,44,53,\"IN\",true,\"in\"],[2,10,2,12,51,53,\"expr\",false,\"1:x\"],[2,10,2,10,45,46,\"NUM_CONST\",true,\"1\"],[2,10,2,10,46,51,\"expr\",false,\"1\"],[2,11,2,11,47,51,\"':'\",true,\":\"],[2,12,2,12,48,50,\"SYMBOL\",true,\"x\"],[2,12,2,12,50,51,\"expr\",false,\"x\"],[2,13,2,13,49,53,\"')'\",true,\")\"],[2,15,2,36,81,84,\"expr\",false,\"{ print(x); print(i) }\"],[2,15,2,15,54,81,\"'{'\",true,\"{\"],[2,17,2,24,64,81,\"expr\",false,\"print(x)\"],[2,17,2,21,55,57,\"SYMBOL_FUNCTION_CALL\",true,\"print\"],[2,17,2,21,57,64,\"expr\",false,\"print\"],[2,22,2,22,56,64,\"'('\",true,\"(\"],[2,23,2,23,58,60,\"SYMBOL\",true,\"x\"],[2,23,2,23,60,64,\"expr\",false,\"x\"],[2,24,2,24,59,64,\"')'\",true,\")\"],[2,25,2,25,65,81,\"';'\",true,\";\"],[2,27,2,34,77,81,\"expr\",false,\"print(i)\"],[2,27,2,31,68,70,\"SYMBOL_FUNCTION_CALL\",true,\"print\"],[2,27,2,31,70,77,\"expr\",false,\"print\"],[2,32,2,32,69,77,\"'('\",true,\"(\"],[2,33,2,33,71,73,\"SYMBOL\",true,\"i\"],[2,33,2,33,73,77,\"expr\",false,\"i\"],[2,34,2,34,72,77,\"')'\",true,\")\"],[2,36,2,36,78,81,\"'}'\",true,\"}\"]","filePath":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}],".meta":{}},"normalize":{"ast":{"type":"RProject","files":[{"root":{"type":"RExpressionList","children":[{"type":"RIfThenElse","condition":{"type":"RBinaryOp","location":[1,12,1,12],"lhs":{"type":"RSymbol","location":[1,4,1,10],"content":"unknown","lexeme":"unknown","info":{"fullRange":[1,4,1,10],"adToks":[],"id":0,"parent":2,"role":"bin-l","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}},"rhs":{"location":[1,14,1,14],"lexeme":"0","info":{"fullRange":[1,14,1,14],"adToks":[],"id":1,"parent":2,"role":"bin-r","index":1,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"},"type":"RNumber","content":{"num":0,"complexNumber":false,"markedAsInt":false}},"operator":">","lexeme":">","info":{"fullRange":[1,4,1,14],"adToks":[],"id":2,"parent":15,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","role":"if-c"}},"then":{"type":"RExpressionList","children":[{"type":"RBinaryOp","location":[1,21,1,22],"lhs":{"type":"RSymbol","location":[1,19,1,19],"content":"x","lexeme":"x","info":{"fullRange":[1,19,1,19],"adToks":[],"id":5,"parent":7,"role":"bin-l","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}},"rhs":{"location":[1,24,1,24],"lexeme":"2","info":{"fullRange":[1,24,1,24],"adToks":[],"id":6,"parent":7,"role":"bin-r","index":1,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"},"type":"RNumber","content":{"num":2,"complexNumber":false,"markedAsInt":false}},"operator":"<-","lexeme":"<-","info":{"fullRange":[1,19,1,24],"adToks":[],"id":7,"parent":8,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","index":0,"role":"el-c"}}],"grouping":[{"type":"RSymbol","location":[1,17,1,17],"content":"{","lexeme":"{","info":{"fullRange":[1,17,1,26],"adToks":[],"id":3,"parent":8,"role":"el-g","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}},{"type":"RSymbol","location":[1,26,1,26],"content":"}","lexeme":"}","info":{"fullRange":[1,17,1,26],"adToks":[],"id":4,"parent":8,"role":"el-g","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}}],"info":{"adToks":[],"id":8,"parent":15,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","index":1,"role":"if-then"}},"location":[1,1,1,2],"lexeme":"if","info":{"fullRange":[1,1,1,42],"adToks":[],"id":15,"parent":32,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","index":0,"role":"el-c"},"otherwise":{"type":"RExpressionList","children":[{"type":"RBinaryOp","location":[1,37,1,38],"lhs":{"type":"RSymbol","location":[1,35,1,35],"content":"x","lexeme":"x","info":{"fullRange":[1,35,1,35],"adToks":[],"id":11,"parent":13,"role":"bin-l","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}},"rhs":{"location":[1,40,1,40],"lexeme":"5","info":{"fullRange":[1,40,1,40],"adToks":[],"id":12,"parent":13,"role":"bin-r","index":1,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"},"type":"RNumber","content":{"num":5,"complexNumber":false,"markedAsInt":false}},"operator":"<-","lexeme":"<-","info":{"fullRange":[1,35,1,40],"adToks":[],"id":13,"parent":14,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","index":0,"role":"el-c"}}],"grouping":[{"type":"RSymbol","location":[1,33,1,33],"content":"{","lexeme":"{","info":{"fullRange":[1,33,1,42],"adToks":[],"id":9,"parent":14,"role":"el-g","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}},{"type":"RSymbol","location":[1,42,1,42],"content":"}","lexeme":"}","info":{"fullRange":[1,33,1,42],"adToks":[],"id":10,"parent":14,"role":"el-g","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}}],"info":{"adToks":[],"id":14,"parent":15,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","index":2,"role":"if-other"}}},{"type":"RForLoop","variable":{"type":"RSymbol","location":[2,5,2,5],"content":"i","lexeme":"i","info":{"adToks":[],"id":16,"parent":31,"role":"for-var","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}},"vector":{"type":"RBinaryOp","location":[2,11,2,11],"lhs":{"location":[2,10,2,10],"lexeme":"1","info":{"fullRange":[2,10,2,10],"adToks":[],"id":17,"parent":19,"role":"bin-l","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"},"type":"RNumber","content":{"num":1,"complexNumber":false,"markedAsInt":false}},"rhs":{"type":"RSymbol","location":[2,12,2,12],"content":"x","lexeme":"x","info":{"fullRange":[2,12,2,12],"adToks":[],"id":18,"parent":19,"role":"bin-r","index":1,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}},"operator":":","lexeme":":","info":{"fullRange":[2,10,2,12],"adToks":[],"id":19,"parent":31,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","index":1,"role":"for-vec"}},"body":{"type":"RExpressionList","children":[{"type":"RFunctionCall","named":true,"location":[2,17,2,21],"lexeme":"print","functionName":{"type":"RSymbol","location":[2,17,2,21],"content":"print","lexeme":"print","info":{"fullRange":[2,17,2,24],"adToks":[],"id":22,"parent":25,"role":"call-name","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}},"arguments":[{"type":"RArgument","location":[2,23,2,23],"lexeme":"x","value":{"type":"RSymbol","location":[2,23,2,23],"content":"x","lexeme":"x","info":{"fullRange":[2,23,2,23],"adToks":[],"id":23,"parent":24,"role":"arg-v","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}},"info":{"fullRange":[2,23,2,23],"adToks":[],"id":24,"parent":25,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","index":1,"role":"call-arg"}}],"info":{"fullRange":[2,17,2,24],"adToks":[],"id":25,"parent":30,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","index":0,"role":"el-c"}},{"type":"RFunctionCall","named":true,"location":[2,27,2,31],"lexeme":"print","functionName":{"type":"RSymbol","location":[2,27,2,31],"content":"print","lexeme":"print","info":{"fullRange":[2,27,2,34],"adToks":[],"id":26,"parent":29,"role":"call-name","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}},"arguments":[{"type":"RArgument","location":[2,33,2,33],"lexeme":"i","value":{"type":"RSymbol","location":[2,33,2,33],"content":"i","lexeme":"i","info":{"fullRange":[2,33,2,33],"adToks":[],"id":27,"parent":28,"role":"arg-v","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}},"info":{"fullRange":[2,33,2,33],"adToks":[],"id":28,"parent":29,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","index":1,"role":"call-arg"}}],"info":{"fullRange":[2,27,2,34],"adToks":[],"id":29,"parent":30,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","index":1,"role":"el-c"}}],"grouping":[{"type":"RSymbol","location":[2,15,2,15],"content":"{","lexeme":"{","info":{"fullRange":[2,15,2,36],"adToks":[],"id":20,"parent":30,"role":"el-g","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}},{"type":"RSymbol","location":[2,36,2,36],"content":"}","lexeme":"}","info":{"fullRange":[2,15,2,36],"adToks":[],"id":21,"parent":30,"role":"el-g","index":0,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}}],"info":{"adToks":[],"id":30,"parent":31,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","index":2,"role":"for-b"}},"lexeme":"for","info":{"fullRange":[2,1,2,36],"adToks":[],"id":31,"parent":32,"nest":1,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","index":1,"role":"el-c"},"location":[2,1,2,3]}],"info":{"adToks":[],"id":32,"nest":0,"file":"/tmp/tmp-5315-rUDaTWEXRmXR-.R","role":"root","index":0}},"filePath":"/tmp/tmp-5315-rUDaTWEXRmXR-.R"}],"info":{"id":33}},".meta":{}},"dataflow":{"unknownReferences":[],"in":[{"nodeId":15,"name":"if","type":2},{"nodeId":0,"name":"unknown","type":1024},{"nodeId":2,"name":">","type":2},{"nodeId":7,"name":"<-","cds":[{"id":15,"when":true}],"type":2},{"nodeId":8,"name":"{","cds":[{"id":15,"when":true}],"type":2},{"nodeId":13,"name":"<-","cds":[{"id":15,"when":false}],"type":2},{"nodeId":14,"name":"{","cds":[{"id":15,"when":false}],"type":2},{"nodeId":31,"name":"for","type":2},{"nodeId":19,"name":":","type":2},{"nodeId":25,"name":"print","type":2},{"nodeId":29,"name":"print","type":2}],"out":[{"nodeId":5,"name":"x","type":4,"definedAt":7,"cds":[{"id":15,"when":true}],"value":[6]},{"nodeId":11,"name":"x","type":4,"definedAt":13,"cds":[{"id":15,"when":false}],"value":[12]},{"nodeId":16,"name":"i","type":1}],"environment":{"level":0,"current":{"id":1501,"parent":"<BuiltInEnvironment>","memory":[["x",[{"nodeId":5,"name":"x","type":4,"definedAt":7,"cds":[{"id":15,"when":true}],"value":[6]},{"nodeId":11,"name":"x","type":4,"definedAt":13,"cds":[{"id":15,"when":false}],"value":[12]}]],["#sink:output",[{"nodeId":15,"name":"#sink:output","type":4,"definedAt":15,"cds":[]},{"nodeId":25,"name":"#sink:output","type":4,"definedAt":25,"cds":[]},{"nodeId":29,"name":"#sink:output","type":4,"definedAt":29,"cds":[]}]],["i",[{"nodeId":16,"name":"i","type":1,"definedAt":31,"value":[19],"iterated":true}]]],"globalEnv":true}},"graph":{"rootVertices":[0,1,2,6,5,7,8,12,11,13,14,15,16,17,18,19,23,25,27,29,30,31],"vertexInformation":[[0,{"tag":"use","id":0}],[1,{"tag":"value","id":1}],[2,{"tag":"fcall","id":2,"name":">","onlyBuiltin":true,"args":[{"nodeId":0,"type":32},{"nodeId":1,"type":32}],"origin":["builtin:d"]}],[6,{"tag":"value","id":6}],[5,{"tag":"vdef","id":5,"cds":[{"id":15,"when":true}],"source":[6]}],[7,{"tag":"fcall","id":7,"name":"<-","onlyBuiltin":true,"cds":[{"id":15,"when":true}],"args":[{"nodeId":5,"type":32},{"nodeId":6,"type":32}],"origin":["builtin:assign"]}],[8,{"tag":"fcall","id":8,"name":"{","onlyBuiltin":true,"cds":[{"id":15,"when":true}],"args":[{"nodeId":7,"type":32}],"origin":["builtin:el"]}],[12,{"tag":"value","id":12}],[11,{"tag":"vdef","id":11,"cds":[{"id":15,"when":false}],"source":[12]}],[13,{"tag":"fcall","id":13,"name":"<-","onlyBuiltin":true,"cds":[{"id":15,"when":false}],"args":[{"nodeId":11,"type":32},{"nodeId":12,"type":32}],"origin":["builtin:assign"]}],[14,{"tag":"fcall","id":14,"name":"{","onlyBuiltin":true,"cds":[{"id":15,"when":false}],"args":[{"nodeId":13,"type":32}],"origin":["builtin:el"]}],[15,{"tag":"fcall","id":15,"name":"if","onlyBuiltin":true,"args":[{"nodeId":2,"type":32},{"nodeId":8,"type":32},{"nodeId":14,"type":32}],"origin":["builtin:ite"]}],[16,{"tag":"vdef","id":16,"source":[19]}],[17,{"tag":"value","id":17}],[18,{"tag":"use","id":18}],[19,{"tag":"fcall","id":19,"name":":","onlyBuiltin":true,"args":[{"nodeId":17,"type":32},{"nodeId":18,"type":32}],"origin":["builtin:d"]}],[23,{"tag":"use","id":23,"cds":[{"id":31,"when":true}]}],[25,{"tag":"fcall","id":25,"name":"print","onlyBuiltin":true,"cds":[{"id":31,"when":true}],"args":[{"nodeId":23,"type":32}],"origin":["builtin:d"]}],[27,{"tag":"use","id":27,"cds":[{"id":31,"when":true}]}],[29,{"tag":"fcall","id":29,"name":"print","onlyBuiltin":true,"cds":[{"id":31,"when":true}],"args":[{"nodeId":27,"type":32}],"origin":["builtin:d"]}],[30,{"tag":"fcall","id":30,"name":"{","onlyBuiltin":true,"cds":[{"id":31,"when":true}],"args":[{"nodeId":25,"type":32},{"nodeId":29,"type":32}],"origin":["builtin:el"]}],[31,{"tag":"fcall","id":31,"name":"for","onlyBuiltin":true,"args":[{"nodeId":16,"type":32},{"nodeId":19,"type":32},{"nodeId":30,"type":32}],"origin":["builtin:fl"]}]],"edgeInformation":[[2,[[0,{"types":65}],[1,{"types":65}],[6,{"types":8192,"cd":{"id":15,"when":true}}],[12,{"types":8192,"cd":{"id":15,"when":false}}],["built-in:>",{"types":5}]]],[0,[[1,{"types":4096}]]],[1,[[2,{"types":4096}]]],[7,[[6,{"types":65}],[5,{"types":72}],["built-in:<-",{"types":5}],[8,{"types":4096}]]],[6,[[5,{"types":4096}]]],[5,[[7,{"types":4098}],[6,{"types":2}]]],[8,[[7,{"types":72}],["built-in:{",{"types":5}],[15,{"types":4096}]]],[15,[[8,{"types":72}],[14,{"types":72}],[2,{"types":65}],["built-in:if",{"types":5}],[17,{"types":4096}]]],[13,[[12,{"types":65}],[11,{"types":72}],["built-in:<-",{"types":5}],[14,{"types":4096}]]],[12,[[11,{"types":4096}]]],[11,[[13,{"types":4098}],[12,{"types":2}]]],[14,[[13,{"types":72}],["built-in:{",{"types":5}],[15,{"types":4096}]]],[19,[[17,{"types":65}],[18,{"types":65}],[16,{"types":4096}],["built-in::",{"types":5}]]],[18,[[5,{"types":1}],[11,{"types":1}],[19,{"types":4096}]]],[17,[[18,{"types":4096}]]],[25,[[23,{"types":73}],["built-in:print",{"types":5}],[27,{"types":4096}]]],[23,[[5,{"types":1}],[11,{"types":1}],[25,{"types":4096}]]],[29,[[27,{"types":73}],["built-in:print",{"types":5}],[30,{"types":4096}]]],[27,[[16,{"types":1}],[29,{"types":4096}]]],[30,[[25,{"types":64}],[29,{"types":72}],["built-in:{",{"types":5}],[16,{"types":4096}]]],[16,[[19,{"types":2}],[31,{"types":8194,"cd":{"id":31,"when":false}}],[23,{"types":8192,"cd":{"id":31,"when":true}}]]],[31,[[16,{"types":64}],[19,{"types":65}],[30,{"types":320}],["built-in:for",{"types":5}]]]],"_unknownSideEffects":[],"_ambientAccess":[[15,{"reads":["#options","#sink"],"writes":["#sink:output"],"assumed":[],"local":[],"kills":[]}],[25,{"reads":["#option:digits","#option:width","#option:max.print","#option:digits.secs","#option:useFancyQuotes","#option:scipen","#option:OutDec","#option:*","#sink"],"writes":["#sink:output"],"assumed":[],"local":[],"kills":[]}],[29,{"reads":["#options","#sink"],"writes":["#sink:output"],"assumed":[],"local":[],"kills":[]}]]},"entryPoint":15,"cfgEntry":0,"exitPoints":[{"type":0,"nodeId":31}],"hooks":[],".meta":{}}}}
```

</details>
</li>
</ol>

The complete round-trip covers validating the messages as well as starting and stopping the internal mock server.

</details>

&nbsp;

<a id="analysis-format-n-quads"></a>
**Retrieve the Output as RDF N-Quads**

The default response is formatted as JSON.
However, by specifying `format: "n-quads"`, you can retrieve the individual results (e.g., the [Normalized AST](https://github.com/flowr-analysis/flowr/wiki/Normalized-AST)),
as [RDF N-Quads](https://www.w3.org/TR/n-quads/).
This works with and without the control flow graph as described [above](#analysis-include-cfg).

<details>
<summary>Requesting RDF N-Quads</summary>

_Note:_ even though we pretty-print these messages, they are sent as a single line, ending with a newline.

The following lists all messages that were sent and received in case you want to reproduce the scenario:

<ol>
<li> <code>hello</code> (response)
<details> 

<summary> Show Details </summary>

The first message is always a hello message.

```json
{"type":"hello","clientName":"client-0","versions":{"flowr":"2.17.23","r":"4.5.0","engine":"r-shell"}}
```

</details>
</li>

<li> <b><code>request-file-analysis</code> (request)</b>
<details open> 

<summary> Show Details </summary>

```json
{"type":"request-file-analysis","id":"1","filetoken":"x","content":"x <- 1\nx + 1","format":"n-quads","cfg":true}
```

</details>
</li>

<li> <code>response-file-analysis</code> (response)
<details> 

<summary> Show Details </summary>

The base message format is still JSON, only the individual results get converted.
While the context is derived from the `filename`, we currently offer no way to customize other parts of the quads 
(please open a [new issue](https://github.com/flowr-analysis/flowr/issues/new/choose) if you require this).

_As the code is pretty long, we inhibit pretty printing and syntax highlighting (JSON, hiding built-in):_

```text
{"type":"response-file-analysis","format":"n-quads","id":"1","cfg":"<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/rootIds> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/rootIds> \"0\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/rootIds> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/rootIds> \"3\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/rootIds> \"4\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/rootIds> \"5\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/vertices> <https://uni-ulm.de/r-ast/unknown/1> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/2> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/id> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/vertices> <https://uni-ulm.de/r-ast/unknown/2> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/2> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/3> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/2> <https://uni-ulm.de/r-ast/id> \"0\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/vertices> <https://uni-ulm.de/r-ast/unknown/3> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/3> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/4> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/3> <https://uni-ulm.de/r-ast/id> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/vertices> <https://uni-ulm.de/r-ast/unknown/4> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/4> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/5> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/4> <https://uni-ulm.de/r-ast/id> \"3\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/vertices> <https://uni-ulm.de/r-ast/unknown/5> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/5> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/6> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/5> <https://uni-ulm.de/r-ast/id> \"4\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/vertices> <https://uni-ulm.de/r-ast/unknown/6> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/6> <https://uni-ulm.de/r-ast/id> \"5\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/edges> <https://uni-ulm.de/r-ast/unknown/7> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/7> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/8> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/7> <https://uni-ulm.de/r-ast/from> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/7> <https://uni-ulm.de/r-ast/to> \"3\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/7> <https://uni-ulm.de/r-ast/type> \"0\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/edges> <https://uni-ulm.de/r-ast/unknown/8> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/9> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/from> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/to> \"0\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/type> \"0\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/edges> <https://uni-ulm.de/r-ast/unknown/9> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/9> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/10> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/9> <https://uni-ulm.de/r-ast/from> \"0\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/9> <https://uni-ulm.de/r-ast/to> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/9> <https://uni-ulm.de/r-ast/type> \"0\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/edges> <https://uni-ulm.de/r-ast/unknown/10> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/10> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/11> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/10> <https://uni-ulm.de/r-ast/from> \"3\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/10> <https://uni-ulm.de/r-ast/to> \"4\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/10> <https://uni-ulm.de/r-ast/type> \"0\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/edges> <https://uni-ulm.de/r-ast/unknown/11> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/11> <https://uni-ulm.de/r-ast/from> \"4\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/11> <https://uni-ulm.de/r-ast/to> \"5\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/11> <https://uni-ulm.de/r-ast/type> \"0\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/entryPoints> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/exitPoints> \"5\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n","results":{"parse":"<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/token> \"exprlist\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/text> \"\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/id> \"0\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/parent> \"0\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/line1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/col1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/line2> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/col2> \"5\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/children> <https://uni-ulm.de/r-ast/unknown/1> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/2> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/line1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/col1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/line2> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/col2> \"6\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/id> \"7\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/parent> \"0\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/token> \"expr\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/terminal> \"false\"^^<http://www.w3.org/2001/XMLSchema#boolean> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/text> \"x <- 1\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/children> <https://uni-ulm.de/r-ast/unknown/3> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/3> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/4> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/3> <https://uni-ulm.de/r-ast/line1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/3> <https://uni-ulm.de/r-ast/col1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/3> <https://uni-ulm.de/r-ast/line2> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/3> <https://uni-ulm.de/r-ast/col2> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/3> <https://uni-ulm.de/r-ast/id> \"3\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/3> <https://uni-ulm.de/r-ast/parent> \"7\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/3> <https://uni-ulm.de/r-ast/token> \"expr\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/3> <https://uni-ulm.de/r-ast/terminal> \"false\"^^<http://www.w3.org/2001/XMLSchema#boolean> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/3> <https://uni-ulm.de/r-ast/text> \"x\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/3> <https://uni-ulm.de/r-ast/children> <https://uni-ulm.de/r-ast/unknown/5> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/5> <https://uni-ulm.de/r-ast/line1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/5> <https://uni-ulm.de/r-ast/col1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/5> <https://uni-ulm.de/r-ast/line2> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/5> <https://uni-ulm.de/r-ast/col2> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/5> <https://uni-ulm.de/r-ast/id> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/5> <https://uni-ulm.de/r-ast/parent> \"3\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/5> <https://uni-ulm.de/r-ast/token> \"SYMBOL\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/5> <https://uni-ulm.de/r-ast/terminal> \"true\"^^<http://www.w3.org/2001/XMLSchema#boolean> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/5> <https://uni-ulm.de/r-ast/text> \"x\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/children> <https://uni-ulm.de/r-ast/unknown/4> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/4> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/6> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/4> <https://uni-ulm.de/r-ast/line1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/4> <https://uni-ulm.de/r-ast/col1> \"3\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/4> <https://uni-ulm.de/r-ast/line2> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/4> <https://uni-ulm.de/r-ast/col2> \"4\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/4> <https://uni-ulm.de/r-ast/id> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/4> <https://uni-ulm.de/r-ast/parent> \"7\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/4> <https://uni-ulm.de/r-ast/token> \"LEFT_ASSIGN\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/4> <https://uni-ulm.de/r-ast/terminal> \"true\"^^<http://www.w3.org/2001/XMLSchema#boolean> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/4> <https://uni-ulm.de/r-ast/text> \"<-\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/1> <https://uni-ulm.de/r-ast/children> <https://uni-ulm.de/r-ast/unknown/6> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/6> <https://uni-ulm.de/r-ast/line1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/6> <https://uni-ulm.de/r-ast/col1> \"6\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/6> <https://uni-ulm.de/r-ast/line2> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/6> <https://uni-ulm.de/r-ast/col2> \"6\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/6> <https://uni-ulm.de/r-ast/id> \"5\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/6> <https://uni-ulm.de/r-ast/parent> \"7\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/6> <https://uni-ulm.de/r-ast/token> \"expr\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/6> <https://uni-ulm.de/r-ast/terminal> \"false\"^^<http://www.w3.org/2001/XMLSchema#boolean> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/6> <https://uni-ulm.de/r-ast/text> \"1\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/6> <https://uni-ulm.de/r-ast/children> <https://uni-ulm.de/r-ast/unknown/7> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/7> <https://uni-ulm.de/r-ast/line1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/7> <https://uni-ulm.de/r-ast/col1> \"6\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/7> <https://uni-ulm.de/r-ast/line2> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/7> <https://uni-ulm.de/r-ast/col2> \"6\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/7> <https://uni-ulm.de/r-ast/id> \"4\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/7> <https://uni-ulm.de/r-ast/parent> \"5\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/7> <https://uni-ulm.de/r-ast/token> \"NUM_CONST\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/7> <https://uni-ulm.de/r-ast/terminal> \"true\"^^<http://www.w3.org/2001/XMLSchema#boolean> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/7> <https://uni-ulm.de/r-ast/text> \"1\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/0> <https://uni-ulm.de/r-ast/children> <https://uni-ulm.de/r-ast/unknown/2> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/2> <https://uni-ulm.de/r-ast/line1> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/2> <https://uni-ulm.de/r-ast/col1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/2> <https://uni-ulm.de/r-ast/line2> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/2> <https://uni-ulm.de/r-ast/col2> \"5\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/2> <https://uni-ulm.de/r-ast/id> \"16\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/2> <https://uni-ulm.de/r-ast/parent> \"0\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/2> <https://uni-ulm.de/r-ast/token> \"expr\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/2> <https://uni-ulm.de/r-ast/terminal> \"false\"^^<http://www.w3.org/2001/XMLSchema#boolean> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/2> <https://uni-ulm.de/r-ast/text> \"x + 1\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/2> <https://uni-ulm.de/r-ast/children> <https://uni-ulm.de/r-ast/unknown/8> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/9> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/line1> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/col1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/line2> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/col2> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/id> \"12\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/parent> \"16\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/token> \"expr\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/terminal> \"false\"^^<http://www.w3.org/2001/XMLSchema#boolean> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/text> \"x\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/8> <https://uni-ulm.de/r-ast/children> <https://uni-ulm.de/r-ast/unknown/10> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/10> <https://uni-ulm.de/r-ast/line1> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/10> <https://uni-ulm.de/r-ast/col1> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/10> <https://uni-ulm.de/r-ast/line2> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/10> <https://uni-ulm.de/r-ast/col2> \"1\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/10> <https://uni-ulm.de/r-ast/id> \"10\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/10> <https://uni-ulm.de/r-ast/parent> \"12\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/10> <https://uni-ulm.de/r-ast/token> \"SYMBOL\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/10> <https://uni-ulm.de/r-ast/terminal> \"true\"^^<http://www.w3.org/2001/XMLSchema#boolean> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/10> <https://uni-ulm.de/r-ast/text> \"x\" <unknown> .\n<https://uni-ulm.de/r-ast/unknown/2> <https://uni-ulm.de/r-ast/children> <https://uni-ulm.de/r-ast/unknown/9> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/9> <https://uni-ulm.de/r-ast/next> <https://uni-ulm.de/r-ast/unknown/11> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/9> <https://uni-ulm.de/r-ast/line1> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/9> <https://uni-ulm.de/r-ast/col1> \"3\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/9> <https://uni-ulm.de/r-ast/line2> \"2\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/9> <https://uni-ulm.de/r-ast/col2> \"3\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/9> <https://uni-ulm.de/r-ast/id> \"11\"^^<http://www.w3.org/2001/XMLSchema#integer> <unknown> .\n<https://uni-ulm.de/r-ast/unknown/9> <https://uni-ulm.de/r-ast/parent> \"16\"^^<http://www.w3.org/2001/XMLSchema#integer> <unk
... [23500 more characters cut, run the example to see the whole response]
```

</details>
</li>
</ol>

The complete round-trip covers validating the messages as well as starting and stopping the internal mock server.

</details>

<a id="analysis-format-compact"></a>
**Retrieve the Output in a Compacted Form**

The default JSON response can get very big quickly.
By specifying `format: "compact"`, you can retrieve the results heavily compacted (using [lz-string](https://www.npmjs.com/package/lz-string)).
This works with and without the control flow graph as described [above](#analysis-include-cfg).

<details>
<summary>Requesting Compacted Results</summary>

_Note:_ even though we pretty-print these messages, they are sent as a single line, ending with a newline.

The following lists all messages that were sent and received in case you want to reproduce the scenario:

<ol>
<li> <code>hello</code> (response)
<details> 

<summary> Show Details </summary>

The first message is always a hello message.

```json
{"type":"hello","clientName":"client-0","versions":{"flowr":"2.17.23","r":"4.5.0","engine":"r-shell"}}
```

</details>
</li>

<li> <b><code>request-file-analysis</code> (request)</b>
<details open> 

<summary> Show Details </summary>

```json
{"type":"request-file-analysis","id":"1","filetoken":"x","content":"x <- 1\nx + 1","format":"compact","cfg":true}
```

</details>
</li>

<li> <code>response-file-analysis</code> (response)
<details> 

<summary> Show Details </summary>

The base message format is still JSON, only the individual results are printed as binary objects.
			
_As the code is pretty long, we inhibit pretty printing and syntax highlighting (JSON, hiding built-in):_

```text
{"type":"response-file-analysis","format":"compact","id":"1","cfg":"ᯡ࡙䂼ࢀܠ墠⹰ₛ⨢灓䤦栱䀭&℡ᤨ೨‶™堥樲Wؠ㰤䠧〬檧ᅎŢ尵礻ᬅᜲ╌⋈夥峴獊嗳䧊彬⢳ʰfጡ䊐Ōlဢ䲙獑җ㘱瞠傱▊祵ᄨ咸䕍ᖳ䮦嗵㢔ᤉ㛎άᜀג䀢㰠ተ噧0䨫րٔᓺ僪ö⅞ᐭ䬱怫熆㢀⃒*呋བ༲⻱拐挗笧䉬ᙇؠᗢϧ玑ᥙℋ⹌ṧܴ眱䋴  ","results":"ᯡࠣ䄬Ԁ朥ᢠ⹰ڀ■㚑䤦檲ⲐŒ≎ĸó⻀ᬵǸ吠拀ຨ㠠禥Ꮚᐰᨀ㢦瀠‣怫₱⧠ᝪ劭᫺⨡䲂ƴŔƄ¤ȄȠ峀˙憮牲凃㮓✾㸢䉧溔㤦⫋㗈L⨠ጳ౬怪ဣࠠ吡稠䄽ຠበเβ嫹籡㉮唦㴵᱀૦ᗨˈ඲â፼仂⃎晀吮㥳䰚呕睎⽟аⱊᔁ甥⏈兕ਦᬧ䲛敔Ⲱͳ敫玱畖Դ㎿Ⲏ㔊瀍吮❔ٕ垤柺㹃㻲䒦椾†犍倅㦩嬻䛈声←厯⩔ⵖ䏁᭸崹䰸㥍憅䱩玭፿ᯄ偬ₔଠH₶\"晠ȉᘠ᛬φᥒᕳ⃁⩒<棣 ⼠ɻᜃ椴Ὄ最搠ᴠӂ!㻪ࠪ⿅悶ЩԢⲈ㵍!泙␥ཏ䫈ှ倧奡甁ധ摁䠰ȣɹ᪰ዠʙ䀮䠦ⵅ‶䀪朠ƭ⻓Ⓗ䈁†拺癛Ἇⲣᛤ掌ئ䁺竓ഢ甲⇪㌬Ⅰ灝㩞疚㺹⣯坠ẳత⒀ᚰ抹䶷ࢀ䵪ॊᡪ✠乷䦽Ͽ␠䘶䘩妍孹帥懁ᕁ嚒敏搂ᎇ䎢善㜨俴倶寅ǐ〸ೂT᷊ன⢣ࢩ׀ېྐ╺੤⃸灔ۚ⃂ဠᦀ㈬㰊ᤪ㦺絸䄐␻稊氾ᮞ䣶䡒♵ے癳䤒繨⢪ㅢ⭪㥤榺⠿姚曵宊㧳塴稷妎ᷱ ਿ㨊䏸窾珲禒毶䠔㯡筞埽窞樧碶㵾ᠡ⁇檡㵦Ⅰ噚؎䐬⟡㳫硦䰧歒㑅䧒๻䬒䅸⪪煲⫪լ橆⫷ჸ燮ɉ㍹㩩㿱樊筈歙ୱ䦀渮摙䕑˜笤ú⠩碰咦ʄ䥉¥扄z潪r⭬䋨䷻䎎έᙡ㙈穚Ꮼ硾⯾㯈繌毾䟥稀ᅟ禺䈭摐獡ۡⵘՑ嵗⒁䍛ҹ㱜昱╆ډ䁒㤚㠣èს⪺⵨㥑櫶奠竱妺੖㢖尫爼䴷妱䇩᥍ᇼ㩮槲䟖㰠珬◥㧙෣㑑Ὧ㰅癈嚑勇䝽宱㥵䅖嚖竑Έ煍擴燓咠㥜ҭᕎו㇙֕呇吹ⱘ朁㍀䙹䓔䐮倳㕱淂ੌ穛ᙑ晕䟝吳瞑毴䴬ņ圩䡓箤ゎᙀࢆ⒡ぉ撠⡔㗉䒉މᑑ䧃䱈攁卟ѹ≚晍彠ᖮ䝟᯽⺔穫撠旷攐喝⼥䶬殥䣘䍥壞ᡅ卩ᓅ㓈ᒠ涫ᔅ㈵淝䋖䲵窇瑌⚟瓓㫍䵀ࢉ喓ᛝ♁໇⛃瑝೫Ǜో㢏⼓♊㓭㧝砵㝺唩ᄐ⺞⤔⻧এ■廃໫䇇෪ቂ㖰壼ᨫ㵹⛡䓒᮲⩢嵫㻓෫⇗༇᪘嵀䘱ᓊ㕣⡆ᵿ⨺⿱ᜰ੢À曠ϙ崻߉Ὣ⇝甹✠偧᩸䍈搯猒榋⃬䨘Ý™⧜养ຨ佗䴫⮞㼨㤞⧯㬜ຽ粵˰汜㐀⠖羖坔⠂穤䎄䠣䷀崣悵奩ᧀWィ墙摰䕦㓅䆢栠ᤕᕱ㖨ƀت䶈बᬥ2⼹‣碭ી㥃⬞㤮パ匼ᬩ䂶ଵㄯ⡐⤣ᅈ⫊㵂娯⏠尢 ࠁᠰႣ⩢ဠά榰㽱⋚焐弩䢝①礽犌⚡௴M啁‷რ㑰ᢇⓖ㈬ူ∠ᦱ㶐٥⒋Ĥᡲ羊ನ䔤咜಴ιㅔդ㦷ჸ㐦ဢ㎱㝢Ⲷݢ窦ኌ䂒䈫 ✽º≴ԓ熠ᠥ㓙ଢ⁷䉐᭱畂̰ʰ橓␞毫আ䙙亡µܙ怽碴溯椙౴⼹皪ᣔ✭≠ͦ傊⎈楬塝ࣉ2猈ઃ怠ᣠᡅ栺▩ம䣎Ƃ䪡⁌հ幎Bʂ䉎栌勀䓈䦩垈璖ጲ瀥䕛ّ怠ɚ硩ヤ昂䣧䰶ǣ祲䏍๭Ɔ䐚猹̆ᓆ㙎∥愥㉬ᰓ惀泠࿪慯斢䰧糮ၴ㰾㜉䄡彩䕍ṨŴĢ䒦䀨䭁䬡Ⴖƈሮ┋ɣዃ䥛ᅆၼ撠䬠ⰷ橂ῤ奾㢤⿈ʜ禅ˆᜥཆ㱤䆈⠬䃹㝸㿕ঐᇫᩪⒼ梶瓂堒ዉ揅㙴甼楰⠤⋿捀+敕⥳ᖽ䅣▫䦛䥰楻削懬嫜Ǖͯ㕆䶪慷఑㐛撼敺ස์ͅ稱>䎡橝䩉ழܯᘺ怱㳗䰵❧呿ᄣᚱ䍱ⱷ冖囚匳䪣⮥㑵ᓍ䥊ૃ墵⢲啦ϊ揄欑⳥㍫喥忋䑴ƽ㥴䁍㟶慕嫾犂⤡㗶⡵䚣維ⓐ㊨畅ᗉ䣌ĕ橠痾撴嗅橻⺗嵽啎埏孵⟩㱳璒匠ሸ䆉⭔␭劒敆勪⎠ठ巻壪⠱䫧ᡑ䍋ᓦ瘎狢䟡櫽禜劺Ὕᩥ㸵玝䨢灌⛦潥䡽ճ䈪悌媜䤴惂ຶ續⩝渕Ὠ╒౫ⓜ䩀牫⦍៲櫴㋧㇅Ɔ敐Ǫ燄⎟ㅖà圡䚉᛼棥䥱嶚彋৙毖⟕啬ⓡ圹櫋⤹盱ᵈ㊊䱼樫㺔ݲ皮友⻡ᶍ䕘嶡௚㣀笝⼮Ε偠࢏弈ժ䣹綔㬺矞᪸樇禛标࠾糌棵⑟䵜㛻狝ݘ糔ᄟ෉䶎ৗᣣ曻ᷜ㱻⯌䈎⡍歬♞愎ᐹ沕啁渚捆又㪇⍭㞝哉揀থᷫ᷵䏚㌡ߗ䙯ⴔ␥畾䆅弛桫᯽ᗏ弛ⷶ䠈曮᣽䊵穼㉐ਝỖ㑒ྼ〰ൠٌĒ㛑县ㆼ櫵ࡒ╰㇦罎߫┶䔂ᝂ侸ⶪ漕緾Ⱊ㖹碑㜨狧ࣵᓲ嵉⴯Ⓝ晽⎶㧷Ύƙ㪎᳭杙䐭যἫ⽒䕽嬶緞㚻㮮缄侙抌亿➳余叻寱溥㨡瘿ଖ伕䇸喢⹛䍜ශ嚆ᇊ᭄櫯㾍䴭綺ǹ廞㣢஼㐗ⷜག玎Ჟ淎瞍皱ᾓミ❥嚷䤈✂粩ᔔ矠夋◈㸷ᒔ欨犷ᷕ亪橽炚ᴁ敽ἓ殬䯽㌭ㄚ䪙筺瑓嫷瑑戡狅↕⧐珉屋彛睮福Ȍ౺ᑏⶽ塥ᑝ寰㧮箛ܔ眯໡ದᢈ動敃毘縴㓫⥡矃㢽෢㞳䳸緙姗傝栍倷冐⟹暾眘䱥壘昈㻫䷰堙㭎᨞⺥煿眒嶃䂊晣打ፖฆ㡮ᶚ枾瘌ⷻ൳皎⟼簛㓔朵庿᧳ᾢ懖㸟㱓潜ֵ⼿绵卹㉎䚿Ἱ᙭ዥ㶉猍⨒粷䬓卞后⬚垊獽⥃ⴋ䭸婗濷䟞濄猗廑ਦ戟涠Ų䜘涌禁㈗娵俒孆櫊ঌᮄ䍕壢䗽棅孔ᢛ呌弆⭬㰚䔍䀶㭀碱䬍撋㬨磒婜侊羆᧝勼?㝑ᠶ媜␍ⵙ砫䊜瀵Ἶ㭩䶝ᦂ8㬝丼禈䜽窇ᯔ㦀圣碃䤌瘀⩦稃屔ᚋ䄛箕䘌е潪㣙媼㐻❎㡩庣〻玆㩶婌洏ἲ׳奢劁ℕ氓䠼匄徜宮刼؁᝶ۃ宜և᝝福侢㘎݊始䪴疃㶓箋冕㬍㽖姿䒽ሷ絓㡠堜䐴佮㣀⻽⊎ğᨠ⨢漃Ę䚰⥼䠋⾄١停គཬ׽剝楮რ䜻们䧃ფ窡嚢搳朣֯媣䤻僜硐⧈曄⽗⢷䎢瘻律ܐ㕃ދ睡ї圽⚊ჶ稻䯍䔶❲䑳峂爻潩祴㽣䤷猶㦔⭜ਲ਼伥䑣䳝␈ޘ夫哢ᴾッ⩸ℂ㰹⽲祥䞂฿݊箛促䠆炭㭾䭼䶋炻碞僃㈋絇磁䘜䄶㐺⊟伄ཊ࣢ޗ嫽ᄹͰڶ噃傻獤䘎ሢ⤽⽔䕀㿼夹┼䓽佂㠴❜ࠜ㹜耆䴨䙴㏭搽壪Ը⎽Ⓐܼܵㆣ؉弻䑼⾼朸烾䙀⃭瘄ඃᢨ◜ĵ磩䖤㰳᧏ᄚ䕈㇃⨷禅䒈⮣㬽估㧰ㆃ᜹ⓕ䑏帼ܲ䭃䘕姃✼⾓䒔⊳ض撻䕘㔳䟊场寋䏢⼹㼷樘㜝Ἶᢳ㠰䤅服᤟碲ㅢ儷ӵ婛席㺺督㉂⩳વ䕛䚒⿽㜁䔀碀㬳堵ཛྷ⑨⊂券┐䑴ㅢ⨇僞᤺㛂䄇潭䙥屼犊椋⯔♼⪳஋䚚䎲ȳ᪎✨㢃粴璮筨⏳䒳漥➡䭓ኴ夕Ӵ㹳欶೒◲㋒禷壥碏䳣Ⰻ哉枔⃲ᖸ⮊撵䔳眵獷պ㷢标㶏՞䬝漰㜸筚㰃盬罵搀␠'判寂⛴অഔ䚄ᛧ楨䶤則⁄ᨂ侠戙坍ৱ䩃♅捌Ṹૃťፈ冑犸䊚ὂ॔䵯ຆ⭋↕ৰ䓄ߩ刋熀䧇塑㨖ྼ筆坒ᤣ਄厛燬∀ⰴ檅⃈䥶甴峥惛᦬牣ೄ౉ؙ侸䤇ᕏ亊䵧⛆䗽լ฽ፇド໘⫢䬄⍏樶䥟㗇㝂繞࿼群孕细玔縇孆䘂䦜梄ᷩ渰໲爻͐᧽䡣ĵ歝ठⶬ夻捔Ք㌸殅卄⥿䩴䈵ᝊ䥽䵀䜵㙇⤸ⵌ嬧ᓰ榃䨲碴၎奘瘄厄ৠ⧧䨴塆摖䘎⢈娷瓙䗙䰼厶୆㻋໰䦥杋⥓使₷᝚⹂⬈墵凴敧凴܆俹煾඘䊶ᵜ䗱ⲟ⨆繜稟ठ\"䥚厙䝣幣䬂姅⡭㺟厽沵Ѫᦒቄ忱ಪⶬ㏰ᖅ恉抂㋻愥ኮ઀橰叹ȑㅺ⫖崅⋩ᲓΜ厁᙭ঞ吐嵕㈢牰䊦᳾䣊⥡ወ庹妨▊ே漙绪᪋௉ᦹό敼勈ᲁ維敿ੌჩ⬫ᖍ䏞吵狊嶚獍፵竓啽匕我⛈瞪䪟欵ᦪ緄በቕ嵋䑩ɟᥕ䱐喕櫃ᔱ秌巂樹₹きⵥ୛滅戨ᚇ䩶ᖑ㝊ຑ䩒忥䙪ᖔᬢ塍㍭繭欦ḵ篋ᅳᮺ勭案皋檙刅婮⩰綩嬅湏㍪嫜凍泉΁⬮᾵ŉᶙ㉪嗭⢍ஂ˄夑᭩⎜䰍႙⣌掋Ⱊ滵ᓯ孇⪉ϵ᮳ැᏑ儙֋授Ⳕ岱㟯ඁ䪱ṭ碋纕ᩌ僕儗卭䪽御Ǎ掚⩙孉啮桶尀墕ࢉᚌ᪥嫩்᪍㊆嘵቉ಒ㪾凕㔌缽ଞ埭擊綂ଖ厽وͶ㮰厵΋斟ᭁ剽慌炅ቍ噽ެ湳掱叙竈㮂䩑峅坯箋᫝ᴙ懏楸㪶ᅕ䤌抸篲ẅ珔Žᯣ撽䟏㭻㐅凅緈敠犡尕ඨ枟㨫塍㏍ᖀ箢吙䉏嚍歅婥冪ẝ䮾夅笋㶖橞峽戕▍穠䀕䴊嚗᯵ᢶ弋Νᎇႍ⢉㾙嫿圭჌喝ᇊ卅嫎侊ᨽậᦎ㮗䥽凾Ჰؾ␪┠⊴匮䓪⿂⪵┱ᄊ✊2㓜1曲າㄳۆ⿂垅璪䁠ɖᔠⵑ梦⻂搄梺՚♲榴․䟲沂ִӒ播૒ᘧⲩ䕖╹Ꮃ没斵⒃㎳ᨥ擀Ю殲૏宏ሩ唉䅰㯝ᛝ儍ൾ䭗儽絊䝮݉呪翨ᾅ䨳岝篔㍽䩳堣䷏㝾㶖唣▌╸ٰ㐅䌈惨竐㮑弿⑥㬙ᄕ稉坮᪼㷌ㅪ彣篠㻍屌殛௕夶⹋殄犰㋞䠋亚آ屽㚯濎穼᢭Ⱥ佼䬗᭝䛋ტ簟⛅ఋ㎞᪡⥕ฉ፶篜㏝ઋ潠⛰᭭悹ƈ➌思ࢽ垁♪㵳堿ດڻ咳☬憚❲㜣刈Ⳳϒㄵ榏Ԟ☣妝块䔛歧ᛍ于羼⟳埓綻浯㮲沣潎᭪❺㭞㱍᝵柍兝宊ᄝ嫱墙籯㭯捈㆙ᇑ筷縚夳㬉宨㩨ᵓ䷕䴚⭚㞦縎⳶኶僭඼⌄௖㠽澽枌ڞ墓劾᳠寡㑝京Λ៿忡猈㙽殟嵽㐌㣽ហ㌓倻㳳੻孳摎䓲⪁嘓ṍ΃⟡媣ᎈ⹹嫲㻳䯌擷⟄嗙䈻瓵ჾ᝝↺Ѷ᯽ᙓᘊ䜑㼃抈ዷ䚩㖓ቺⴖ⊠墽疺૭ᘪ㩋㥿ነ尀㯓ٺ㔉柕㳩偽㾘㚋ጋ沗狯立媝ὼ㴑ξ㽫༌絤ܣ㥳積皖㜊㇉敽△⛰㚓䣼愔㚙㴁⡺⎇䎁㿳硾竩版㘠㾫Ὠ_溫㾌嬕௦㰽孹䒝坆婭渎纏᜜㭕启㫱競㾱⩾⚒㞷唙懫洌⚣䀋凮ᚑ橡㎥䴬ច孢弻䬎㙾➥㖫ᶻ✐㙓㙳ྼᡮ㜻勫圌⬟枷汻啸ᖚ囗溓港ⓡ瞐㾣ͽ甎玭ヵ刿峲᜷叻៎㤊稩廝⇿㺁ᛏ屫⪌摼㩶㮱䩺㛬⩳㶋庈杭篷㕳ჿ㻩束ㄻ巸囹㉚㬻≌㙴嬟嵫痍竳枪㇛喊䫶㞕孋扞弄ڣ㌛槩᜙๙㿧䮾䝭㚚㝻⍾㖠曠秓獹㮋㛽傺ဤɷ㠌㓝⭾⼘එ㡛⊎໲หኧ缽䞀⠃妧ᐍἂ矔笥߽⻢嚨箻祺˻ᙺ㥧⵾凮噟墛瀎Ἆ⛭㚛婽㇣㰏吓᯼㋻㮘瞻᥾Ν☡㋋噸྅㞪屝捭缇❄砧楞Ȍ伻㒻澬䈈枛㞧౳槸Ȱ總呔纒ྈ祛ė∙᝝㝛汜冐⼛㾇ټም盢牧ⓚ㾗ᝲ秫侼෦⚜矫㽙擽昴琷ᙝ⛻࿂猇瞽紂埸珍ま熀伭屇᷼櫥晒礫⫎甖⾍ᜫሸ⋢瞻㏉㛽⨕牔矵ܿỿ噆㴱૘ᨂຽ㭷植㫹仩㈋Ⴙ㗡⺐瓛㭝痧㫷㏷ᗻ瘋乺ᯗ㓙绪⻦繛ⲺỴ漸禗悝娜⯥㌣ࣘ䐖㬶碳⟸ਞ娲眛绞㓹㙜纷䒛缘箋㪗ۿḋ⾢᫅ᅼ彮ᘧ㜗è縕⻩当濝⇼欺耗姽技⺌牷ᵞ⭷〘礯籟ץợ㘇ਜ਼渚䰮硏㩘ଂ㟌糧屜癮Ắ㉭楸淡ᾼ瑯湛䘁㘺㹯ᢛ檂΅㻏媜旱瀕㥝᳙侞⾕珶摾⨋㋚帍嬸挃濺穷羒䴅⽜㟯凹ᦆ怊獭⛘И忠祏桟⛬✼罏ᦛ燽志㴝狼秿䯐㹗৹峣๹纝⦜⮚㺶秧犻漊漩穙壘井廩緉ⷽᛣ師獯ᖙ䛤佽玍奍早圦㊿䋙ഛṚ笧䦼፯Ị缎杻䠉ះ㫓旋Ӭ潳琣㗝廡札礛ⷾ⯱㺫嘫煝欘宨嚯ଚ俼浏㏟䈓堎绂纏朝ᰗ㭩笛༚ᵷ㼛者檚㰏绥筃柋ᄝۑ࿴ܫ島列䥮ᯙᣥ檷嫝⡭䈿᳼戕客ᾗ尷牨䰎琙؅᷁窋禁搯᭼⠮䯡ᎊ䕓獗収ᴚဂᎿ纛㡃栠剝丰忾䝡Ⲩஶ䫞沘氄⟒漘礑挟✴ᕐᛱΖ粭嗪ᚡ⇚ᴆ㾩㸨槛挫ಽ␗䧩䜿㲪營咡㐥栆᪴㺫简ፀ䲔梗᧣ދᓝ㞀㋞㔙⾁俞㜜հុഢ焖෿㞇㴊獏䶡澛࠿埕㸶۷橺ੴ嘫ㅠℕ峒垟幎候䐼䯃Ʈ簎挏ḭ䞗㯱估ᴄ璠㦺徚怳歕ٍ䏆ࡲㅨɔ䲥䎊䧸㛨♤唻㢂楍⑞ᐐ洬ⓩ䩑ප⌹࡟撱値⍢呫ᆪѺቈ摃թ甫⣾㉗⅔ㅹ඄㍠㙩氬䒦᪼䊃㇨振Ჲቋ೎①㰜⡛㠂篚ȓ箈ᖠ熼疑⿿ëᱬஐ⎡猧瀇悟䅖ә枀纝唐じ罚㱱璻圆璙‾灨Ṽ֘Ꮰ搝ᆔ㟠Ⴚ䲤ศⷞ傤眆㢝űؽ挰岣䐔篹侖ɍ㙋征▦㐱熬暿㯌᳟ᯌ嬮ᡐཽ䋬౸␁ᗙᴌ㡱ệڭ椰䣔⚒罢⶟᷆癰∁ⲙઊழṙ笐ᝏ┢愑䗭罋㱤ธ㒮焧氶Ꭶ廚妅朰巔䴔㭢ࢸɴ玠ⴶℛ㮅҆ᅎ᧡會أ⬩嗱ࢼͬ灐『᧻堏ᷝ憛ݪᓨ仴ᐮ塗⣜⊮剟唊Ἐ⸳サ懷᫃殐瘜侑׹䭥㶭猃䰁⎦ഺ羣㹄碤ᑇ݃愮Ώ筠∧瘤㐡⁙䄴ᒎ憰䗈ᨯ෍㊫嫾⤘⏃玹䲖昦瀰毁䆩禫拕㤝ᤔ灛䄒̜௞嚱嬧റၩ繱婐ᦈ䬣嬑Ợ⽝㴾ໄ⇱梛椿䱣ㅙ穻櫿ᭃ庨叧罟⊛瀠㌁梤ď撝㘩֛捸琢ⷕ⑊℮洆೥呞甧䬃ӄ㼑䔈ᓈ庢㾕⩕㾍䋱଼㊱᳧ḷ䱫㹍䔶᾽ẜҫᩀᤅ≩೟䛱匦⌴碝纹寷旫᚜搬ࡃ棭屟甌㝞滦䴾㡥熚ؒὀ砣ऩ㏢ᣛ⏇皬㚞硙挸疢ㅫ穾᧐偬宮⟳㽺拉࿼ⵜ٤സⱩ懥䖒ᠻ㒣䀬噁ᮊ拓෼㳡㰙ᰁ掯䅆礤ᬈ串ᜑ㉝夊↘呫少ዦऺᯅ冠⚢ᱣᢂ㮭疬禟㷴炴㍮֥⊃Ҕोݎᛐ糥䒬⅂杴≰䣄㭱ॅㄸ㡡ㄪ筣澨箼ª቙愋⏫痜㰩尘ᜅ䒃燗奒濟⏃ެ㨫㝞璝࿗䉁珧璸ಀ煠⚦᪋ᤳⴒ槯㣮㲃࿳婩塄圷ቦ懨䕁ᓄ暃⡮晚कዐ係⭩樥炿硺⺝䑺ᱨ䮢㬐ृ࣭啈佒⼾磆㒽俓ᆔ❑ᖁβ嶨煗够掠ਂⰡ佅䠍੫⨳䚪ᑖᘄ㎮⁃悸ᵀ䶛冑ᡅᣄ㏈⥨䜝様摲ᰑ⥇ᔌⳈ䦒䗱⋆張犮䥴稉ᗤ䙳٭㡛ᓛ搋໒㇑垤㒴㱫他⑀拤册怑ṇ磳㘁燊㫖䈛↋批漜➙ᘤ崂冭槫佞劢䠺ℱ⇄Ⴞં䤴她懔䦳樨䫳Ԇ揖䩪┑፤⺰灺⥝࠹᎐决梬浌⭼揈䭰姱勇皸抆ᦖ⚞ᷗ⎳ᔖ矿罋叭ᇚ↾Ť䜾Ҙㅂ䠛淵ݳ㹭䕆⣈ጅच⟡䇆⩏኏楦ࠝᏐ恓佮畑ᓫ̮䣢↉擅伷粋䦷䚅ᩤ即⩫坯ᓼ⍅㇂⌹柦ᤰ抛凊果ᇸ繓ᕯ慍厒戧ඨ⏩㹅㲻ᙳ楄ӝᙷ᯳ᲇ拳瓘᎔ੂ║Ԛ䘁咍刜曃ፔ乒ừ杶㥈㉕㕪Ⓓㆉ掀䚚槾♭ᆛᦳ૫⍚⥺ዙ农㘆㟥掼႑楖窽ᛋồ⠑牀Ӓ㋄瞨⽎⪄Ҳ䢋⥳䚛⠿Ꮐ癐㷡䲽⊚乸⭡᥆ᔽ空煮撫滈愢䣪͒洙卌亟䩙円↵⩤奋⟣ᩨ嘝䙯㭅ಱ㌸噶⨑⼈ኼ⩡槓☫䘈仓汨权棢Ꮞ䨬㜉竄䶸橪䨆斕ᑕs崓坘ᓹ቙䬪⒉ᑤ禽屸㧨搼ᡴ噓ᯓୗ⒠獅䪎⭾ቄ̇㹧㨗䝭ᕜ穒㏫䃾Ჰ㌢੮⭹ᔆ䐷碘妊稧ᖍຒ➐卟Ყ勭䧆㘜璦梅䢃ۙѴ䫣൨いㄮ僂⁪ก峁俢⨵楇ⅸ冘䠩͢䩁䣤㉙೦₹እ䐢桽梞䚮䈔᷃ã乄烍扯䳬㜸➄挹☹㤻偖᮷᰿ᖒ橪㍗咻㊷୞⇙ఇڱ岕秭㭉ᆯ㤳嗬୏⤂㱠ⷧ䥾ȇᚱ床ዤ▲ថ獕懭ૡⳗ⏃䡥ᙙ娅暰乸ծᕏᐐ堃Ḗᣒ甗玊䡡⢑Ԥ›ʊ䇟政ᳬ沃⳯䉫璵ઞ䫞≉ᰆ㑵咕䔼簟ᶨ䆪䜔ⵈ䳸ஜ⹬㐙ଵ嶱㙿稙☖⋌䣽楌㻭夗௕䣊㖙ᓄ憷Ƅ䬞᜻ᾔ槓篫⃃喑⋄Ⲵ㼙䥄妺㹽奁ⓤ刜粜ⷨ၀ಿ珧䢞㽥㖆瑴㒟㦋斒檂傒祍ཝ崑玌⽶㻥⠪ᱷ㶬易枃᧌歃၏㉗Ⳛ䫄૮⿥⸇䦼Გ׍ᖈ各碲卯相紗吚⮆㩅䜊㦷ॿ椺ᕥᅔ佪煫͛泐䈦疞㻅Ჵ䱼๨祗䗌塲図䃈奍ዝ䫛䴎堥攇䪸ַ䔫ᒭ擒簪坍杉˥ʲබ䣙羚㮊ኅ㦯ᔌ瀄硫ū㳊ጛ㍷ಖ╱憙匲登㦜既奜寢㢫壏峿㏜⢐㳱㢅損ᚗ秒杄彗ൃ㍊⭐̎現ฎ㐁矧兺抍幸喼屯⹋൏拑ʻ䪩⸩㊞傴僀屢䘝⟜壪掓䳉್䫶珦⢵‵䕵ᅽ䉬嗪䪄崄煒჎Ⳋ磶˒䢹⮵ප嵵犳ㆵឣቴ砪䝈拍䔕⪀⮞⢙㝅භ㪀冗ᖊᩪ䘄≪瓌Ⓣ⎄⦿幥㽩䵰斀斿ᙿᛂ籫㽏൞狩⭰ഡ㹵并㙿斒☺堋Ὸ焓垬⍓䫣片䢜⃉榷ᵿ奦妎ᜃ᳜䵫凋˜狇Ѓ⤤➙ᚵ瞿㥡禕䜺嶌庋ᅎ䩽䳂歴ⶅ⵱ㆶ禷畧㕳ᒦ傪䅒绪绺哯⭟匵㲱૷ᆰൿ㕻ᖶ䏒弜ߌ㽐㪯੷䤽⦉壵㕿綢㕳商博䪋浏㛮眪⪰঱⨅㤶殷Ѳ䘜祆ᤪ䭊砭ᛉὟ䭏⩕⾕䘆䍻䊜断垽⹚哒歭竞櫃⯏⥥ㄵ㷇僰㥠畧♦囊砝ˋເ泀⏼䱭㊹ᐷ瞲঄旝ᑤ彪䬊Ὀ汫犲檞Ᵽ㳕⒴ᵷ敳縪嚩刪樃⏈ᅂ狼䯝⫌㱵羶ࣹ๤䵄㕞多偊䫕❒✓吝伥⹕幥ᩴ掍斟坄ဦ檼瓯巤ۊ⮾皙㚵ᐆ⃰ᦙ禋囤忦睒旌橊抱ᬋ⧍㳅䝥嵳沀禿嚷枦䳒䪏ⳅ⚿ᨿ皾㟭摴屴喁斅⛊嚼䠍壍矹媩殣ग垙┦杶捷ᕔ圆帪ⷓ曌ᛗ䜂橗ⴺⅅ⑗Ӳ䎊◽㧥嵺撺䟍⯣竹ᮀ澳Ⱉ௶櫱ஔ啗唦寔窻峊㫂ᬄ媔淃♭᱗㎳啠◠⚮ᤔ禺瀭᝞䲻ᩲ⯓⣍ᵋ᝴ಥ啣ᕺ僄箻ʌ秖⵪殡倚咭ൔ˻籩䘍㖚庚斫䞊廒ᛠ樠⦮㓅嶶筼⎙浺㕠偬溻䟊׆盜⬸樝㦭擷ሿ䮎甼㗲夆楻亏ᗝ㬘ᨤ棬⡭⽕櫸֞痣㘾兖段䆎屚૖檗⾽⢭磗⋷ᕨ淮ᕕ幮啫䝌磆䛔宁䧃卍渄䌳䮑ᘄ᭽汼癩ൡ僳ᄚිࣁ㦦尷爻⥁↊㬰峲⤪偁摕䋠▊ྊ⺥䆳ᨸ憋K᭫哃㺩垲ᢧ僎શ⠈㝦䆧硲ᢖ摢ᖨ滚Ⴊ扉䱂⊵嫓⬣❕ࡔᶄ玒䕎㜬忖窃⻫ཀ圚尕ா㐍⌵勼ᖃᷘ㒧ᾦ硻绊㷟嚷娼⮛⫩ൗֿ㊆ᖔ疁廜恛嫎υ伉殒業∽秶૿㞁乜㖦⟦敻橌᷀勨㯱檂⨙坴徾綞䷘畺᰾塻䢍痊庡媂櫇ⲭ绵共ŵ൉㜢撾唼ᦌᧆ㜆䮟⳯Ⳮᛇ縉榍撹垙嬔䯫⛊淁ᄢ箙剏ㄽϗᇴ㭠܌㑷峊䟺┍ۻ༌ᰈ洵㑍䕗᯶ཿⷞ畚ᐢ䲛ᤎ築ᚳ另瀗⇅⿶❾佸綌眬戱ᴚ囨⿉㫎ᯖ歋ポ૗埶睧ᖤ矁᪦埓砍查囱ᵆ楟⡝粖䎰⍫㶽盾尀䙚巊ෞỈ欳榭⻝ᔕ念䭾㨚圪ᥞ䘅擈曒䪻㯉⪧⇭ޖ懴瞜᷎㜷傦朚昉柋溾檝桟⬽᠖佻玪́瑿出煛ᔎ盘ⲼޘᲟ㭭样⓴涚⤬㞞刞桛⚉ዛỈظᶙ☽˵懲â᷉䚎岤䵻⤉濑檦尗沰濽Ȕ煼⃨ⶭ瞿叶昛⸌䟛㋗娿ⶠ挽㰯⣶㩱綅䔯嵖媛妈柋绥ᵈᤊ嵕ᨖ桛羘㻐䕐㿁䬧ػれȖ⬍⴯㳝䬬ῶ焓ⴡ์儁幛ⷍₓᇂ㯣滟㡕㑖揵⤗浇ᛴ塡崺䄼峄ᇒڢ⢤⭣㽄瑘往ϫ甍崎建峯ᇑߘ᷿㱕ખ౷Ğ␖൭喊巺尿⅂⇩䝊ᦠ晣Ἥ熼ᵡΪງ᭑朒ⴼው刊㍂ᰣ㫽㢬㐵ቯ⌦⨔㫡䯛̿⒛㫔ݝ欸抭堮⻽ڃ⏪຿唁睻昽㢃ǖ竩欛ⶃ᪮籗澇ᆖ࿅娑焛笻櫐燢牚ᲆ⻽ү珽㣪⏗ྜ凞篛ナ撂⛋ܘ᧐檃窖忸烨䍭瓘㹁祧簹ᓈˏޡᦠ琳栔⅐林仭່㨱栛⁬ⷍ哫ᮠ澸⺣字䃼䔏Ỡ໏娡熦喈私㇮䞾ᾛ㼳䦭幗卧捂址㱱梧撻ᒊ绊⚏涫㫣䦭揱壢㸞ศゆ灦沽㒄Ԗ䜭⣐椳஭瑝掊Ꮒ䴸㴌淊༽ᒛ↹➉ᵩㄝ≭ёᯉᏮ༜ㅩ曆ҹⲜㇼ䙛泃ⲍԮ毽撎揄撯岆礦䜸珖䲤ˌ氄洃፴W㓰̦๚㪱磆☌炃溼⛂樤毳Ĭ⅐ཫ᎒㟬㉹䛇憺䢆凚✲滇㟝䙬ᩙ喁⍀ݓ廩窧搌梊槇䜥ᷔ煃筬䕕᪡㏮䶎宜揧▾㷂᧷䚋櫩ⷍ㣮滶㽯振㝉尹狧Ό槅姒䩵⪟㩓ᗭࡖ峰ᶆ䰼ㆉ犆䉯⃞汼䦙梁器ᰶ⩬ᝡؕኋ崬ӛⵃო儅ාᎷ⺹֗⒄垈撍׋凰戠䁸烃⍽㪘⿷⾥圱෱ᢑ䛆皸楐䖭匮壴燔㩧ᰉ❓庬❓燚ᎎ㔬㬉䣧溾撖⇦枌ᴌ楣敯ٷⴖጭ倜㼁帋刉睕⛏娹ᥜ緵毗佚侅珐佾㼩儇玻翞曽ۧᷬ祃糬䣞惲ᵸ俖婑唷堸嚖䘍䜢᪤熫෯滽彿挺㚦㢙滆䜗Ⲉ㫣⟳䪄碳夦䡕㴜淈᜼㫇㔚ᗮ姟䧕嬐崃₫⮭࣐឴珃ᚸ㊮圇嚻ᚇᇶᜒṔ绝猶噼匂掴䲦㟙璧橾写笊䩌嵫⫓歌筝㦀╂⹝Ⴉ亪ቸ淂੥ଽ溣㙞㽌浳ᴂ□䳉㮩僺㈸⪟県䩭᮸睫⥬⢷଎琍瘂ㅑ榷ᘉ▆价櫖᦬焣⚭癔ዮⰖⷔ夅尣吹䒕旬朷⹋Ⓥ昭䫞ಥ⭆තᗞ园䎻喙ᖫ宷ᰂ查ᛎ歖欝㏑ⴎ㒏ᆷ㊽疂劰☭ῠ棳೎絟➡ᗢ⵭㞶墷㕹坈⧬΄岼繫㒬嵛᳻史仉㿵䇷ᢋ冇㇄ڔ弘潫͓᷍⌖厫䰾㷾棻䞽線㇧΁嶄縝㻬䳰ᴛᷗ䵤㎥灷琌䦛减ᙧ㑬㳋䂎୑惲䮰ඣ㟕扷䕌ኙ疳噚檂晋㷥ᙕ㫢⯭䵅㿉禷ོ妚ค稤奀矓獬㻕佷殴⳺㾥璷ѻ暀ඡ䙑ᭂ搻ੌ姒ଞ獩⹕㫶娇㣽ᶞถ嚠㠆爖毎㵞曹䭏嚌㔕䓗Ў榏෻៾塎↍᧍媴̫ͭ⼁㓍架⫾禍⸂ᙕ嵂缃涏啘图完湚帉杗ᅺ䋕⧒⚊壚礻母濶䛽絜ⶃㄵ瞆畫⢐丐䙀灶睻ઍ૒⭲⎋⷏僭抶ျ些疥暚幦烻Ь燽泴⭐圓ㇵ时囼க㈁㙁巈皽䞎㓜監௎泫㞅䟖๹⚂社➝壬翻῎䝒䓯䭐㖚嬎䒗啺֗㖸皥徆痛㨧໘仪敽潓㏽窗緽㚌ᖾ⩟ശ濣熍䟘⾫尃〃㭍䴗ⲍទ঵瞵孾摛彏槝᳠⯻ⱜ棽䒛⣸ᮐ痠宺嵞珍粷仗朇⬢澕㽵愗璸㶑縔嚽妸擻磬慙ᬇ篓喒㉼媇㲽乏㸒眓渴性ฎ㿅弐᭛瀉㹅䩋於ᾚϋ婯夎楛ὴ叛廲ᯗ浖㟞峆絾ऎ↿孮⧡爳਍忖省݌㚝㐞猖呝綁⤊盥ḡ残玏㍿廠簌ᵣ㴝乖捾玌瘆ᛳ就窳ㅖ歰崂獙湨碃獆გ㏛ᗙ媨䀝⯻័へ紟ᶢᨄᛣࣛш߼⺾ಟ᪷⁽䡍榸ˢǠⱚâ堷⬏ԙ⎅嫕洁₠㡎咣冾䙨⸨噐娶⡿ᣤkැ彬抧ᘿ乗续ࠟ⺧㝆䌮啻ᢟ䐐ླྀ㴪爻ŵ珕ᛩᏩ氦ン禯پ待燌眞㓡氳彦㢔ᖆ⬥氳㒹梶䩟᎐嘊༞影槳罍㒘䇯筭淀翃歮噹㶈凾໚㺁斫庾傟圍季淸罱䎯捚ᧄໂ睙ᤑ绸杏⑺孤ॊỏ㥳拮᭸䪔廵个媉羋◬ಒᬝ஡痣䀉朆ݙ甖Ƭ睘媫⼛⏯摛仢㰙潼硽哮祾羗琒伣怞櫇䀽䏐匆ᐕ溣㛓䐯䷸夃䷉༼䀏䕳㶿䆘䜁杰帔纭淶㙫ᴈ㎮李㧹歋㟏撖ݩᕄ῟䙭攮獝⤞岯亠㹹竍䃌↖⼉៭ᰢ痓咯喺㤆䮥ᬉ㬡爷᤯↞ᎌ៼⿒篥䰮屟㔆旉矽塱繻ᦿ֟ࣻ末᳧滕䓏ᕹě⏻㮔㬬粷␎␺ᬋ筆ᶻ㐓湳䡛瞘珕ᝮ㣡戛憽Ჸ㘑實἞⅓䠗曘俎㷲㙪㴊㇇Ɀ⇴໭ᰐ⑚秕哏⁝䷬叆嫸㮮狓╾㋙满ᴭ溊璵盏噘䄎ா竃ᱥ瓗⹾掝Ἔ㞣乺癳嚇䭿曜㧺༉忥栻㪿▟☔㰋᲼类䚶䃙䎚ᯓ歬㼎拻þᴽ㛬᝖ᶲ礹晗癞伋▹တ㢺痧盿৖櫟幞濭㓝泯囘唖毺㠍㰽盛䉿ٕ༌垟ủ㗥唏➺⪄௶垝㭑椧式ប昆㰈᳿㇛䉎寘缋娃⿙㷵㞷മ㇏䫮䟏ᵾ盃巎㗼椗ᰇ〈ᤔ疗㫼䮙旷ᰋ䴞烛翏翙浈ᯁ盱嬐紇㟴℞滴࿍嶺矫刎⣐畡㷓潪㵭篗䷖⹙䷣奕᷼㣣絮㋙ጅ箣睇㣅烧敿⦚؇⠊怆烫囏戚纱㠍孪翝曼ऑ㴛箍嵑縞孝䩙ଆ殴ẏ㭣牷䥭綒瘘矡復爋榃揺缔淐⸱壵瀗Ⰿ䤗刘侖滅㙍瘯碟埁䟸ẩ干䁷㍣᛼丈൸㲙㺻乏招弝ޫᾟ㤳撽⋽徑ᐖ眥ൡ繻䥦㫼徜䮺漜溧啯Ὕゑ各佷᱆㎓婎曨∊柃ᾰ笵甯ി䴝秲⾸帶燓涾ᱟ㲋毽漨纓猯ᬵព␀Ꮍ㷅縇惶໺㾃៼྇㰲杯䙝愒ఝ松 䖢理籃礟ʮ෍♩氓Ⴝ䨶਀䙩᱀ᝎ尙用ತ؁䨂㼹ဓ紳休噚䛝߄煠㌡ࡸ᣸滼书ར瑥篬秶寿᷸ᚍ瑎羯澻㪡矦䧟ᱛ緄爷༟㯧粒瓣䦗汯⁺ボפ倔ↀ亄咾ᙤड़୹Ო羳炫朌憜⋧∄悫疍䥲㰺ጩ炚䆦֔᩹埌Ⴘ䉌慉⇮ᩚ䧲猥䰤䀠s䵠Eɠ峠␦%儙ᇀӾ ᠥ嶡幒⢉◴ǎ眀Ὣ䱅沵䃙罇夎狟紁嘎張Უ漧绞攑埶繄㿙穗仟䂙㲚䠁垈繟⺏榌岐檐〆嫵瑊㕞䕌熮侦㼇ʇ籝᚜䡮栅兼簴䟈Ὗ̞ఄ穑㹅窷潰ᦜ␧៺⢪網䳏䘡⬞劽⿡忼嶆抯⠾Ɨ㟮瞮㴚灗斾ᇭሎ䣆⺍嬓涷ー㦓ᯱ䟾峦犫擮炼箑ᰖ氠р媲俗ᙝ羥⒢澟঩୓ὢዓ穢 䈘斻俐羙笏桿ᆟ␑䱌䀑繇烏愹⨟⠅ቌ繾㻷瘗嵿徔㫸杼待盉檖溟昉➽⻷㾵替刏氕Ᏽ㚛屍琷熖⺰挟ᱞ罛⩣႟䚜㾢῱ҡ籇窔愯揯嚟⧈稜创䘒《ഺ⿌彋ℒ粜䏏癀ˏ䗰ڞ潠✙傶㼂䯬㟞羔帥簼磶㙏沏実⦲猜秐垒怋䏷Ǟ坆漞㶱㩵略櫿嚛ॖ相!碥㩜攟涚䠟⿞䀝缚䠔7ਲ㿃ʉ纜絸Ѡഷ攠㉿డ㤜瀥†‼俲硒Ô终˗礰ፔϜ᭰ᔀ♁℡┥栲急੐⹎ȁ璘ֶЗ柶䁟᭞‣ৃ⽱䀪ᰢ㠢౞Ɲ㒅ጠિ樿䱠䒡䘝刧潥䀰俾r㽄ň˵節උ䂎庿࿀崣稦ప嬍䁒濆朦檺㴀㤓マ棛䲠瞢ஜ簛〗紋㿺㟞·皝㷔秨灝柇嗿㰞᮱䘥竵ᠼ῿䁠ËŢͼҨྐᯯ屠撞䤢㈘搩』灍㾲待ƻ絓篈ठী㌠ᤠ䢢加ఫ䭎矻₇彟䡵Ϭߙⓐṟ廀䶡焔瘥交㠼塙悚䈦䆤Ťݔഐᕀ㦟ᲡԣĤ吮еఠてゐ䅃̔֬ຨၻ䴍มⲢ皚㢲␿ᷥၹ弫績㳽㭴㔭曇埯᥾笜哚‒㠀恅忎⮆ǧ屏ዐ༏湣䕗ؔણ湲昪㠿ᡀ⁽⃷⃢ʖՔ຤ῐ㷀価夢縧搨г案ၺē䆎є٩ظᏀ✀磡撴ࢥᗂ∱塅ࢍ⃥䈈䎱Ջ╸ᄀ㫀曡૱嬧‥氽䑕偷䃣䄤䎮ܲ൘ᩨ⌠坠㸴圧⤪䐱ᡀ⦮㽑ํ洕祕㉕梏亗ᄾ瞣狫ܐ堅硟厵弻嚍䴻㮡瑟樛傠䡁Ƚ䔥᜕ᐹ淽╝ᄄ䒬䐛窩䁸ᐿ侰䥈Ᵽ急Ԩᰱ案灱Ⴔ绝ʹࠔངᡐ㊰皡အ⌦椯㏠瑀㾮砿㺆Ϲ݄▔ᶀ㧰券乣条昪⭢灊猨¹红䈷礚௤᧰グ睡â⒥吩ع㡜籕愙ⅇ㕛䫤৓暷娀䨊ⵝ䈻࠭᠄ᯭၫ憝⇬嶱塭瞌悋咇Ⲇൣ玙ਮ㰊翪眫õᱲXߺસ᪸㓔Ꮑ〝◃ጯ吳䱍悈ÉX䏀Զఔ᩸⥠禁惢㮨⤪栳ⱖ灢儆㡔緟秦ਿ榸⥐橁噣岧峇☾塁㡹ᶗ⇛˗ޚ෤ᣪἰ欞䐣报稩б㡟⡕ベ∇䌋Ыᗿ晇䧐櫁⎍暤喑䨋◪⢖䔯䅧᱒ӡ෠ᱷ劏㪾灭ध株娾᱀檽儘∓䎷֛燜ᰟ䦰勔嗢沧圬㐹屛㢗䃿懥䋥ֶࢴᅸ㤐梁口恥⌫婃ౖ俅ࣾǴ␏Ӓஔቄ⒢ఁ⟢妥㘯儹䑑䒗炽慌⌗СྂᐤⲰ圱⫢ᄤ椫尺䷣垤睸ሙ糭ܕ牏撏夨䤡Ι桦廱劌叫⧟コℷᴡѵ瑂᫮伇㮞槢ウ័爊≒撌ㄚ㻗䌳Ұ◂ᇯ坶⺁㺝䏁ᢩਿ籑⁦罀懠≣Ԭ༬ᤸ㝨侱⯣஥Ҩ☱ቅ档焑ᆏ䌞Ⅹ௜ክ䐐卡ࣃ੧᢭砽੄炚䢴ᆁˠ䑦৲ᆘ➟⢾散滙悫㞏㟱忆傲纍㳰䙒爌ᐧ䑗࠾戌䍹瀓搽ᇴ撁⃳⹏綨䐹牐ᙤ㮠䙱楃≥䠓㨷቟䡩⣏℥䊟ѵଈ᫄ℐ䜱⏢摨伪刿⩖墔ㄙ兆̶䘵໪ᙄ═礱糃瘤㌬Լ宸咆热冰ϖ䘞෺ጴぐ姡᫂㊥檮┸橊媣患ᇘλҚ喌᠉巐佱ᵢ嶦敶夵ㇰ埋ㄺ纟ͪ稁ீὧ姟᲎ኢ䣐֕⸇↩秛⅍帥Ԣ㣐⅁⨳䘿᷾઱犁旲砀優〉ᾋ庈簲㧣烉ཬ╇ⰶ㲜ᥚ硲ీᅴナஏ幤籍椣䃇欨㉏ᏀŃ垧粪儷䩜੐⢬∋⍠ѧ狺ᓄ➈䦁㷃ㅥ纨夿ⱟ⒆⃊Ƙά䜢烔ᗴ☸焾㢃朚ᆯ圂ᇮ疫⣰Ḳᴼ䖭࢟搠噧ᓱ止⼘䯑ᄽ⊪Ⲛ⢹㇢⌅䟂䁶ᬔ⚟૑࿂櫥㺨欳穐碜⤓ㅱ㲵ޜࡵ悰㌸䤁梃晤㬯婉硃҇侑廈扪箦瑆⒌⚗❱凢滥ࢨ傎牎Ýᢾ缇⎜䘩ఖᦴ⁘哀ℂ此㴭7Ῥ呴⤏兵⌂䒉໴᜼㗷ǁ碢撑媑✱槭᲌ᣒ纶拃櫿嗒ၩ嬨䄁娣砛Ჯ漆⹜ᢻ彩ㄷ⍊սບᒦ᧘杞෢㐛宭⬾⩂ᱻझ凵⊕䕡ຊႼ㝿ᆱ䣽䎤ḓ༶嗥Ґ᣺燵嵋端௴殼✨翡ಂ乤宖挻另桾ᤛ了䇸ݷဂ᧜㄰眑ⳃ㯤犪2湀⢄⣿⇂䐝޿਎—ㅈ威㹂獥徭笿౉㑰⤘५̻䐵৾Ỿ塘䞡༂⡆⪬ı䅔ၠᤍᆇ⌬筿ాᗷ优儁Ν࿦皖㼹㹑履⍫绕屴篽㗏桘⟏㇑䑃ᏹḕ㤹㓫沅尿ㄴ␋䘰䧚ዔℤ缑ق禧ၭ渺䅟㡶壩ℬዐ✑४Ḍ⨤䍁ᠳ෥έ䂺⴬䉵䔗憨ዑֈ乲Ꮒ㍸濱紲⁦攭ᴱɌ熾壼繣拼琟દᔜ⯍఑䡃籅㕐倴ᅎ撗碥燆䐏䒹ॖቼ㩤塦㝂厥怶䈻᱕ᒔ愐⡫䐟竈䭼Ể㹨庁矂洧䎭ㄶ䅏⊇ࣃ凼≮䔣௄᪂ㇰ禩篃狧࡫㈻ㅁ瑺愅৏Ո❔้᱈⚤垑㨳嫧屬̰橔ኗᕴ开拺䜿㉟栲➤灩㸲䵅㈨ᘈ歫籽夁关㴜祏ࠡᨨ✸瀩㠜牄㹠⢳ᡑ劎ⓡƔ∪╋੉ᤂ㵸娑ળݥ᪶ᴴ䩔㉭㣔冪ረ❽஡ᮔ⒤择⥠㙆ᮮ昱㥕屵攊৺ᎈ◉࿁᱒⦤垩ᘲඦ籯ジ嗹ᲗҦ竽⎃䚖ાሁ䛨攡愳㼥玫堆ᩈ࡫壇纃䊄⓾㒤ᇵڐ䐩尳⽇๪⢱祅㡫⒰冚Ӣ䜓猜Ნ㏘撑漂䍄ካؽ䅘抜䔚䦞⏾➰䴃ং㒤揱埢㽄ŭ԰㹜ᒕ擳爅፼♴䢙ᣢ㞴民嶃⃧疮忁ٟ䗈磙䤨᱇䗂䳮ᖌ⊄噡稂๤椔᜹ᛷ⪔ཹ嫋揆㫭ঃ䒒㭄䧩᪢祇乮䪱兖⩨ᓇঀ台▒䬂ᢂ㏤丩䝲˅殪શ楙剷擶䦂剚◲䯑ᠪ㐐峉㊳㩆ᕯ岱⑶呴ᔀ樗Ϗ剜ࡖ᷊㖓㗉ᐜ籛ԕ␾䕝䗆ᓨ䦓揂➺䷗榊₠撩垂䥄㥗᜺䥍哀䩪⥁匐◜䠪ᄺじ䍉䖂䃇䊭璸ⱇ橠攐⨞勊☦䷉ጒ⭄穈Ჳ⻅乬璽ㅜ⩲甘椾匪┮䩭ዄ⩘䇱ᤂ啅㒭⪶ᥚư棻焨勖⛬乥ᚌ⿘應⭃古畑嬺旭㉮⃭䥮掷䝟瞖ᅘ╡ᥡ䦢巄楯ڱㅟ媗⓲册吚⒒䰹ᜂ㮴伱⃲糆๭ڽᙟ穯擱⥟ጞ♪䶲Ⴚ⎈圉朲㯄⾬䊸㵛扦哘⦦⋯⠂䭍揣垤窑⥴旅ごᆵ䉚媆睧㆕历笷ಗ揫䐔䩩㉳滰য⸌♄࿖潱㨼搖窴ᒡլ∫㊬窂猋堩䔄桹䱪嵻廂㐔≩䦢洗宸狠広܈犔ହ₤俁❌ᙑქ䖙தኂ㠔珉婳䋅繣漾嵒犘㾁榿⎳ⓘ亮᯼㋗ᘡἲ歆佪✾㵕灶僇ᦙ㶏⒂保ያ䣏ࢩ㒃秥绷䄵慙䚋欸Ẍ㎄⑚䴀ᜦ㼤侉R准᥮L敔ᱩ⒳熖㏐摢䡕ᶿ䂘澁囂᱇䑪ᜰ⡍墘磴⤹掜架䩦ዒ㑧ʑ柲¤䣮沲牙ቫ㒮᧊㣋䞫ે漶㯔泑䑓汫㜳㍔劖瓮⤰㉊敕ඥᬆ⽟ㄹ䙓捤ቭ✾⍗ᚅೃ⦗反䐥䥦ᔚ⚠汩串ቇ┒䢺捎檚ᜣ䤿粚昞䱫ῶ㥌䄉嶢䟥䎬斺᭜ٲ唂⼍㰨枇ಹᑶ㽿ᴾ䋲撇晨冺⁊䚝畯熕㎬境㌣惦⹄培⑳ƛ⋭ኲ揭䁦Ⓝ᧴剬摁䵙ᚨ╌玤晲ⴤ䃭ʶᵏ檘泩楜劬⑾ક᝚◴䖡䁓㷆繩⺷ൊ沗Ⓦ㦗㏹⛼䵭៚㥴䈉⊒䟄硔檵哿ᩬ擯᥈叏♵䰊ᖼ└懁洍宇䇭涱橔噫ೈ奧㊊箞䣾ᲆ㒼榹䪒ᚅᥩ䪷塛橭撥⤮㍐☳亣ᱮⴌ牙௓⤆Ἡ厾ԥڕ畉⨊獝⚋仧ᩚⰬ礉粓ⴆ䂬暳͑ߔࣗ奯ˆ⚚璧ᄶ⽴瑶ƒ⮅⫮况着沝䤚ᤶ剁撵䢺ᢲㄌ䥉䌅↘䀧⒱济ᙲ峉ℓ叩敽䯇᱖㼌嘹㇒侅㑴㲷䍒ʚ㳬秬䋽⛎侉ᗨ㳼徹毓Ầロ窷㥅亚㒵⨌琐攆䮨Ἢ㷬氉搜㾇畨䶿筕㙽㲳⨁犢朂䬱ᨖ⩼沙ᦓ㛄Ꮾᶻ୎㡹㳒㤵猷⟷䴠Ᾰ↼根⚓㬄౯殽ᵔ干ᴅ㥈爷◃䷏ᕮ㙔妹㗒㨆ᯭ掼潑暋㳖㤦牙极狥ᷮ⟼綾♓包ɨྴ཈㹨㳠㦏狋│䨞Ậ⒇ㅹ䌜ஆ⋫侺歖๿師搴勚朗牗Პ⓼標㎒䂆濬㮷䝐庝憂稍猯曮䣯ዞ⚨䕙ᣲ㘅⿫垹䃋⺜咴槛玐搰⣝敖⑼復墘䣙㌗瞸ཛ暉㔁秵㏶昖༿ᨡ⑌癖枂䰩७᜿὞⹩洒䅈நᓋ䩫᥾㶜䴞噲射燮恿㽏⹴ಣ祴动ិ䵀嶾㊼旙焕圆勨殲僃ᚃᲽ㧛刿攷䮏ᴞ⏜䄼峲嫄㿩㰽懬綥㞇姝⌴礖૏掼␢䱩঒့歯涸浞Ẍˤ秀቗拇䩿ᒞ⹢䨙ⴓਵí枹ノ䆕䋭ՕᎾ☰Ⲏេ㦈嬙䨪᠄⡌厲ッ๹䌄䗻狌ᔁ䳌ᬎⓜ匥ᝒⰷ㯮༾惛皛䊼幯岜攫乕Ὃ䂇㐌熒分◪媵ݐʂ漯㈛ጷ暄仨剡㝂娙⒪場矫⑷彋ↆ⊽Գఄᙽ䱨墁㪼繥披⢳᥮ƺ僁湼拪䖺⏊ᙐ⦨᝱␼䛹揥㎇⏬䁰浈䂙ⳟ稉爤┘⨧ᮌ㻌潥嫲㜷Ɏȹᩉ媟㍯槭⑋䗄ᐛ憰䀿ᅑࡌⓤʗ咨卂䲔Ἢ䊌挰ϐࢳቚ᤿㒹ᚥ牑擨搁⤽ኇᤅ᥺ᢙ䑁㐆Ქ䑥㻨㲼Ⓑ籥ᐉ㝼俇䤖Ầ㐙❏䵸媎㖈稹斂攵呌ᱳ䭐㺉浮祼爩ᤓ䡢ሱ㼂勹⹫ㄷṎஶ慏慰梦妟掛摾产ᝎⰛ㒥ῳㄴ牊Ⴝ佐㙨㣖┧੊ᚒⲘ廊➲䴹澒ᾅ唪䜏睒穣挎վ௿䓜⨠嫒㸂梩䘂䶅敊౽ᩍ噼Ხ奔䩼宾甍ዉ㊂嫅䒪᪵稕嶱ボ冊⋃䖚䫏䝐⢴弖㬂罥䳝䴷悒灹烂沏˰稕୅᝻焘婔⺌梥湄⺴懯媱ᙒ碎䋟╊ጒᘦ⬠᭑❲䔉䭪疚塨ᖲ槧幼沢⦂૬䜪⢬嘲㹋ළ䫲皴⹎ᨹན煼㋏祓珀ᚯ堘廦㷲婩ғ璶経㉾䃙䦅䳡榖琖ឋ䬬寉㥴唉▪㺴䭋买䣏ᅦ拫祥૰晎⩡፡⭌䆙㓳㘵΅桶㣕皚㊸敭䫞᠄़倾㴛ⶅ䨃⦴癰ഽ⿫㙣劽奡ிᕠ⥕树㜇౹⋪┅手⁷峚ㅥ㌚㥁䯹᝶⺗᫾㎒猩斪㽆啋ᙽᣀ禁⌟䧧䪍撎乼弥㭲嬅᫫င乏塳՜煣㋤熭୉㪱䦈媟寇㨞+Ḻ幌㺿㓘ᙾᔆ斏厩➤⮏櫺⪑ઙ␪㏄噏䑺彆իጀ⨖獷៹侸偐┪瑉㑊୦睏ॱ䃛ճ棃旜䎀喊⦲嶶㒪嘅牊㞷㍬㡵潈䚃狁易㌎ᗖ⸛᳖䀜䝥㗓␇ㅪ䩵䳗ၮ㊾ᔲଘ啨⬸墮➒墵紪ƶⓋ࠳勖䆌䬐攻䰗斎⭯᭙⿪哥㕋搴㓍慵勐ᕯⓊ敄⪰吹⤑ᒅ⽨帅㻫ֆ捈Ű濻纋犯י㲘ᓑ⣍Წⱕ⹵箂甹穈ᕲ泏᥮擀ृେߕ䮠⢡⃬砵太ᡶ㹨ղ㳄咊⫰嘋䮰呥ⵢ巙㑪吵啋㥧წ汹勑恥㌓֝ሰ嗅ⷠ入͔䵥寪ڷ⛭ぺգ晻䋤斏䮳ᒞ⽊怆⁢瀅之ᐄ䵈ੳ磎Ẍ峩֪䯜哮⸒奕㿪禅擋୴䝭楱㳅庍䊥ᕹ劂᝝Ⰻᓩ⼈涡始ॷ曏㵸᫏▚⫝̸֖૒喋矌封−洵䑲暵୯洊᷹䖝䪱祮ૂ⠘⧍ᶹ⨒慵៪㛅䝍ŷÒ㣝墖槢⫒េⵌ寵⸊罵㟂僷㻉塻ۏ疛岹Ԭ䪂堚⿼張≴嗙㱋☶淫汴⋋疃泫旐每ᙥ⻪嗕㼒凅糊各ً⍹惐疉⫋☌涶Ⓓ㎘妹〒恥▋熶ي㕼ᣀॣ斄׼橾囥⡼徥⫬䭉惋枴◉絾曔㖂䬑喔橴囝⫢忭⫝̸瘙׋直Ừ㮺嫙啚櫳䗦⨼熣ࡶ庅㻊紵ϊ╵婋ᕽ䛏䆚瞏ڔ㋡旵⡖屙⠪楕䓬䰧⛒ɹ燤আՠ㸻㴥櫞㔧揗䙤ๅ䅓ገ䓪扸䓂樼崹慲㎴⃩䣤勢嵽ը✊䪄痱⦹䧠滖✡㇄䪥䞲⤶ំ㏲叮王其ⷍ獱ዉ䶆劶㖮櫹喿癫敥㰒妵ᒊ筴㡈ㅼⵓඛ⌏؂䪭޲獕ၙズ䖵峫۫彨⩸凱疌ಫ㕠氇ᗈ䮾嶆↚悕䦋䯴廫䭽⫆䖟䓇▜狏⟞⧝ᢽⵒ堕䩝͙痏❵㫞ት䫿䖁஻⑳ⴇ⚈Ꮜ杵滒矷綫ⱸ曆浲猀敫⮨唭⿲弽⏼綅㘋䣴翋㥷潛㵦᫷ẛ母ᐿ⹁媊ぢ䁥࠺憅盩嵻Ὄ䶕⼧啽⭰㑗ཡ孝㌦䷹羋稆៉Ұ烜ᶃゲඌଈ垰涮嫱㸚䛕煜ᅆ⫈⽏䛄綋䫂㔭⩏圑⮡儱㽚緐瀲㓵ᓌ崱益涃笞മዯᐧ⧠圝㡚畩➲捵⋌Ͷ䇘඗擰㖧䯡埃䧸凎⸪中熋⿵᷋⵷ۆⵢ᫈斧欻ᒏⶴ堝⋲凵䀻篶㩍᥻⍜畤糧▄ᮽ᜻ⶔ囜ⅼ熅ো矷⃈恻˅絵䜟ൖᩙ嘻企名⿔䆥澋标㙍繩䝀卦䊦৲氌㛫⥒幃㉚硭湋剗ረø᝖፣䫼㗠੘啄瀜冽㢺嚕祫睷࢔䑴ዙ΄竧൜ᮼ㟚䭑凞て厙暒䯷ઉ㭿竜㆛媾㖸⬂哭⮑媦⥊吕ᓊᙕҋ磱姙瘨㪪ᗕ઒嚤漞奃㳏᝭㞢㵗Ϫõ糍䖀ⳤ䵢૘唳⽞勁匚擭୼㟶仫ᓾ㽍⺐媢ᖻ狥咥⺦吽㬆涭්๗㊊㣰绅捪惐㗧ᩁ嚼榥吃⸶歕翂䵖巋ݻអᵾ㒷Ս䍂㟖⮙垅⿆乕牺乵㿎䩾Ô㍦䛠⵺ᯧᗚ⾠幪㪒渕⨊㥕⛍ᣵז浧櫻ᦶᨺ㟩⫹姭㥲糭犺䷥䡌ᳳ䋛୧䛺䶆ఊ㟌橅墅⡆玹箺瑔⦎᩼懚㹶㬔㖒㵭磆⥚忡⤚䌭ʊ橕俏㥲˃䎕竎ഢ嫱㜄滖剋⦒壍ᇒ᝖ઊ峰缿ƍ曗㗪⬖㑓⬖哋⅊䫍┪廇Ⓢዼᇑ厖圆䷡᫈啃⾉婣㵦䲕溻兖窉僷্卸粵ඉ欧ᝧ⺋ዜ㠶䊎Ŋ哷䟎瓋⛄ᮔ笝䴾婪ᒫ⵹垞㍶䋥ಪ䧔糍⋰姝ஔ㒨洢殬ᔫ⪍健㑺繍ދ᝕㖌敳嗅㵾囏䴰攵噠榁塪㫪瀙婺伷䉬ࢴ凜䚣暶ⴱ帍㚶樥娅㎦䨭坺㷗嶎ૼᷔ⭫㜕֍嫅㙌ⴍ唕㯖糍⑓⹗ᖌ୲㧙㎒䌋洼䰐㐤湅巓㝶栕橊溄㪈曲秋暖㜗且媳听渌嵥㞖䆑せ⥔嫮棿拍喐ጎ㫀䬩䔘熜枢咸絨⼋シӯ䉵⡿∬烦畈䬹䗂⹷⛽㪸戠Ή夙㦯扺卐䦚䳡痤籐変䭇樠Ὤ浅᝺狔ↈ඼䫝ᙸ皩⷗完垒ⶉ妤ⵖ叭上঵㎏⭱㗃獧୻◠犗㓙⦝ኳ⁏㺅Ⰺ⃗礊㻸Ꮭ⦐伏涨⨱㜏⤞啇ⱜ玥䍻浦湌ੲ巉ᦂ伃嗪㩊囵䧶弧⍮捹亻䢕䮊ỵ᧗⎂܊淓疋㔸洭彪⣮槭氻ή授仰奘窔㊹ᷛ⩂㠍⡳偣⥮琽怺བྷ㩌穁㫙᎟暧ⷐ᫙㒄橴壎㔖琍⅛ᆔ䴉⵽㇄媁ڰ䷉娭㑎橕垇㖦候䝚榗ᴈ旸Ç奺今Ế㪅យ滳嚳⃒娽䧪浫璍䳲዗㎝㛐涙᮲垘溫幛⿶穥㬺ⓔǈ᧿䣅箆ᛃ丏媑㚞櫁ᬻ⦎操⪪叔ᾈ姶ᇚ➃⻈痃ᨡ㖜㠇ᛛ㑲䜍绂珕⫏⧾ǘ孭溢嶗⬜瘉楝假㎎䕽緛Ѷ䔍竼㯀᪔囲䶅㬬矌⫉嗑⢖枭宒஗䖍ϾᏘ熉滕巩導㑕滓哷㛮知旻⛥⊊㧳ৗᮟ⛦⶘檦㜜泚峷㼾殅ᠻ徖儈䈶ᯐ╰⻸䙁㫗䜸榾块㜶啽㰺ヴʉᓷ⥜ୠỪ丝尅㓴池䦮㞾籍᫚ǖʋ᷷⯕㵫溬᫘篆❽⡇噶⚶搽㩻└ᦍ牷ό⺛滳甥⮎睢㘓壯㤖峭ෛ⬆Ȍ竰ᑚ⾁᜖淋㨠癞溻塋㏺䇭埻ᇖ眍⫹់捣弘洬ણ㚲漧䬧⍅╍䢃哔泉ੴ⃌⥾㛣┥孉癐椛壛♜磭ᵛ旗禔䑱櫏䝿漋㴪੐㗻栺库ⶆ紥䡒ᷔ㈊盶矍歰嚬⶝㒬ᔒ௻呿Ⅸ懽ㅚ昕刉ರ城奨✝ⵘ篎盇湶呵㳲囝抚㧖㗌滶珝䖎嫼嵃ᨧ瘻⭔兓⠎硚䲺ၴ竏׷櫈ྗ囜秅笄垷溗卋㓎翽ᮛ⌕㸈໸濗潿命䔺寻砎䱭奿⚖倽沛瀄洋⯵Ǟ极ằ紽㩩瞯漌嗛⯝ώ⎚盔䮉秸㷂澟仪涆䇉噭澇崢㎾䎍௺औ䞈߻௎筥㺷㸜媯琷漭媟㱾籝㕻䷗」濱濍湺哨敪筴琿悯及⤴槍ᄻ宸ǩ⧳毝极庹縚欇瘡⺡宕☢堣忚圗Ⰻỻ⿉㎓㻏涤ۢ咭⿝徟⌡纝帻἗㜋㻸᷃箐䇭楅筻㓿榗ắ㴡拝ⲛ䬕晵⯻睍ᾇǥ姱穛ᔜ䮯噯㽖卍ཛ.㔊⇴ᯅݱ⺽ඵ嫘朷⨃ᙽ⾬恮Έ䒕碅䐊⏓嵣㪪╒ᅚ凟䈊䳽⹇୑䱪ࢵȹѝ滍Ꮟ㫕᧹ᵾ䏄䌑Ȃु椕㝠儭昱⤦狲㙷ྂ囝岄嫾皐䱉یⷘ᩠ᾱṁክ怦䠵ѐ愞̬ৰὠ沱ଔ╣Ӕ†㱢ۭ㵹僺d━ⱱ揳睚ਞ㷁乸㵠ơ㞣叹埁᭒昷煪䄆慐ⷨ㥽俗≄⮹䔯緣ᑐ䒢儗∊䐚焊൬ᮒᘱᐐನ埀洬ᇢ㡘⻛掰ὲ疘㫁ᗚ䃨㤯䄏ㄽἧⱈ㈼Ə吤ᄊ኶瘈䮸⧱洊䬐爏㛚墧䲗篌沨䢋扚倳ᠳŲ๲⨧А潰ᦒŊ②唤⒬䤳ῂ'炑䆒˄Ȩ䗮圿ᆕ火慚⅋Ћ寷烽懁᧾ߞ༜᮷ⓤᑁ橞奓淶⃒剓ࢗ࿓໚Á၁䄲⹄8᝸㥅ㄹເ䟊䉓ऩ䑚㌴¼䙅䔅⋎垵᝶⍼ᛑ⼲㐾矿ᢅ㖵㮗撴䇀`̬໌ल㍜亸᢬椢ᒫ䠦䴶ᒜ夜䳥ຨᒴ㚸婱付奧緥ᄖ挎秩⣪凕⎪⁕๛⋴㪰ݱ䐠㵧梓涗䉔䴡ሴD䢎䃗筈䛩ڐ氲丽悜港焋㪠撋意玙ᤵႸ䇳ࢆᣰ䐁䴽⾦熮ဠ砇碇࿗Ԣ┤綦੝۳ᑳ䙄⚃瓬夯ᆳ施㒆៍初ᓉ⃗䊵䃽拡Ռଠ亹窡っ⠌䁄⼰炎ⶳ䐱༚—㒔̘ᴠᛀ䍐䰢嚣梙惾ᇿໜ㍃ེ䓬㉨曚䤽嘵᦭旰/扬㽢䚱洽瓦殮煌㨮撊夤⁊䂔Ƥ⨾Ṝ㸊ȓ⢃஧敀⌾屝㔧㤀惍Řŉ䙎ᤎ墠එ掕ह漭䈽剗⏅籃໗⃍䄕ĸΠҜऴ⫃᳀峢䑤懼撔ေ燀␙䝾䁤̑۸朤ጠ缰↯ㄊ幟儹栫䑒惗䞪ˈ捄㺸獈≞痧ଊ寋♗⻆㩟燧₠➠亡ᣠฤ綿઄桇紩悿㸀䊂〲৑ై☰ǁ὜䀗匩䦕毦㡬䱣慘⒙䅛ٸ捴⟈⦨抰޴఑會䩆ࢷ撽⣣⊔,;I⇂䌁Ẃ㔤罸☀穆瀡䂿ἧ劐偋াଌ⟹แṢ㶢ྩ挠瑇ᢖ焻ٚ⻔⓷႑፛㶪ßɂ㝽㕩河⊥ኆᒸ兞䟡६䁥ᨊ➼₏ ؠݠ⠨⠡柢刧㜨䠼䨺偩Ӯℬ䲡Ṓ㣤瓩宰絆㦮ᠠĮ撗䓤性ᎂᢌ䰩᫣左∲䕨㝆ṯ秳Օኈ矏䆵౨䨢ྨ斀ᠴ檮䪃ᯜ璯⨰畕䲁㉆䨍ጲ緼䶹Ẵጠ੉䱳㣆७ኹ╟ి⓽৬卆♀俭ὒ㓨悐ų硆ɋ઻⅖⪋䔃䦼␇ޤ侁᤺㝴犸ᡳ䕒㹮䊿畗ᝠ9ᜉ夳⯝Ἤ䊾㕟㪀㔙ࠨ䃞␉ᮠ۸晰㾀!檗偛ȅᦛ拨敤ᭃ畓⽡剧⒤䢌⌧䐸㍊၉ᖑ櫄娠ฉ弃؀堡ྤ楖⤭ᓯ凄⌡䙱ีὍഠϊᨎ㋧ژᘽ羈毿╆凋䳍䞍̀ఘ෠က⥁憜戛ᦸ䠯㪂‧偟䀧稹ᬊ搘଑ᓴ൸嚇窠␦⸨爤ᡛ〰硢栍㌓烀O侹䷭崣ᨣ伩䱔ⳇ㾵᧪揅ⲽဘ↌㑂ᆹ䒠㾡㳭妿୙暛䴏ᧂ※憡䵚䂳Ґ繾≠ᥠ產戣䴠呀⳾䅁㍚灥上̶㘿剹米ᦆ垁斺፠嚉⳱ႉ㖊昬ֺǖ㩸໹漀嗼们嶻㭘圢㣫䨋捐nݺࡨ晤᯳秧侮ḽ㹖窎⺠?⦓䟆䳧ẽ㌼檜崛槛኿⟞䷍Ḛ㱀 䰠₆燮䶧戮媛⍋ᇍ厧ޮ₄䎦㼂႙穨⒆椮ᴣ坑䚀栶ᨌÇ䅶佪ྩl悑䄀抇䈢䦿㛮⚓ⴉ⺍㐕㲉佄⏆㴽ƹ箃掆Ⳮ䶸獙ြ峯᧞㐎柹㨫Ḷ㩌綹䓓ୠ勭ν劢ພظ㨅㎡᫃䰺Ṙ㴓䞙䋃Č傉疽徠㚍壧炃㏆暌䅟ᴆ㖜櫹䲓宆փ涽⼏࠵္䀽Î曙梪愖㰠䯹侤ᾆ绯᾽㽓柸ᴌ≏猱柕㜟ᱡ㧼珔ਫⰜ桌ぺ惛崻ࣥ燁Ꮞݓ侇ᦼ㍂໙䆓㡪䗮⃓块㪒崕຾厔㨾伎᱆ࣼ繈᧐ἇ㦯箸榺⪘㵱䘧ጳ曱丒毋彈罁櫖翍㖭挖㡠䲽堩瑿惐學䠛䋀ĚỶ⍈礣攭䴊僾㯌䮞弐絏簔ฯ楆孠憄旖]侔⠺俶篕䃳ۜ㴼߿疐ᾁ宽㧶䀫秤䭻㤖厊嵯爾䗆廱椬ⶆّ㉸ᓥ凡猷ᙍ৆壜纘ᥟỆᔯ筌瓿঻῿⚾暕䌦涕嗊翶῁⍧磿௿᪳盺槐ㆅ㶶玮䋛擶᰿⇵ᱢ崔⌀䵺ᚷ欧㗱ㄠ໑榾⮹䥍ባگ㴤ོ彬䯑࢒⻸嶷徂歡倽弛倕琼羹㋄ዱ䇵淺篷㖖ⷁ叀毝ଣ憺氭䩼泚毘֛◇ⷜܶ尟刍恒瞯⢸ҷ⍍ቺ冤㆒㌚◱⇓ᛌ⿠ࡹ㑳㛎瞝ᓻݏ⯱㣑妕匊垃̯㮃畝桞唟ゆ獍绛ⳗ堻ೱ⦒狣ầσ㪙㚑䣢㕴缱䕨丷䥣㡹!ᆚ嶁㨑ఞ♠wỄ㰴曙欪⩷ಮᢺ絓ᆛ峮ㆶᶙ䠙䚝熀ӂ歬滨唷粭崠㵛榋▾ẑ១⍜嫭氠岅橫⦷ஔ㉽审ㆎ㌏昕䎖᝕稡橉シ⬎栽緺ោ㱻綷妋喡昚䮻㎼坸ᬓ德№杍ຶఇ㞺䓗㦆ዦ㝑Ⰸ偅⸑畤䵊搅瓫砣彏㉾⫗䦕⬙囋⎾玪ⴍ⪳′⩞仫刚傖瘉䇾⟞૵䆠䭉竮⾢嵔樠挵卝ⱷ⪐穸ᣳࡄ⬌▵穲䁽ⵒ偑㜒故䟋㥶彌ᕺ擟̾㋪嗥䮊圪ⱽ滺僱㵖介烷涕撏◽ඓដ旘毧ᛉ瘅涍つ㳾媋䮛㝎⧖暈疟ᬁ㗫⫥堎揜契㨊繠矋櫷㻏⬇擐֐ᬂᬀⰕ嗕⼠ᮍ㕲揕杽⻷嶕而❀䖌櫠滻ͣ坳⽺彭㥭ⵙ嘳籶姮ॽ幓憘Ꮙሉጨ䩋両ピܐ毉砃ⷦ痶㫅统⺀ऐ␥ଠTႭ㱣栭΂唓䧧歗䞓䶕℣㟢戁矣ၗ{㠣络䲀ܒ䨆厽⧐溡宱㻪晤ᐻ⨡䏬䀥䇑⎀瓻׼⭳䚰汷⬊䑦洭嗳ɖ䒍旴楖᰾X぀叵時ཕᬃ㏦碭禨䬱噀急墦ᬤ䀣䑓恹曠⃨ݠଠᗘ⭋㟝檡Ᵽ㪭〲砬a䒹晷䏊g඄技ቓㄸ劢䳺᧛⎐┝෼ᵤ嚤滅ᶃ㨚灭䶠湗⥭旴槔䤰ㄨ䘎吁ޚ倈䎓㷆桔ࢻ栠侠Ɫ墣ㄮ扔䷆Ⴎᄄ浬䑳㞸˩檰啖磂弧㨪䨽曰㑽ᯋ怬濉乨߆曄ㆻᤱ⚍┧᧟Έ甋䇲Ï噲涉夓㾆槉欪㽖ẍ时m稺䬟඿ᬵႺ渑ᲄ㛆祍絻瓖㈢狸⎪斅呁䷯ऐ晆Ð̑ࡶ粍䖻䫆ⸯ⪼㇚ᝣ圛疥挢឴ㅍ崃㒪ഠ⼻翶䩬庽デ⌭Ή㠨叽㙔滅怓㶈͍纻°惬ᑽ㴡ᮌ⌬呱孒ᆫÞ忛ぶ泭枨዗ឯ຾乑⮀盶清宄埳ဝ彤ᛴ旰⫃⟡ẍ烻淚粜໨と㮲៽Ņ嵛㕶濍䃻毗㷶滾䷒㎃盤淏尌᠆浼ṣ㜮愽䐃䰠侯硻凲➂䫮碊㭍㝳ೣ岢歮絰㱛扖➏ⵥ痑㮟圆ⶬ㯬䛑浝年ம暍䈻ῖஎʖ㏑ވ䠸Ғ㭋㜈瑫嶇㝎帄㋃ⓡ甍䑿♔垚ᔇ⸃寨癙涽姳㷮欍罋㻉㰡ᐪ䨥搤䩇灇䢝䞱ತ঎嶨綱䃻Ɩ塂嚠⼭䞆∦ҟ䣐Ⴣ⇝徔ψי厰ᾖᾣ᷻㯜⸻漈ᇟ㮁盤ポ彺Ў涴ঀȲ̏悠漠ⶂ桒㷚䢱的⏠Ư㘂н瓻粖嚏䌺Ꮤ掃⻪帇ऊ䅌s彣㻎笠㋛Р猊槼淝宗܎淺⯏䘻渽宇㏎晤❛㰸܌㔣⣚ᠲ[㡓㬶眂≂ᰔ㎎挘შ算檄皹篘箖Ỳ摜筘圆渂嬷㽲ᷝ䁛᫗㗴ᅌ濚ހ爩币簆瞸⋋弓㝧㏠⧛搗斍㫺矙⮍ᛷḔ㭦癆房幀ɞ殤ᗛ昇೧ɥ⢣ᾛᎴ涡㬠ǅㄢ戥ሥᐤ怽⁤䁲䅲Ʉʖ㏀ѝ䯀ተڣ䓿䐪咚䘸㸜篋瘸洷崷↞椝椛渖⾮⃕悚羊绥ᖬ|䜘汓嶏㤥岣焻噷噢濿ϝ吥栰ᑪ簌䜦ኾǉା獍䃛字憠緸漧$扅ဪ筁眿䅪ՠ疔}櫀⩠忠䏸䢭ȢЯ巛審٣潜䀯㎾憘✧⠠劣ἡߒ爳⛫倬篓偰̩堷䀞漽䬛䧧㢕归㇛ℐベ㷪箌㝸⫰㮷◨ợ攧㖖痷屚牘撞䇲ḕ᯶傸ị疀疶筇ܧ䙆∍Х樣៤ἃ嶡ݢ໙¨㹐矡汣䐠म਌緿ϕ?䇡撕⃹ྒᶨ柄΀Ã䢛楱☽泹篐ㄈќ䎿ࡪໜ⃨㵵๶祣䢛༰夽㑜ㅓ儏⇠帊䟮䅤Ᾰ㨷ㆡ竣憛嬯⌈籘䝘焖⼚㈑䞒甃祦䔐皞絑峧㨮⾘ᡜҙ侜廨⎰悌࿴摤㬀瘂ṃ些畠㤿瑙⸣⤀⼐䁎⁶䃖湲̄㐎獭疁帮亍䱘⒜ᄟ凯帑޲༇ͨ㯈爾玘㫐Ɩ婬务ߑㄘ⼉ⷢ㯃༢㭌㢐煨ৣ䎻嘵䬽旲⊭✴绯爔揨亮濷䇧攜ᐨ᮰࠱儾〢粮9塋㡵⏔ᦻ䎀ʹΠИŇ墮䱢ࠢሦ┝ᠥᐛ惴伳⋲㩄礠ଠ■嗡಼䌧ኔ戤塋Ꮯ琌瞾滶ᳮ㺎穉憀涯ⳃ䕙䠦៿⡈䏅⁃㙈ˈ㰚༖棍挀店⯬㦣⸥宋牊Ꮒྈ侽ʂ೘᧐Ð㇡௣त怤焬!げPƋ瀆Ժߢ廰ᎀ你搡吗䄣အȦ栭焄ᗝᷠưǜА⾐玀ဣ産ိ吲恐ࡡ䉮㜽ᵙ妬眹籠⌳㇡㮣䂦ᦫ焭僺㏒>䅓᷋ʑ෠ൟ⻐♁አ䭚淘✣栩㏜栀∇䐔㺦ֈᨨ㏐獮恱ᑦኗష槰炛ヂ书⇪㡴祄ዝ䓔ᄠ滁฿㑗甕᨞呓⃵仇ᱰ䒗Ѩ۰ᒇ磯榽䴦᚜㌨䡕㐕枆䃆浊١Ġẙ䱨౮嶿ວ!嘢槨ࢌ叄皽ẋ寶Ƹᷳ檰嗮ֿ⡡᪝Ȥ恝ְÁ伲慨䟖ྐྵ浓琇掩⾼ⓦ纚憒朆Ћᬵ㙑Ὅ寤༠࠽嶕䡎猈䌦ဩ̕਀ඤ▨⾰幒᧤皠༳懇᢯᲼䥛犐ᔉᨯූ⟘⼩ᶰ畴ᾳ獇䅮瀣ՙ劔縼䘝ᐁ䆙ᵱ㩂瑉絴 廯䖣ٸ䪚䨬T厽䜩نˊ㧧㧉畳盇翡℡ⱟ❒憨䬚஢᜶ᠤ崩㦘৐ᘫ娷⑎Ѿ㣹漮帵ἃ䢄ᜫ໱᷷Ⳳ㛤 吠౏䞍՜堭ਾှ偆䂷䌭᾿Ӑರᒣ妄ⳮ枣喦窥䌇ؑၦប乛Ẳ㻂羲Ǥㄠ異㑌㬥 抚樝灲すᱱ㩲甈ᡋ濨瞰咽◻䠃⌊ᗾᑰ垑⸸币㣂穬綫䴷⓱瑿奟禙攅䗯Ꮾ孬乢廱㿂焊᜝漷ก籽╝Ҝ唊ഈ䯩嬿㝄忥墨ͅ槩硇㘗堍᣽ᦗ匐⇥䯄垲伤庤㺢眠ͫ掻㍏穾⛞厤䔑搽ై㭍瘤滐兪Ǖ焽侷⺁碼⫝̸▒䔙ᗧ௪⟂ဒ嵑㼲ࡥ擋朷剎繼૞㆝攍䗹毛垔⻘幕㽸矹澫着ᕏ浿移঑唋嗴䯴⌣⼮依孋㑪瞋亓槏⩽曘ⶓ嬝㘃て専絃Ღђ珖暵盷埦ቃ䫢ʩ㌋ৢ搣堀შ尥㣢筵畋䗷ߎॿᣘ଩✅䧷ఒ坯⺟Ý㧊犵熻畇⿏䦏᫝㖓ᬆ⧧⮱᠊伥汩㹦㎸翋沷䑖⍾᛻⎐✊㘟殹✨潉濆᯦纭縫塛〡ᩂ㇞㟝䜍圂Z᡺溲履᥆繸ᚻ恷寎畿ࣟ▕㬜䷱⯗垶瀎峂䍖痩疫筗珎ൽ噙玗ᔎ෠ᮮጢᕾ䄣㤶爭濋硗㩖恾௹姙圞Цி㞪湢䉃㶧㔽歉櫷㛇ဣࡧ䲕䜕国໔矐ƨ治㼙഍楋䍗婎⑽ᷞᶗ✂淵ᯒ垄潊巓㳎秭摳卷澎૿Ӟɕ欜☐㯙ଲ漦幣㱇㴭牓溗敎浽揟⦜圎נ篎㝾ᅠ䎋㣼㯍溮甗⎎䓿玧อ䌐痭㮳坡⿮康㧖祵纻䝗竎䳿埞㶚眞巡篎㞾滽⌓㰚籝痛朳憏耎竚瞚༔ؐ揫䍤嘷庽㪀町ṛ夗Ѫ῿矻ࣣ$ᠩや睭瞇嶇㸧㰣渠⠯㴎⯾糜រ㬘巵寫埬濎幱㿖畽焛揷㐾啾廚℘眛䗳㯿埑澏怛㾎簭歳䢗䦏⌏◜ԄȄϦ௏瞊⾜G㲢潣稧竗⼰㪠⫡↟䎕䋗ࠆ孽㟌廹㿒礅濫玷坏␏峜ᚕ䀱⑗䯘ྋ濐㾳㩎翝槰ᡷ䊑㇮⋞ርଗᘄⰤྻ濾康㣄ᖠ໋癷ᣎ慽璟ន㬘嗣宯坔滌㳛㻊窝瓋柷ఏ囁⿙ᄛᔗ痶䃈悢滻忿㨊癍絇㽷ȱᒦ㵚ᔤ㔆቙叒Í位ὺ㥄މ懳匰毯☏価⤦甓囹⑂❡侯Ẅ砬瘉獤ࢇワ咠⍚䚔戹ᨇⷎᮩ仧t穄ۙ絓妇⟮乂㝘㔖梉叽➺枭ṋ᱖㦼穹淇睯䊐Ꭱⲁᬮ䬼积㏂ཌྷ⾝ᾉʜㄚ暧克Ŀᶎ㲚⮕⾎嵢枪⬳䆘ŉ㩒窥秉䛯䊎侘ጦओ.旣䰊㹮⻵ɨ笁ཚϫ沯浐啠ᒝ᎔刟؂ߵ࿑⹔㵀孑篃繋䎯ᔾ寿勞ᤕ䬛⏮⯨嬶῞㳓㽡羣滧妗灿㡝巟㶑眀ᇷ専ཌྷ滜㹬緃඀ቿ㓛㧠繝濜ސ缈ᐗᢰ佼â㰺㼱纵擳碁墿䑋抝媔␾樑椴佺睽᷾㳩縳护Ⅿ৮ᠣ犚ㄣ䨔ᨑ极⅃ᵶ䗉糙竇䣏哯殽㪘禑崗᧳ࡿ柲彷Ẕ缰ݹ睰཯╿㾿歜ഔ洄㏵ៈ◟ᅅΊާ㓳涳扏䰎犿写ኣ愨㿂尾眤瞦忟㣔৓甋勯‎⭝翜㬙戌⍁じ寻Ἐ㻞ἕ禩愇僈޿⛼纙㴗稅ϱ簋༸ḻ崏㱊睽曧是琏⛟岞㞓㼕ఎ䷵㺶廑㶶ǥ癣恇棗傎䓝畟Ԟ㨘樑扪⾳䃠兺㭀³溷副朱亿Ღ㌗㐵䰖➮⽽䙈⎒羅琉澷䃏䗯䋝㛹⚕⨙Ᏺ㏁澽㠊㲆㰜糳癷罯տᎽ窟ᚙ嘆Ⱎ呙⽊彋ἰ囵狹櫗揃㜾抾绘嬙䘚毫↝枅ᆲ⎮砢㐂ณ䊓溔牓劘ਪ埱湊⢚⃚烌䍊纽禛瀫䊓惧㛜௻㾑⮀ᯱ့⿃滽㽕ᰣ炥斐ᱳ䷎珿匸ᢕБ༕䁚᝖⾮㺨筙癫旫宷殾㉝㳟嬯伈瘘៿佅⻾㽻ᤙ琫糧幷吿䩟䎜᤟稔ᡩ䞸䤋憡㷈磃画户檯ȿᒞ毙ᾘ世ᰗᯓ⿨忳㿈䎴琹璧䄓˿᷿䗝檒☘硄⟫澵忯Ṕ䇅種ặ揇⛿章実㪑娭䯮⟮⿽徙㼴硼瑋穓䘏兿⏜檙ᨑᘕ吙㐙潍ᾋᲞ籵竛縗猏槯櫟垘㚔ᨙ姬➽瀐ᆵ䄾㡡๓簋嘗ᅞ椂羟ޟ縙ۼ࿚ࡠ㹱㽌纐笘牏揃ゖᣟ榞䀦Ȝ䓤޳៩㸫˅箇㒓攇墯℠቞ㄘ傣㨇ࠝ柼➪—㽘繃焵礐ຯၾⲝẘ澜爍ᗣ㎽焔㼊絑綪禃昷弗瞎塟ᷝ䌒氊ఁߠ徉怙廗䠌熈ᅳ梿䟀磞ʚ᜕ᐆᨉ២怄幋㶙硳紬९扯پ檝劜㪚渃樛㞿⟚㼣Ḵ簍牳灷奯得ㆾ⪘⚖㐜Ⰴ矉⾥亅㹪箽猗懯挏㝞喾崘ങ帘㐖短怍伜羖㯽琕犇䄇╯㍝⇛緕䰙⣩揁眳㾸㳡㸞硆渿乿㦔䵀四☔窊䇮ᯨᙸ耖䀜ᥫ㒧摧槯洢旞⺘᱒Ⱋ߼䟼ὁ師嶦硑禍曏䠇剟ಟ䤙瘖䈐䠍䟃ྔ㼡㲓笙眻招伿㐏僜炘✓ฌ〈濄⾳Ặ㾣紁㴠ᚏ师㞯摝Ϝ儔缔ᐒ澹΅⻂㺺㴹絻箏綏州㞿ᮟ┒昈矡➳徽廙㶽縍炇瓇意寞ᇯ漞㢦ḙ瀂埗忶㹞紆㮛罋柿熇䝞䯞喙縘球⯨䀟徾㻭ᾙ篵煁狤ڇ䍾侣ග渣戸㼊炎ċ䃐ˇ统㖿瓐₇㠡娝徙熗ᔋ࿬栊ཐ羰渳羶硇痷屿ʟ倢㶙䢬礹牅傋⃰㹒籂⺏竿矣燗ڟ碟㨞创栚渇࿢垝䀁㰭碑瑗瑿䮯擿䘜Ԛ␗丄㴘侭㾲㿫縗㣋㗿恍䱇纯㘟慝㹙怍忲Ꮂ⠟ᄀƏ؁磮祦هᐞ栞ホ砚搇俵ᰍ睃繥絫禿繏盻擟䡾ࣝ栛䰒䘏ᰈ᮵ࡕ羛⼨ឃ罄箈强缰὚罫罰ó缪⬤伲ᡩ႘὿⼫羝࢘÷笤彸༪彧佊徉罶徛ཾ征徊睆徃睇ཛྷ±彞ὴ澙羘㜥㽉伳ཐ䞟འ眯ࡠ睞⁕㽠罎⍆º极㝞⁎à睪ࡉ偈桠睬坊࠱极㝸佉⁧བᝠ瞈侁㝋缱⽠睋缨偡Ïࡨ倯⁉ₙõØÅē䅠睕É ἠ❠瞇ₕ偠瞎EµĘ㍫Õ㽦ፋ¹ࡽě®⍸ࠩÅយ形澘宁䠲漵役Ἢ⼭彣㽺潺⽦倦潦⼷➓㽣彍ᾃ往杳彋㾀末彣ᾋ徑⼱潗㾓Ἧ㽫Ὁ漻ό澟㾌枖É澇Ἴ材羏彨缽⾏ἠ役㽬猿དྷ罰彷瞋捺ྚ䢔äº⡈彤㾘㝽罺孷挦䃬Ù㪎官႖罜㽝㜾䃭孞䄝坛缲ē㞒Ç罶Ὓ㝏缩缸⽯羖ἪÐ㼯ཟ罠㝕❠睰䄁㝆⡜፠眲恐a࢐坠瞆坕㽃Çႉē傅罧眼捠Ċ䃙᝼ੂ⭁䃀析Ä㽸彝罨ᙧ䃭ࠪ⭋罝䞞䃏ܤ▏䃀桮݌õ眼Æ㾁彉䄑䃖ᾞ弢©㾎ί缢ཪĝ潿羔潥羕㽋䄔主䂨㝛⽌ވ㞃缿䂶䃹坖䂽箆匠ℋ⁀₤᝚ࡊࡿ䃥䝚畺ࡈJ₤὜彴Ἢ㾔Ὂ㽖䑲彚㾒弰⃰漢ὡ罿䡶㽭཮彮㾛か‽䞃❦ੂࢊ憁㼩䄘ℊ㜬圮彂傚徆὎㽻㝑罻ྂá弥䄈⃦睑徊ù坺Ā彴₼⁕㾁⌿ၕ㽾⍁Õ㾎征㝟➓®ಁ㝩澁㝻ᾁ㝨⡖þĎ圯Ù஁䡙၀㢁构嬳₨怱⌵᡺䡦✫ཅひ箎.౼炈塑䂜ᶘ䀱⍒朧₩ጰ摡䆘傟⁹孷Ϳ⃬玀筍㾝✽㽕影侟Ø你䄅ἰ䃝弭ὖ潸䃼但恝ᾓ弧㽋彇㾁潷㽎᭧役澏㾌杻ὕ澛ἥ潜䂨缷ὢ䃟彦䡍漲悿ἳ朰㽄恒䄞Ὡ佃₳漣杙ᾔ倡౫杆怮漳朢䢖捵愛㾞⼶ኑ桀¼₪孚₦⃢丸彂⃢ޅృ惚策卓梋格従羊ޅ఻愌弤㽻羌¾₡羆㽧羁羉䄕⃄澗罎ὒÙℏ缩佞㜺Ë睨㽹张睏ࢉ潇ē㭰ࡍಁ㝎⁧㭠瞒䝓ܳÝ‽䃏ࠫ¬罳ℇ潘w´❞ę村¸ၹëR桲Ⴅ§❤Ⴕᾁ㜺潑¸罠睎⁽⽞¶჌Ⴏ⃂䝃ὧ⃼枇₾ᄗ©Ἤℜ惲澔Ὕ㾙ἠ䃆ၚ澀䂳㽴佊惫㼾⽕惜佛㽘䃦悡澃ὔ䄄䃖悫὇得潬䃟㾖佯從悭潡惞侐罃ღ朠㽑悭倯᝿䢜杤羄羉惊¨㾉彡朰彌⃟潺䃂⭇愘㽶炀ἶུ㽶੏Ⴌ㽖卋根瞔弡䃚ᴰ僥着漲㼪⁒㼢彃❖℉ཉ偻侙བྷ惦㽾⃯惼垗佺୒ὁ㾇罹⃨⽞㾖弡㾅ℎ彐⼼ཿ惸澜僩Ø⼭⃷༴潄⃰Ⴃ⃀彭ࡨვ㾆ð⍎捞ï❷ℜ佷⃜罕㽺ᄓ䂨ႉê჉督₎Ⴭ杮É儖჉杮Ù儈ᄂᄞᄁ㜻⃠睊ࡈ)怾వ罡ᄂ⾍㼨佽㽙ὫჍ归悽彵έ㾕ᾐ䃭Ἢࢍἥლ情Ⴢ伽悤䄆惛彶佭ე䄍ხ悹潝ჾ惼䃎侜䃾佛ᾜ䃳䃃儀㼲❺悧ღ僚枕ၷა眺䄙ᜪ孨儇⽳惨×䃕嬪⁦羇ࠩࡘ恪‽jၵ恇ဴ§愝࠸Lナ⁼オₜ㄀℘ཐ⃩䄏惨₹䃥䃭⃩羍ℑ罹缰ᄋ眥罕䃑宁㝝⁙ဳ䃅Ƙ䂦Ⴌ潓Ï࠱䌨ვ㾘䡿䥉傝㡉݊Ⴒ佱僈ბహà眾筍偡儑㹫r′✡‫₎䞓Þᄄ䍣ヒ匮ᄗࡳㄑ;ć⃫ㄅ儔ℎㅬ⃸ホ䃪䠻᭲ゼボ゠✳您ßჰᾝ嬷ㄒㄊ坤彏ࢆ罰僼㽟䄆區烈儂㽜ᾛ罞₪✨⃡彪儉㾊僉罀ᄚ傿罆傡㝎ヅ缥ă罍笣ス儘㎃オྒྷ䃖ဨ⡿卿ࢂ炴X羕ᮍ僛ㄝ愐ងᮐ烯睩䝷䄖䃨ᙦ炠༹ࡑ恾℃᝟瞎烱䃔儞罊Ὤ傲睚ㄘ烂Ù䃸⃠ჹ䃖ポ℄⃮ミ㜹ࡶ¾ヘ悊რ睡フ儈-烏ࡰࡸ杯䂵焋栬祴偹偷⃅僉睱惹Å㽼ႷĄᝠ睵⠲⡞‵怸⠵催ᄋℐ悳Đ怭䃵⡔筏㭡僫恉倬禔睯烏ࡁ笠ࣛĀࢮ眺焜▛シ睧ペ䃗⡎烸㞄ハトĝࡤࢪ⬼ጶ悀烊玐儔捬ࢬ㜨焌❑䃼Ù⃘烩缤烗缹₺傩烹焒䂮ヵ᝴⃅ス࠵ゼ筨g䝠睵ჩ債枉儎ࢢ⾈ࣚ炨眪宜ࢸ瞄ࢴ㾏ヷ掁ऍ᝖卣恚ࡣ恚梌ࣱ଺₤┹ࣈY࣍ᝳ坾罡焈炱焄༸⃕₺ट愘潘₹烽⃚࣯སࣕ㽖ᄅㄚ硲炱Õ㼷ₒ嬮ऒ⡅札䃖ࣞፇࢷࢦ䝓⃓缮ࢴ6ࢠ¡ऐ彆ᬵࣕࢱ࣯パࣴࢪ䠰䣕⠬ニ美/ࡢㄜ㾈Ø恉ₘ䣊リ强ヲ࣑焒ࢣ࣊ऄ炳ࢹ㼹愔烨Ⴎ傾⍎傰ࣕ焈Ⴞ儁傳䂩僥・Þ傻マࢡ怸ࣹ存ㄛ䂰´䣔䢢₱眴ࣴㄝࡘ䤏杴瞃罝枙猾炽伽圱䤃灳潠潨焂࣬䣢儌䣢ĒÆㄙ䄃ࣦヴ焖ㄙ㾐ᄇჅ❬焃䍻ℒ䢳ゥ傢炳䤙桓烑ల枅⠯࣬რ༤李ख僢烔桻䢧ąċ烵•Ⴈࢹࡰࢬ`ࣅ᭟焘ၿ䤐ऋ⃝垓Î₈匩ގp⢇ℐ⣐h⤈⣆䢠ÁႿ£僟Ĉ罭强漩Ⴠ䄐*愓儝径伨䄋僈䃺感➛僡テ惕Ⴖ惷儗㼴术儝ჿ㽶侌䃂杅⾀罓Ⴀゾ惀ヱ愔⣖板ὐㄟᾅ䃉弹弤㢟⃱札枑悩潎¢䃿ݗ⃧㼷㼵枔䂷Ὅ杀睽枉䢥惎ਫ਼⣿ὓ杅愈〵惡䊇✧本佝は僯潘潒枋㌻䝜杗潆⢳⣓⤃䌿潗ა弯ხ䤒ჱ䣼㌾䤏眴ヶ焄䣷⣵⣼㍃缴䤈ၼ᎑䣟⽨ᙋ罀棑᎔䣰€儐⃅䢪僼䣄炶ペ僺ࣂ䤚ࣿ㜵➕䃏࡚㹕㾄ჯ⃧䣓䢥⢾ࣕ㽮ࢳÑ塖ÅÏ䣇⁗䣧⃤缡ჺ烻䃉㝼⃠椌h梯⤄㾙垟ჷ掐梶椗ጪ⮌䜬眽㜮罔㽋炡焎℔傯惸棨澚オࢮᾉ䃄棟惢䣧ᄂ䢦ü⽌椆栭䄒梗࣏ࡴ偖⠲䝻ċ჻¹悂ぇ±䍴筕㾞䌱儈ი玁㜣ªၕ㽻梣梻植ô䣐gࣹ傮Ãア椕灔X⢸Ⴜ棺掉ノ⁪⡇ē❠ᤀᣫࣩ恿䦃䜰ᣨᤀ張儊棠瞁⌻烗¦䝎Ⴍ䄛䣜烾ࢢ焜焆࣑僫䣦䣊䣲䣣䍷椂棂圳ė炰ࢴᣨࣻㄞࢦ棙佸㼱梯シ䃓惵宂ㄈᢪ⮅急࣏᭾焆卮ᣢं㞙䢸棺ド椑炵䣩炯羕䢽⃥棨ㄓࢥஜ⃃䂾݆ეJ࡝⁉⁾ፇ¿䣩ヴ笸᢬႟⎁㝇❴筓㮅ᤋ梺䣹ê䣑ౌ㽣Ú䤖Ⴜᢦ⤛इ䞀༿椞䜳Ě伡ē椛ၕこ䂽焕僦፱㄃䢯棳䣠壂焆䣄v䢱㬪罆᭞ᣄㄐ䢮椑ࣨᚈ墮烖炜ハ䝵ᣎᤈ㭂オ䡥➆⢘慯䣈椗愁烩棝ࣽ眤棙棩᣶ンࣴ棹ᣥ焑,祴ܢ䑵㄃焜ტ彈硽䄌Q㹄䡍梧嬽瀫⃃䣥ᡢ罻⃆墨⠥⽤ᤎ䎉ᬧ䣾მᢠヷℊ䣏࠶࣑ు僌Ⴒᤞ僎₋᣻¢罣ù壒卺棧₪椋₤ᣜ棈ࢶ䣠䤇⤄ᮌ夃焂ぜ复罯⣞䤏⤝࢓壴壜壷᭧ၿဴ❤䣝㞜ヷ壹䣂࣍ࣨ₧罸烘椝࣑ᤂ壃उ炭䢴棅棔梬為墥ޒ炣䝥ᢣ䠡ş炼䝔\"欶棗棑౻;ᢾ⌷壇Í僬ᣇ¶佇²棙壨ᣯ墦䣷笪㣁ㄉ・ï⁺㣾僷笢㣒㣿䣧ᠲ჆ࢼ⢥ザ㣿䦚ₐ枎儕²マ㣶࣫怾㣁㣑౛ࡕ㼲䞆多墽ޞñ­䂷ㄜ椀墩䃦壴㮋⁴䣕㾜⼠䣚ᣨ壱㩯壦྆炶ᣚᶝ㣉ࢰऌᜰ棴ª䡭㝍㭅眻䡡ᢩ椁ᢰ㢷缢䣤椒处棪壨㤍䤞枓㢫ࣷ⃧棠眲>၇½棔]棑ª၇恰枆㣑ಝ⁍嬩ܹ獎备孲怬恍墧¤碨ᣫ棫᢫焞㣲ᣯऊᣰ壤Oĉᾝ僂愈侎⣲惌⤒愉჆⽫儊愙ᄋ㽲筻㼺愒⣵ᄒ伫ἭႺ⢩⣏㾚⤎愗弼䂶⣂䄃რァ愓჈缣㼡た梾⼢缡储ヺċ㢸ヸࣦ梨ន㣖梶焂₽垓㣮ᮑ⤡椐ོࢳឍ磼彲㼴ᾒ㽢悬Ὁཌᾄ僒彇ₛ㣢変缡№㽲僰⽊ट壱烖彬坳ོ傦彵₲夀㣣ࣲÜྐ㢯㢹ᣵ䂺墮㣂ᤝも࠰悚£᣷䡿悀礝㢎ႈҭ䄖᣻⃛梋‿ၕₕ圳䂯⼲❇ðᅎ堵傪ᢧ嬼㣮炲Ӣ棃ホᣲ㢠壅㣭㢥彯³夘㄂㬣磵磃㤀㬣磄❽䢽磐僰炽坮ӣ磸儃礘僂従確㽫磮ℋ磿墲ࣄྂ὜䢹梱彷㣐㣉ᣤ⃺Ï㣿圩ヿ㣤⢰瞄⣳磱Ⴣ僬⢻❊磓傹ჺ磙Ⴞ澈䂻㾚愍愞潃ὖ礕ჶ惮碮侎磾惾碻⢣ჟ傱礖⤞佮⢫ᄒ礑⢭瞐ァ⣕Ӟҵ⣁U⢢-⢩惍⤇〰桩㭝⢻朣⢫㾂氦Ү䤄ᬩザӏ⤕磎棞ә㩘ᤗ壚ᵘᣁགྷ礜彔ή当磋佱ӯទӈ烟墸炦彇㤈漷㣒壥Ҫ変ᢵҸ彣⃶債検潭ӭ㽽傢悲礒澂惿ӥἳ儃㽃Һ碣彋僌伺悸䄚礅ყ價⣻ӊ⣑⽍Ⴎ悾磌䄚⣿僇Ἧӿ徏ӑ磽⾄捠圠䒦傮䔈グ䒹䣱ᄍ⢸䓶㬭偻億佩怳筓ҧ僡桝悽㤕羄ᬢ䓿Ⴈ䤞䢪䢀徇墼ᄛ惄䣿ᬾ墥䡤ἡԂ䒶⃲䓤傫磪䓛伩ӑ棁焇伽ࢹӄ烙ӵ䣉炠ӅӠ䔙烐კ➔罷‭ӣ墺ᢽ➍ҡ䓽ԁ䔃僪磳億佪悳Ө䂹䒫Ӓ⢵Ⴛһ待䒧彵䓇ӽღ⣭䒡礁惉⤁磓ᄀリ└佑杋⣋ტ板䠯潹磋眢━⢾␱枋⡑⒩┗ᢻ⽧⤖䣇オ孙└䓻壬䓨ᙙ⒠椒ჰ枖灓棠ⓝ㝋羃ⓓ栻罋ᝂ䔆⃳碸⒪䒴儚㽩ҥ䣷侕ཟ碦䓠Ӝ䤙棾Ἴ┅棦ओㄉ壂გӳúӏℋ䄄䓭⓴䔃罫⓳Ⓠ᣶䂬䔓悡䢸擈ၓ棙㩾⒝烜䓜ࢰ條烢䒨ⓛ⒡䒧┉潇Ⓨℊチ᣷罴Ⓙ惲多タ┉㾅ҵ䃡έ䓿༥଺䡠睌ᢹࡎ㢾፩ア缨ᤃ灩㣩ၧ嬾䔋䃒ⓒ漪┑礊⽱䓉ᄑ䓐䃩䓚磇䓹䓇䒶磶Ⓞ䄛Ӵ䃺⣕䔇ҭ䒿僞┟僽䒱礁┑撨悿⁩惚筟Ⓢㄆ攅㨫䓥愈䓽⤙攅〭惧䔝ὧ僄䓗䔀Ąᬬ撱䄘擢⃤擶ᢺ匼擞䃦宍Ⓦ據畾㢰┞ԄὨ┛│徂擋礊䓉ӗ┑ᢿ碴焚䔊ࣿ磶䒦撷䃺Ù⓴ℍ⒭䂯恤磓ӕ㽽焃Ïࠪ⁗烠恟焂*ᔖ㢬磳₵恐據椈ࢱ撱უ僪┝өხ㤉擓㽹擳ҽ὆┆碶ⓤ䄖磵攖惎Ⓙ㼷ӾⓀ罡碡⒮⤝擎⣣攗⁐ᒾ⾙漬悈ဣ录ᒹ├ⓐᓅ‱⢮㭐ᒣ㩕ᓕ⒧ヅ礄᭰ᒠⓏ擾䤏䓛外嬣ⓖ卼羖瀫㣬壤ᔋ笻├撳磢攈ᒮ℘ⓘᓷⓂᝪ攉椊操⃗㢥椚攑弦झ䤐ҷᓳ⃀䃓ᣖ攌磢ᣪ㣡傫ᣔ礗ܢᔈ၄䠢惚ჴ礃僚ყ⼨⠢ᣌ礎(⠼咭侄ᡬ礏䤒ᄚᄚ䣒ႪႮ㣐჆磧⃠怲䝪梯‶哘宓Éₓ声⤄䎎哷ၸᢧÊᒫ₰Ⓣ₍烼㢬羒哱哉哣恘傁㝅孡夐፡僊ᢹࠫ棕㾛烛‫₳ὠ瞝⁔Ⴥ壬㤎箑澉哻℃唛悊ᓵ㄃唝彳哻弬禚ᒣ᢭墥桦ᒶ䤆ᓋ⁸䁿W⢖䎈咽ᓿð伷ᔙ➑㹍孉ޟ猻⢌罠㒴碰㔈哉碡壖Ⓙ†㔑⽚澊ⓓ权債ὺ┓儉䓙䔐ㄈ㾗䓛މ碧ᒽⓋᓝ┅ಈ哷ᬳᾀᒤ░⽗ᒨᒢ擪㽏ᓺ㼿ᒻ礄┊得⓹Ӏ唆グ哿⒳䒬ᒨ咸㣔ᢼ第᣻ᤖ攛᣷ℝ炴Ⴁ墏ᤜ磄⣞䔁ჲ䓑撣䔖ᔌ⣔㓦潜⣹ႦⓌ㒥擇攋ӁᓛԊ⣕擎磋ᾕ䔏儙潍䓶⣕⽁惝䒲䃑似㓗擆ᮑ⽏䓘壨䤃㠫澔擈⣎Ұ烅आ卅Ĉ⣜撺㒯ᓚ㒱Ҹᓊ䓆㔆彛磶㓔┖㓕䤆䔗㤔ᔐ唔椕᥵ᒢᓒᓟ㣩┍咻䓞Ñ㒰ऑ㹂ᒩ㓚ᔙ咼磦㣪㢭À⡺偁ガ礂甘㭇ą⌱哫為瓆Ⴈ⤏㓇Í㣯Ćᓙ㓶ᒥᓥ㓣Ԕ㔃Ҿᔕ㓛擦磫ԙ䔍㔇僙⢵䔗傭攎ⓛἳ㒽撽䒫㓙ᒿҥᓤ甕ᒺ垕恤罢㡩磿㭃⽟械᝖䣘ࣂ⭦甇䂤擽Ⓞ撺南㓏䃩怯⁋䝜ጪ㒲₫瓋甐ᓘ傲䒤儚㓑Ӧ㒷┒攉Ԑ瓊擔ᒥӌⒶ䓐唝⃥㝺ÿ悇⁎䓑὆¼椄磌唔ე唌ҫგ璹夐Ԝ⼧孻✳P坸䀵ᤇ哐壶瓿品䒮瓃㽉攎璩䒢⣉䒻傦磥Ⴁᒥ䒪⣅䒷僑甕擑ᓎ惍攉瓉ᔞ⓯ӳᄗᾙᓊ⽭ᓿ地ೊ䄕ⓝ璨᝛甏䜫ᒻ壂㒳瓤Q㸹㺛璮ҹ㸮⠲伻瓾ӹಪ⁫徊㓧瓈┇瓠甏ᓴ僤┍ࢶ㓤ᓱ罨瓬⓺僰哓攊墬椎ㄘ唘೘哤唁㝻X杁撬⃨攘ऋ⡩೏₅ೣ甏攃瓿撩ಫ瓙ಪ⮘笼㼼ࢾӷ挠䲧瓡Ӈ甁Ԓ䓀瓗璽಺䒴Ⓩ瓠咿瓆䓟璸璠೼┆僙❾೐೴枃灖咩怾➓⃧₲⡄䝖咺⡁哦੬咼哤Ңᔙ壮炤哫䢼哆咧೛ゼ೴⤕彖ᒢ೮ᓂಹ撲೙擞ᒡ甆Ⓤ೶磘㓱璮┑璦೏傾┍撶೽擙瓁⓮ೲ䃓擌䳃ᓥ礚ᤄ᭰䳢㓧㒿䓤p䳮ᬢ羐ᣓⓊ㮝䳕恢㡵ഐ䴕೨䴊㾈䴍೒撧㢪撤䳱ᤄᒯ⓴ᓇ䳸瓠೩彿坙惰Ԉ獆¿䳌ᄍ䡆 Ⲷ㣚㣈哢咰変㔏½Ԗ璥㓮䴅㓭䂫僾瓂⣦⒡䳪ഁ瓪⣺೑䴚ೣ㓭攃㒠缹瓖⣝攙䲥璣䓰ヮ枞⤎㔁Ὦ䔓䓐䔑攅惸䔞璿‧撼缦愇擷䔞ಳᓱ垃䲷ჭ䳶྅ಘ@ᢳ䲬चࢍᣧᓀⒺ厁Ⲷ坐䳨ᓯᓭದ㒻䲬䢯璤ᒴᒦド᣿甃೎㓔烈㢯䳹惊⳻孟䴘㎝ⳣ䍀ⴘ㎃Ⳃ簷烸ದვᒤಢ瓞ÐⳔ₢磂磝僱攈Ⲹ罊⒣Һ⒵㒾瓾䳾ᓻ僲⣴Ⳬ征䲵擝㓱ᔌ⳩璾愆೏彶ೢⲮം⳷Ⳳⳉ䢒Ⳮⳏ䳗⣡䓊⽚ⲻ䒦⳧✧䔆ⳋӽ悽璨壼㓱㩓ᠱⲾⳮ棨ᚂ泩ⳙ㪆罇䃣䴔掊泼擓䴉Ⲡ瓈䳍ഇ⓸䴘ᔟᒧ䲼䣄䲺擮㓚擳ರԖ⎐Ӽ嬮㣣潋⽙グࢠ悎᭕㾇䡛ℂ⒧ⳇೂ⮚泯擆ཕ礑അ泋愍棞䝧ၬ䀻₆嬥ರ䴍泈}沾ཿ㓕ೈᓹ⳷甙ⴈ棛䳯甝ഇ㣏ⓕ⳼䣔䴟⒥୕侎ჼ䴖儜䲥㹖Ă䲱ޖ僒䴋℔礁㞓壩ಪ•ᔆ甏⃥沪孴倷‽泝泥佱࣍䴋ᒽ䳃河洏健㬻)傣注ᚌ㣉⳺㓶₷瓘┋沢夆㓐甛泯⓵ⴄ䴕ⴞ沪ⴗ䴌䲮㣕璨䃜ᓋ⳻ⳣ唂愁㞞⡛ᮆ䳺ᤖⳕ䴂筌Ჯ೫ᔄᴂ㔝࡜᳗ޜܼᴅ౲ݦ⃻┟㓢ᳫ洂᳖泻䳻礛䲪᳈₶䓇泔ᒷ泍ⴌ䳝‮㢰ᢋⲻೖ᳕㾉塨⠳棥❓S焍㣞᳽㣠丹Ჱഖ棾ⴝࡲݬ㽧⽱ⳝ㜭侜ᴙᴈⓂᲲ撤⒵᳕᳒ᴅⴔ┕ᴜ䣏Ⓗ᳓ക᤻㍀⡮攙格哨Შ擷撣惪羗ᳲ洘夅౏Ფ᝔纕偉ᴝࡈҿ椏᳁ҫ佟᳸ᒰ甚✷礆ἰ峣಩ᤈ璳೚ᴔ䴈㤋፳ⴑ䤄䌶岯⁖岻ᴃᔞᳱ㨢峄ࣸ备Ც䢞岪⬰僞Ӻ沰ᔔㄑ峓洓䲫沶泙ⴅᲥ⳻泅ⴇ䲵Ⳮᴊᴇ没泦撽䣁⣂⒫೮債㬻ⴈმ⳥夋ࢪ唛Ⲩⴂ礇Ⳕ⤜೩擎䳯ⴂೣ⣞甞䲪ೌ㓅撽㔖⒴䂰沬䄑ᓆ೜ⲹ䳹璳ᄉᒣ撲⳾⣒⳰㼦峬玕һ㒴峆᭑峁⤔峇㔘㲷ღ嬪⁼䓬睝碤╋栢䓦沢᳿᳥ᴟ᳿ᓥⳮ泐峰崅⳺擪ࣨ崖䒶僓䓨哾壣崃ᴃ崖ᳳ崆ࢫ䂾Ჷ咹㒴⣲礝㼸ⳛ峘Ⳛⓤⳬ㓬泟ⳗ峡ᒱ瓳὏峮⓰泿峼ⴞ碠㲢ⳙ䲸洝䓘泐㲤沨㳄泊Ⲹ㴚烘㳔㳮䓤㴍䴌㳮䓙㩾㸯᳚ᴳ㳤㭨傃ጰ嬫堳P࡜㍁孞獰ҩ䀢乂捗″㳲捚倲๾掅獇⁣ɗ㎄崍㴞㪓㲬崝࠳㳥㮑箋璬㴀䳼Შ紂ᬰ怴e灑ၫ㳐㳪⡻㲥獰偉㢬惰᝷ͅ獟⍚⽐㍧㳂卛ᎇ㳐❾睻㔞㩜粯ᎍ䳊紕佁✤㭜岪䡑悚紂ᭌ粸l惂疌悶紇ဤ粦倲ᮐ㎇睽璮ⲿຎ粰糆粶糹䞝ᓦ糤႓ᒨ厘糥灰〧㳐䢈Ჩ፹糶灇㔕粪⭰)岤┽糟ݢ粨㌥ட笾恁䝧ㄌ杯᎝糇㓰Y㨹ࡽ紆卛糿㓸偖⡜䢈偑⃤ݥ瀰傘孖⮞㭪ᮟ箑獇箒l䎝ᶞΒ崳絙͇兑䬣摽㠸ୢ孶䄫桞ݐ⌴杮䮆㶜況圦᭒✹捀˒洅హࡻ糛紉粡੹Ც₇糀⢌W粬⼣₆⭱ᝩ恊࢘䂌᝚梛㳐㎘䎟ཟ粯嬠ʴ㍀㠡ਯ㳜絰̓祒ै˖堸˪怩Xʱ㸤̇䝶ថ吩攬歿桍㴐捬̜ፂˑ紜捙㨠2⧜窃⚢焢缨㮐ᤢ碻㰜毛ଳⴢ䘠㴢挢栀⡓ᱣ⬽თ┻π樃㉓⯜揀⚢漢癣ࡑੈ᙭त㲛ᴨڀᕀ繥ቁḨᗬ㪢䛂⭡㈓␫ᡉൣᨧⲢ縋⒄劢䒳ຢ檢暢峚 ¶䅽㫊↎䆉Ƌ繬1䅵ũ䆛搽ż#Ŵ桅䅺槒纄᧍䅸墑⑄‱燃䆎䲻偊Ⅹ及Ţ䆋䧟ᎶŦ↊䆊ↅᆵᇔ纂#ᆤ⧙沃硖䂷繭ⱸ3瀤梗঺檕ⅲৈᮨ␪繠㺘ㆲ␬䀣ᯞিↃ⧈亜ㆢㆻ⦿Ⅿⅴ㺇媋Ԯ憑ව慬ᐩ䆛ᆸ慤慵Ⅾ瀿䑌慠纄㉲慪慤䧁慮ƞ䑁慼崺C淔纛憑ෛᆫ䡙ⶬᧅණ䡀㢼み䑘屹␳㣐ᅾᷗ繠纀ŷ憚㍏憈冨ᩘ凈屉冹ᘨ彙冯䉝倠たᦽ禾䄷䉏憐ᩯὒ冩瑋手Ü䁅ִ皤⁄䆻倱ദ偂⡐Ŏ値弡値䁏ত䁌㦺▲㧌‭၃׆֭ⱔߔࡕ緔嫅ᆅ凈噑凋癛硅᳃砥纯倣ᆅ悷ၓᅽ䧋ᅺʝ琧ᅷᆚ֯ᆜࠩX汲ᛕႰ冘㈺ƙ㹣බ淇⷇䦷憓慶ⱬ吹㧇⧀璆ẍ㧘⧍屡/瑼V墘৏㑃䠾ᇒ⁃Ꮙ榹䁁栨慵㺗兠瀨憛ᆿ〴㑞ⷀ࠹ࡅ‽↗໅ᖤ滉憢憉㫆寉㷇䧉㧅槖暒ㅼ棝纋Ե⃂ᷛᇙᑉ悷্↉嵐ᆁ燇ƒ纀繡㙺綪_⶿㊞৖ㆊ䆌悻⧛ 䁔繳㆗憚䲾ㆊ弡㆑熱ㅿ!㆘秄㉵㆒жƋㅹ冂Kㅼ崣㰺→䑸ਤ⦣庚⑁⧌綱⮩ㅮ㶫搤恞栯ㅳ䠬憀Ƅ熚㍐㷅硓䑊煿Ž㛛庩䚽㻓炶ᚯ廅儸→£㱏ἰ当げ⠤䁜K搹砵灣呯⺋䇚砶Ƅ熈熄熘㺗偒㪔繾恲ྪ描㫆䁜煢䗀ゞ根纂ප3䑇䧐঒㪊䆂ॲⱬ⹼㏔繺७岔⡼煢熖❜ᆅ‰禡総㆕憀Ɔॼ慜ᅭ䵈冔爪ᆖ∺ᅫ瑋扆ᅱ灍种㽎嘾ᅶ〻ᑑᠤ䀱ᅨ繉ᆀ䱀兵ᆛ䡙⍍ᆔ㨬兢硜冎䲝琻ᆒ冓姇ᆗᆌ⁏ᆆ兠冖囎冉Ʀ眲ᆟ灞⋄内先䥳ᅫᅴ䥤䀪兼䥢䦟ᅦ⯂抪䦊㧄㉦硜টᴹঈ煹०䅢䦾慯ಋ՚䅿燝八䞶Ⅵ砨憕悗瀳䆈K䦃本␥ᧁ䚧Ẹ⻇ీ䅲◔ūⱌƉ䷜ƚ层Ŭ䆐兖ᇇ䦢ⅳ婠⥥ᗒↃ䦕冔㺒䙆⥺䧛䦇ே䥠ㆌ䖯䦀ƚ⦋䅴滑煭㺧჆抰䆞尨䆗倸䆌⥤䆜⥴䅯Ꮒ⦕ᥒ⦟ᴧⅳ婾⥥ᖠ!及᥁㏊Έ⪑㧉傉㢉㒉ℯ䧋壩幝尮㒠ة⚧刳䟰ʉ⒉㶁㱦㖉㒉⹽ỀೠೠᏭ善࢔㖥މ⾉㌤Ӟ⚞㎨ˍ変〽咑⬉㮉㌱姚䄉⛱⤉㼉␠ᣉ夠Ỹভ䌱嬉㕡Ⰹ⼉㥀ᭌ➨ਠϱ∉⤤ᾁ㘑䌱怉㗨္㠹㘉ⴉ㠠Љ㑽ȹ‹㇨ع♑䔮⤹⨹┹⊵䈹⡳䌠ᠹ㸁刉❉㽤ܹ⺫伹⢰ฉ㸹㌉㕀᥀᜹㔹⨿ࠉ㪹㚹㬹㪹␒Ἱ⯉傹ⰹ㈫ȹ㖹㲹⸹ℹぇ᮹Ⅎູ㼁䧺べ㡒ϱ〉㨐㔣䬹␹ㄉ㰹▹㸿婹⠹㞹≩㍰Ᾱ㻄᮹ㅹ⇱塹␕崹ⅹ㻱弸≹ⷉ坱徉㐹㧩㰹㷱䕹✤ᴉⴐጉ㋹₣實⓹⹽ੰᭀ᧐ৄ̠ၤᡤᙹ⨉㘑䗹ⷹ㡠ᏹ⫹⇰ኹ㤭俹㬜Y⡤ᰉ⧺ⱙ㷹す㧹⣠ᧄਓ૬ᴘၙ㯹⢹⋄ੰř㸠ख़ⷤ㕙㘹㕹㸉⋍卙ㅙ⯽坙㉙⇹⺮壙㭙㓙㰩乙ⷉ䫙⸠ᕙ₹⳹⊄㟹⭙㇙㳙㽙㫹⑙⦭䇙⽙ⴹ⎁ㄠ࿙㉙⹽α㓹⹹㈫ಙ㔉⃙㽩䦭䪙㒵咑ⲙ㒙㲙⟹㊙⡙⼹亙⩙㮆ㅀʵ乩▙㵙ㄠྙ㪙㫹⒁⦭䤙↙㕡⾙⹽Ṁᾙ㎹㥦ܙ㤙⇰ᔙ㑽ș⌙⧺✙⹽ᙈЁ㶹◙㑔㥦ఙ㶙⛹⌠ˍ䀥⋙㵑䀥⹽٠ᐥ㧙⊙㫁ᐥ⯙⇰᭴ˍ䨥ⶨங┮┥⋱㕛䴠᜙㳹ⱔ㬥㈙⤠൹䊠Ԅીẑ⺠ධીդᵄᆠᵄᐸভ卻䴥゙↥⹽เأ噀ٰร䵙⼙㽤ᖥㅀᶥ㎥℥ⷴ؉⣠ࢰীࢰ Ѩ䠵泬栵糛ဨ䠠⠨䠳ဨ䠠*⑨!摨ʔ删ѨரѨʀѨ੨Ѩ ࣄ␠渢 ᅳ并㐧⠤␠&剄&㉄݃㋃㉄ ˵烥௅烏烌ハ࣬磈烋႕㮔ྑ䃍⽉፨ӌᎣ㵈㠮Ⴧ春㊢ሤ痔㷔ᔁ嚧渢ሦ兩%Ꮢ㢥碗॒Ḥ㔢ሦ㲢ሠତᎥ㜡堧ፎ孓唓ફᨥ〭㒥௃㎔ྒྷ㽎泪哌侒ᒑ⸤删䢓ม⺒ӈὈ䢤䤢㓎ᦧ䪯Ӊ&⣌帢ሧ䐣䀧䪭墠ଥ␦ᅊ棈䚡⣉疫ᨦ⣍Ḣሥ␤৫ᨡ栦ᥓ棏⍥搠娢等'࣍ا㣌Ԁ瓊刦㓏䪨ཏࣨ᳊瓉㓍෬㓌篒屋㓎烏㗒峎☭瓏瓈礣嘤೎್堥㳋ᨥ೎儩'೉ኢ㢥墧㑓䳌繫䳍䒓ᨤⳈ䒣䗗ᣎᥕ⸤ԣⳉ劢禩棌泎渤⋋ᨡ泍ᥔ⋈哏泈㳎呉哉⇫᳎峌滩牓ോ嗕Ŏㇴ◖綑矔巗矕翫៮戩増ᝳ殮磎磪▭ẫ‖俫㋋ዏǑᱫޥ౔杗ኣ㔩倣狕Ủ㷕亗㑣祏ᨥ౓㨥⨦㨣傠弧ᨤ無䡈絋ឫᢣ冔楗㶠⫋Ḣ⫋ᨥ搡䨡ᠠ㣌㨡䫏⫏䫍䩎ħ嬥搡㐣浌᫋⫋䫍粥᫋埑㑍吮ⵋ㪤狋Ë坴狍䲑䠨狉䠨Ῡ⦳Е狎榮ⱋ৐㇭খૌץ૎䪨᩠䫌狎嫍䫈櫎檦櫏ᨡ⫉窣䛏䫈⛏ɗ᫋櫈ᫍ⫍⛋嫌捕ṩ 嫏ᠦ䫉嫈櫏嫏篭姨䊔㋊䊑竉᳎磯⵮浊曉ዏ͊㛌⏗碕皐ی䴐ૉۊ૎⍗ۈ㎢㴦Ệ䛊䫍䛎ᫍ粧⛋ᫍ咦⛊ᫍ嫎嵤⫈曉櫊㛍ໍ仈ኯ➯ᫌ嫉ᛍ曈ḓ⻌㫈ቔ絍㛋拌ཌྷ櫏櫎捈滌晏͋ọ竌ɑ
... [45987 more characters cut, run the example to see the whole response]
```

</details>
</li>
</ol>

The complete round-trip covers validating the messages as well as starting and stopping the internal mock server.

</details>

<hr>

<details>
<summary style="color:gray">Message schema (<code>request-file-analysis</code>)</summary>

For the definition of the hello message, please see it's implementation at [`./src/cli/repl/server/messages/message-analysis.ts`](https://github.com/flowr-analysis/flowr/tree/main/src/cli/repl/server/messages/message-analysis.ts).

- (object)
    - **type** [required] _The type of the message._ (string)
        Only allows: 'request-file-analysis'
    - **id** [optional] _You may pass an id to link requests with responses (they get the same id)._ (string)
    - **filetoken** [optional] _A unique token to identify the file for subsequent requests. Only use this if you plan to send more queries!_ (string)
    - **filename** [optional] _A human-readable name of the file, only for debugging purposes._ (string)
    - **content** [optional] _The content of the file or an R expression (either give this or the filepath)._ (string)
        Only allows: ''
    - **filepath** [optional] _The path to the file(s) on the local machine (either give this or the content)._ (alternatives)
        - (string)
        - (array)
        Valid item types:
            - (string)
    - **cfg** [optional] _If you want to extract the control flow information of the file._ (boolean)
    - **format** [optional] _The format of the results, if missing we assume json._ (string)
        Only allows: 'json', 'n-quads', 'compact'
    - **invalidateToken** [optional] _One or more file tokens to drop from the server store after this request has been answered._ (alternatives)
        - (string)
        - (array)
        Valid item types:
            - (string)

</details>

<details>
<summary style="color:gray">Message schema (<code>response-file-analysis</code>)</summary>

For the definition of the hello message, please see it's implementation at [`./src/cli/repl/server/messages/message-analysis.ts`](https://github.com/flowr-analysis/flowr/tree/main/src/cli/repl/server/messages/message-analysis.ts).

- [required] _The response to a file analysis request (based on the `format` field)._ (alternatives)
    - _The response in JSON format._ (object)
        - **type** [required] _The type of the message._ (string)
            Only allows: 'response-file-analysis'
        - **id** [optional] _The id of the message, if you passed one in the request._ (string)
        - **format** [required] _The format of the results in json format._ (string)
            Only allows: 'json'
        - **results** [required] _The results of the analysis (one field per step)._ (object)
        - **cfg** [optional] _The control flow information of the file, only present if requested._ (object)
    - _The response as n-quads._ (object)
        - **type** [required] _The type of the message._ (string)
            Only allows: 'response-file-analysis'
        - **id** [optional] _The id of the message, if you passed one in the request._ (string)
        - **format** [required] _The format of the results in n-quads format._ (string)
            Only allows: 'n-quads'
        - **results** [required] _The results of the analysis (one field per step). Quads are presented as string._ (object)
        - **cfg** [optional] _The control flow information of the file, only present if requested._ (string)
    - (object)
        - **type** [required] _The type of the message._ (string)
            Only allows: 'response-file-analysis'
        - **id** [optional] _The id of the message, if you passed one in the request._ (string)
        - **format** [required] _The format of the results in compact format._ (string)
            Only allows: 'compact'
        - **results** [required] _The results of the analysis (one field per step)._ (string)
        - **cfg** [optional] _The control flow information of the file, only present if requested._ (string)

</details>

<hr>

</details>
	</li>

<li>
<a id="message-request-slice"></a>
<b>Slice</b> Message (<code>request-slice</code>) 
<details>

<summary style="color:gray"> View Details. <i>(<a href="https://github.com/flowr-analysis/flowr/wiki/Query%20API">deprecated</a>) The server slices a file based on the given criteria.</i> </summary>

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Server

    
    Client->>+Server: request-slice

    alt
        Server-->>Client: response-slice
    else
        Server-->>Client: error
    end
    deactivate  Server
	
```

**We deprecated the slice request in favor of the `static-slice` [Query](https://github.com/flowr-analysis/flowr/wiki/Query-API).**

To slice, you have to send a file analysis request first. The `filetoken` you assign is of use here as you can re-use it to repeatedly slice the same file.
Besides that, you only need to add an array of slicing criteria, using one of the formats described on the [terminology wiki page](https://github.com/flowr-analysis/flowr/wiki/Terminology#slicing-criterion) 
(however, instead of using `;`, you can pass separate array elements).
See the implementation of the request-slice message for more information.

Additionally, you may pass `"noMagicComments": true` to disable the automatic selection of elements based on magic comments (see below).

<details>
<summary>Example of the <code>request-slice</code> Message</summary>

_Note:_ even though we pretty-print these messages, they are sent as a single line, ending with a newline.

The following lists all messages that were sent and received in case you want to reproduce the scenario:

<ol>
<li> <code>hello</code> (response)
<details> 

<summary> Show Details </summary>

The first message is always a hello message.

```json
{"type":"hello","clientName":"client-0","versions":{"flowr":"2.17.23","r":"4.5.0","engine":"r-shell"}}
```

</details>
</li>

<li> <code>request-file-analysis</code> (request)
<details> 

<summary> Show Details </summary>

Let's assume you want to slice the following script:

```r
x <- 1
x + 1
```

For this we first request the analysis, using a `filetoken` of `x` to slice the file in the next request.

```json
{"type":"request-file-analysis","id":"1","filetoken":"x","content":"x <- 1\nx + 1"}
```

</details>
</li>

<li> <code>response-file-analysis</code> (response)
<details> 

<summary> Show Details </summary>

See [above](#message-request-file-analysis) for the general structure of the response.
			
_As the code is pretty long, we inhibit pretty printing and syntax highlighting (JSON, hiding built-in):_

```text
{"type":"response-file-analysis","format":"json","id":"1","results":{"parse":{"files":[{"parsed":"[1,1,1,6,7,0,\"expr\",false,\"x <- 1\"],[1,1,1,1,1,3,\"SYMBOL\",true,\"x\"],[1,1,1,1,3,7,\"expr\",false,\"x\"],[1,3,1,4,2,7,\"LEFT_ASSIGN\",true,\"<-\"],[1,6,1,6,4,5,\"NUM_CONST\",true,\"1\"],[1,6,1,6,5,7,\"expr\",false,\"1\"],[2,1,2,5,16,0,\"expr\",false,\"x + 1\"],[2,1,2,1,10,12,\"SYMBOL\",true,\"x\"],[2,1,2,1,12,16,\"expr\",false,\"x\"],[2,3,2,3,11,16,\"'+'\",true,\"+\"],[2,5,2,5,13,14,\"NUM_CONST\",true,\"1\"],[2,5,2,5,14,16,\"expr\",false,\"1\"]","filePath":"/tmp/tmp-5315-rcLdlwAI0xD6-.R"}],".meta":{}},"normalize":{"ast":{"type":"RProject","files":[{"root":{"type":"RExpressionList","children":[{"type":"RBinaryOp","location":[1,3,1,4],"lhs":{"type":"RSymbol","location":[1,1,1,1],"content":"x","lexeme":"x","info":{"fullRange":[1,1,1,1],"adToks":[],"id":0,"parent":2,"role":"bin-l","index":0,"nest":0,"file":"/tmp/tmp-5315-rcLdlwAI0xD6-.R"}},"rhs":{"location":[1,6,1,6],"lexeme":"1","info":{"fullRange":[1,6,1,6],"adToks":[],"id":1,"parent":2,"role":"bin-r","index":1,"nest":0,"file":"/tmp/tmp-5315-rcLdlwAI0xD6-.R"},"type":"RNumber","content":{"num":1,"complexNumber":false,"markedAsInt":false}},"operator":"<-","lexeme":"<-","info":{"fullRange":[1,1,1,6],"adToks":[],"id":2,"parent":6,"nest":0,"file":"/tmp/tmp-5315-rcLdlwAI0xD6-.R","index":0,"role":"el-c"}},{"type":"RBinaryOp","location":[2,3,2,3],"lhs":{"type":"RSymbol","location":[2,1,2,1],"content":"x","lexeme":"x","info":{"fullRange":[2,1,2,1],"adToks":[],"id":3,"parent":5,"role":"bin-l","index":0,"nest":0,"file":"/tmp/tmp-5315-rcLdlwAI0xD6-.R"}},"rhs":{"location":[2,5,2,5],"lexeme":"1","info":{"fullRange":[2,5,2,5],"adToks":[],"id":4,"parent":5,"role":"bin-r","index":1,"nest":0,"file":"/tmp/tmp-5315-rcLdlwAI0xD6-.R"},"type":"RNumber","content":{"num":1,"complexNumber":false,"markedAsInt":false}},"operator":"+","lexeme":"+","info":{"fullRange":[2,1,2,5],"adToks":[],"id":5,"parent":6,"nest":0,"file":"/tmp/tmp-5315-rcLdlwAI0xD6-.R","index":1,"role":"el-c"}}],"info":{"adToks":[],"id":6,"nest":0,"file":"/tmp/tmp-5315-rcLdlwAI0xD6-.R","role":"root","index":0}},"filePath":"/tmp/tmp-5315-rcLdlwAI0xD6-.R"}],"info":{"id":7}},".meta":{}},"dataflow":{"unknownReferences":[],"in":[{"nodeId":2,"name":"<-","type":2},{"nodeId":5,"name":"+","type":2}],"out":[{"nodeId":0,"name":"x","type":4,"definedAt":2,"value":[1]}],"environment":{"level":0,"current":{"id":1521,"parent":"<BuiltInEnvironment>","memory":[["x",[{"nodeId":0,"name":"x","type":4,"definedAt":2,"value":[1]}]],["#sink:output",[{"nodeId":5,"name":"#sink:output","type":4,"definedAt":5,"cds":[]}]]],"globalEnv":true}},"graph":{"rootVertices":[1,0,2,3,4,5],"vertexInformation":[[1,{"tag":"value","id":1}],[0,{"tag":"vdef","id":0,"source":[1]}],[2,{"tag":"fcall","id":2,"name":"<-","onlyBuiltin":true,"args":[{"nodeId":0,"type":32},{"nodeId":1,"type":32}],"origin":["builtin:assign"]}],[3,{"tag":"use","id":3}],[4,{"tag":"value","id":4}],[5,{"tag":"fcall","id":5,"name":"+","onlyBuiltin":true,"args":[{"nodeId":3,"type":32},{"nodeId":4,"type":32}],"origin":["builtin:d"]}]],"edgeInformation":[[2,[[1,{"types":65}],[0,{"types":72}],["built-in:<-",{"types":5}],[3,{"types":4096}]]],[1,[[0,{"types":4096}]]],[0,[[2,{"types":4098}],[1,{"types":2}]]],[5,[[3,{"types":65}],[4,{"types":65}],["built-in:+",{"types":5}]]],[3,[[0,{"types":1}],[4,{"types":4096}]]],[4,[[5,{"types":4096}]]]],"_unknownSideEffects":[],"_ambientAccess":[[5,{"reads":["#options","#sink"],"writes":["#sink:output"],"assumed":[],"local":[],"kills":[]}]]},"entryPoint":2,"cfgEntry":1,"exitPoints":[{"type":0,"nodeId":5}],"hooks":[],".meta":{}}}}
```

</details>
</li>

<li> <b><code>request-slice</code> (request)</b>
<details open> 

<summary> Show Details </summary>

The second slice criterion `2:1` is redundant for the input, as they refer to the same variable. It is only for demonstration purposes.

```json
{"type":"request-slice","id":"2","filetoken":"x","criterion":["2@x","2:1"]}
```

</details>
</li>

<li> <code>response-slice</code> (response)
<details> 

<summary> Show Details </summary>

The `results` field of the response contains two keys of importance:

- `slice`: which contains the result of the slicing (e.g., the ids included in the slice in `result`).
- `reconstruct`: contains the reconstructed code, as well as additional meta information. 
                   The automatically selected lines correspond to additional filters (e.g., magic comments) which force the unconditional inclusion of certain elements.

```json
{"type":"response-slice","id":"2","results":{"slice":{"timesHitThreshold":0,"result":[3,0,2,1],"slicedFor":[3,3],"freeNames":[],".meta":{}},"reconstruct":{"code":"x <- 1\nx","files":[{"path":"/tmp/tmp-5315-rcLdlwAI0xD6-.R","code":"x <- 1\nx"}],"linesWithAutoSelected":0,".meta":{}}}}
```

</details>
</li>
</ol>

The complete round-trip covers validating the messages as well as starting and stopping the internal mock server.

</details>

The semantics of the error message are similar. If, for example, the slicing criterion is invalid or the `filetoken` is unknown, _flowR_ will respond with an error.

&nbsp;

<a id="slice-magic-comments"></a>
**Magic Comments**

Within a document that is to be sliced, you can use magic comments to influence the slicing process:

- `# flowr@include_next_line` will cause the next line to be included, independent of if it is important for the slice.
- `# flowr@include_this_line` will cause the current line to be included, independent of if it is important for the slice.
- `# flowr@include_start` and `# flowr@include_end` will cause the lines between them to be included, independent of if they are important for the slice. These magic comments can be nested but should appear on a separate line.

<hr>

<details>
<summary style="color:gray">Message schema (<code>request-slice</code>)</summary>

For the definition of the hello message, please see it's implementation at [`./src/cli/repl/server/messages/message-slice.ts`](https://github.com/flowr-analysis/flowr/tree/main/src/cli/repl/server/messages/message-slice.ts).

- (object)
    - **type** [required] _The type of the message._ (string)
        Only allows: 'request-slice'
    - **id** [optional] _The id of the message, if you passed one in the request._ (string)
    - **filetoken** [required] _The filetoken of the file to slice must be the same as with the analysis request._ (string)
    - **criterion** [required] _The slicing criteria to use._ (array)
    Valid item types:
        - (string)
    - **direction** _The direction to slice in. Defaults to backward slicing if unset._ (string)
        Only allows: 'backward', 'forward'
    - **noMagicComments** [optional] _Should the magic comments (force-including lines within the slice) be ignored?_ (boolean)

</details>

<details>
<summary style="color:gray">Message schema (<code>response-slice</code>)</summary>

For the definition of the hello message, please see it's implementation at [`./src/cli/repl/server/messages/message-slice.ts`](https://github.com/flowr-analysis/flowr/tree/main/src/cli/repl/server/messages/message-slice.ts).

- _The response to a slice request._ (object)
    - **type** [required] _The type of the message._ (string)
        Only allows: 'response-slice'
    - **id** [optional] _The id of the message, if you passed one in the request._ (string)
    - **results** [required] _The results of the slice (one field per step slicing step)._ (object)

</details>

<hr>

</details>
	</li>

<li>
<a id="message-request-repl-execution"></a>
<b>REPL</b> Message (<code>request-repl-execution</code>) 
<details>

<summary style="color:gray"> View Details. <i>Access the read evaluate print loop of flowR.</i> </summary>

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Server

    
    Client->>+Server: request-repl-execution

    alt
        Server-->>Client: error
    else

    loop
        Server-->>Client: response-repl-execution
    end
        Server-->>Client: end-repl-execution

    end

    deactivate  Server
	
```

> [!WARNING]
> To execute arbitrary R commands with a request, the server has to be started explicitly with <span title="Description (Command Line Argument): Allow to access the underlying R session when using flowR (security warning: this allows the execution of arbitrary R code!)">`--r-session-access`</span>.
> Please be aware that this introduces a security risk.

The REPL execution message allows to send a REPL command to receive its output. 
For more on the REPL, see the [introduction](https://github.com/flowr-analysis/flowr/wiki/Overview#the-read-eval-print-loop-repl), or the [description below](#using-the-repl).
You only have to pass the command you want to execute in the `expression` field. 
Furthermore, you can set the `ansi` field to `true` if you are interested in output formatted using [ANSI escape codes](https://en.wikipedia.org/wiki/ANSI_escape_code).
We strongly recommend you to make use of the `id` field to link answers with requests as you can theoretically request the execution of multiple scripts at the same time, which then happens in parallel.

> [!WARNING]
> There is currently no automatic sandboxing or safeguarding against such requests. They execute the respective&nbsp;R code on your machine.
> Please be very careful (and do not use <span title="Description (Command Line Argument): Allow to access the underlying R session when using flowR (security warning: this allows the execution of arbitrary R code!)">`--r-session-access`</span> if you are unsure).

The answer on such a request is different from the other messages as the `response-repl-execution` message may be sent multiple times. 
This allows to better handle requests that require more time but already output intermediate results.
You can detect the end of the execution by receiving the `end-repl-execution` message.

The semantics of the error message are similar to that of the other messages.

<details>
<summary>Example of the <code>request-slice</code> Message</summary>

_Note:_ even though we pretty-print these messages, they are sent as a single line, ending with a newline.

The following lists all messages that were sent and received in case you want to reproduce the scenario:

<ol>
<li> <code>hello</code> (response)
<details> 

<summary> Show Details </summary>

The first message is always a hello message.

```json
{"type":"hello","clientName":"client-0","versions":{"flowr":"2.17.23","r":"4.5.0","engine":"r-shell"}}
```

</details>
</li>

<li> <b><code>request-repl-execution</code> (request)</b>
<details open> 

<summary> Show Details </summary>

```json
{"type":"request-repl-execution","id":"1","expression":":help"}
```

</details>
</li>

<li> <code>response-repl-execution</code> (response)
<details> 

<summary> Show Details </summary>

The `stream` field (either `stdout` or `stderr`) informs you of the output's origin: either the standard output or the standard error channel. After this message follows the end marker.

<details>
<summary>Pretty-Printed Result</summary>

```text

If enabled ('--r-session-access' and if using the 'r-shell' engine), you can just enter R expressions which get evaluated right away:
R> 1 + 1
[1] 2

Besides that, you can use the following commands. The scripts can accept further arguments. In general, those ending with [*] may be called with and without the star. 
There are the following basic commands:
  :controlflow[*]     Get mermaid code for the control-flow graph of R code (star: Returns the URL to mermaid.live) (aliases: :cfg, :cf)
     variants: :controlflowbb[*] (:cfgb, :cfb)
  :dataflow[*]        Get mermaid code for the dataflow graph (star: Returns the URL to mermaid.live) (aliases: :d, :df)
     variants: :dataflowascii (:df!), :dataflowsilent (:d#, :df#), :dataflowsimple[*] (:ds, :dfs)
  :execute            Execute the given code as R code. This requires the `--r-session-access` flag to be set and requires the r-shell engine. (aliases: :e, :r)
  :help               Show help information (aliases: :h, :?)
  :normalize[*]       Get mermaid code for the normalized AST of R code (star: Returns the URL to mermaid.live) (alias: :n)
     variants: :normalize# (:n#)
  :parse              Prints ASCII Art of the parsed, unmodified AST (alias: :p)
  :query[*]           Query the given R code (use 'help' for more information) (star: Similar to query, but returns the output in json format.)
  :quit               End the repl (aliases: :q, :exit)
  :signature          Inspect and extend the signature database: `query` (identical to :query @signature), `info <name>` for where a function comes from (identical to :query @signature --origins), `add <path>` to mount another database/source, `download` to fetch the full-history database. (alias: :sig)
  :version            Prints the version of flowR as well as the current version of R

Furthermore, you can directly call the following scripts which accept arguments. If you are unsure, try to add --help after the command.
  :benchmark          Benchmark the static backwards slicer
  :slicer             Static backwards executable slicer for R
  :summarizer         Summarize the results of the benchmark

You can combine commands by separating them with a semicolon ;.

Commands that accept a file path support two path prefixes:
  file://<path>   run the command once on the given file or folder
  watch://<path>  re-run the command whenever the file (or any file in the folder) changes
                     Press Ctrl+C or enter any other command to leave watch mode.

You are running flowR v2.17.23 (use :version for details). Check for newer releases and per-install upgrade steps (Docker, npm, source) at:
  https://github.com/flowr-analysis/flowr/releases
```

</details>
				
```json
{"type":"response-repl-execution","id":"1","result":"\nIf enabled ('--r-session-access' and if using the 'r-shell' engine), you can just enter R expressions which get evaluated right away:\nR> 1 + 1\n[1] 2\n\nBesides that, you can use the following commands. The scripts can accept further arguments. In general, those ending with [*] may be called with and without the star. \nThere are the following basic commands:\n  :controlflow[*]     Get mermaid code for the control-flow graph of R code (star: Returns the URL to mermaid.live) (aliases: :cfg, :cf)\n     variants: :controlflowbb[*] (:cfgb, :cfb)\n  :dataflow[*]        Get mermaid code for the dataflow graph (star: Returns the URL to mermaid.live) (aliases: :d, :df)\n     variants: :dataflowascii (:df!), :dataflowsilent (:d#, :df#), :dataflowsimple[*] (:ds, :dfs)\n  :execute            Execute the given code as R code. This requires the `--r-session-access` flag to be set and requires the r-shell engine. (aliases: :e, :r)\n  :help               Show help information (aliases: :h, :?)\n  :normalize[*]       Get mermaid code for the normalized AST of R code (star: Returns the URL to mermaid.live) (alias: :n)\n     variants: :normalize# (:n#)\n  :parse              Prints ASCII Art of the parsed, unmodified AST (alias: :p)\n  :query[*]           Query the given R code (use 'help' for more information) (star: Similar to query, but returns the output in json format.)\n  :quit               End the repl (aliases: :q, :exit)\n  :signature          Inspect and extend the signature database: `query` (identical to :query @signature), `info <name>` for where a function comes from (identical to :query @signature --origins), `add <path>` to mount another database/source, `download` to fetch the full-history database. (alias: :sig)\n  :version            Prints the version of flowR as well as the current version of R\n\nFurthermore, you can directly call the following scripts which accept arguments. If you are unsure, try to add --help after the command.\n  :benchmark          Benchmark the static backwards slicer\n  :slicer             Static backwards executable slicer for R\n  :summarizer         Summarize the results of the benchmark\n\nYou can combine commands by separating them with a semicolon ;.\n\nCommands that accept a file path support two path prefixes:\n  file://<path>   run the command once on the given file or folder\n  watch://<path>  re-run the command whenever the file (or any file in the folder) changes\n                     Press Ctrl+C or enter any other command to leave watch mode.\n\nYou are running flowR v2.17.23 (use :version for details). Check for newer releases and per-install upgrade steps (Docker, npm, source) at:\n  https://github.com/flowr-analysis/flowr/releases\n","stream":"stdout"}
```

</details>
</li>

<li> <code>end-repl-execution</code> (response)
<details> 

<summary> Show Details </summary>

```json
{"type":"end-repl-execution","id":"1"}
```

</details>
</li>
</ol>

The complete round-trip covers validating the messages as well as starting and stopping the internal mock server.

</details>

<hr>

<details>
<summary style="color:gray">Message schema (<code>request-repl-execution</code>)</summary>

For the definition of the hello message, please see it's implementation at [`./src/cli/repl/server/messages/message-repl.ts`](https://github.com/flowr-analysis/flowr/tree/main/src/cli/repl/server/messages/message-repl.ts).

- (object)
    - **type** [required] _The type of the message._ (string)
        Only allows: 'request-repl-execution'
    - **id** [optional] _The id of the message, will be the same for the request._ (string)
    - **ansi** [optional] _Should ansi formatting be enabled for the response? Is `false` by default._ (boolean)
    - **expression** [required] _The expression to execute._ (string)

</details>

<details>
<summary style="color:gray">Message schema (<code>response-repl-execution</code>)</summary>

For the definition of the hello message, please see it's implementation at [`./src/cli/repl/server/messages/message-repl.ts`](https://github.com/flowr-analysis/flowr/tree/main/src/cli/repl/server/messages/message-repl.ts).

- (object)
    - **type** [required] _The type of the message._ (string)
        Only allows: 'response-repl-execution'
    - **id** [optional] _The id of the message, will be the same for the request._ (string)
    - **stream** [required] _The stream the message is from._ (string)
        Only allows: 'stdout', 'stderr'
    - **result** [required] _The output of the execution._ (string)

</details>

<details>
<summary style="color:gray">Message schema (<code>end-repl-execution</code>)</summary>

For the definition of the hello message, please see it's implementation at [`./src/cli/repl/server/messages/message-repl.ts`](https://github.com/flowr-analysis/flowr/tree/main/src/cli/repl/server/messages/message-repl.ts).

- (object)
    - **type** [required] _The type of the message._ (string)
        Only allows: 'end-repl-execution'
    - **id** [optional] _The id of the message, will be the same for the request._ (string)

</details>

<hr>

</details>
	</li>

<li>
<a id="message-request-query"></a>
<b>Query</b> Message (<code>request-query</code>) 
<details>

<summary style="color:gray"> View Details. <i>Query an analysis result for specific information.</i> </summary>

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Server

    
    Client->>+Server: request-query

    alt
        Server-->>Client: response-query
    else
        Server-->>Client: error
    end
    deactivate  Server
	
```

To send queries, you have to send an [analysis request](#message-request-file-analysis) first. The `filetoken` you assign is of use here as you can re-use it to repeatedly query the same file.
This message provides direct access to _flowR_'s Query API. Please consult the [Query API documentation](https://github.com/flowr-analysis/flowr/wiki/Query-API) for more information.

<details>
<summary>Example of the <code>request-query</code> Message</summary>

_Note:_ even though we pretty-print these messages, they are sent as a single line, ending with a newline.

The following lists all messages that were sent and received in case you want to reproduce the scenario:

<ol>
<li> <code>hello</code> (response)
<details> 

<summary> Show Details </summary>

The first message is always a hello message.

```json
{"type":"hello","clientName":"client-0","versions":{"flowr":"2.17.23","r":"4.5.0","engine":"r-shell"}}
```

</details>
</li>

<li> <code>request-file-analysis</code> (request)
<details> 

<summary> Show Details </summary>

Let's assume you want to query the following script:

```r
library(ggplot)
library(dplyr)
library(readr)

# read data with read_csv
data <- read_csv('data.csv')
data2 <- read_csv('data2.csv')

m <- mean(data$x) 
print(m)

data %>%
	ggplot(aes(x = x, y = y)) +
	geom_point()
	
plot(data2$x, data2$y)
points(data2$x, data2$y)
	
print(mean(data2$k))
```
.

For this we first request the analysis, using a dummy `filetoken` of `x` to slice the file in the next request.

```json
{"type":"request-file-analysis","id":"1","filetoken":"x","content":"library(ggplot)\nlibrary(dplyr)\nlibrary(readr)\n\n# read data with read_csv\ndata <- read_csv('data.csv')\ndata2 <- read_csv('data2.csv')\n\nm <- mean(data$x) \nprint(m)\n\ndata %>%\n\tggplot(aes(x = x, y = y)) +\n\tgeom_point()\n\t\nplot(data2$x, data2$y)\npoints(data2$x, data2$y)\n\t\nprint(mean(data2$k))"}
```

</details>
</li>

<li> <code>response-file-analysis</code> (response)
<details> 

<summary> Show Details </summary>

See [above](#message-request-file-analysis) for the general structure of the response.
			
_As the code is pretty long, we inhibit pretty printing and syntax highlighting (JSON, hiding built-in):_

```text
{"type":"response-file-analysis","format":"json","id":"1","results":{"parse":{"files":[{"parsed":"[1,1,1,15,10,0,\"expr\",false,\"library(ggplot)\"],[1,1,1,7,1,3,\"SYMBOL_FUNCTION_CALL\",true,\"library\"],[1,1,1,7,3,10,\"expr\",false,\"library\"],[1,8,1,8,2,10,\"'('\",true,\"(\"],[1,9,1,14,4,6,\"SYMBOL\",true,\"ggplot\"],[1,9,1,14,6,10,\"expr\",false,\"ggplot\"],[1,15,1,15,5,10,\"')'\",true,\")\"],[2,1,2,14,23,0,\"expr\",false,\"library(dplyr)\"],[2,1,2,7,14,16,\"SYMBOL_FUNCTION_CALL\",true,\"library\"],[2,1,2,7,16,23,\"expr\",false,\"library\"],[2,8,2,8,15,23,\"'('\",true,\"(\"],[2,9,2,13,17,19,\"SYMBOL\",true,\"dplyr\"],[2,9,2,13,19,23,\"expr\",false,\"dplyr\"],[2,14,2,14,18,23,\"')'\",true,\")\"],[3,1,3,14,36,0,\"expr\",false,\"library(readr)\"],[3,1,3,7,27,29,\"SYMBOL_FUNCTION_CALL\",true,\"library\"],[3,1,3,7,29,36,\"expr\",false,\"library\"],[3,8,3,8,28,36,\"'('\",true,\"(\"],[3,9,3,13,30,32,\"SYMBOL\",true,\"readr\"],[3,9,3,13,32,36,\"expr\",false,\"readr\"],[3,14,3,14,31,36,\"')'\",true,\")\"],[5,1,5,25,42,-59,\"COMMENT\",true,\"# read data with read_csv\"],[6,1,6,28,59,0,\"expr\",false,\"data <- read_csv('data.csv')\"],[6,1,6,4,45,47,\"SYMBOL\",true,\"data\"],[6,1,6,4,47,59,\"expr\",false,\"data\"],[6,6,6,7,46,59,\"LEFT_ASSIGN\",true,\"<-\"],[6,9,6,28,57,59,\"expr\",false,\"read_csv('data.csv')\"],[6,9,6,16,48,50,\"SYMBOL_FUNCTION_CALL\",true,\"read_csv\"],[6,9,6,16,50,57,\"expr\",false,\"read_csv\"],[6,17,6,17,49,57,\"'('\",true,\"(\"],[6,18,6,27,51,53,\"STR_CONST\",true,\"'data.csv'\"],[6,18,6,27,53,57,\"expr\",false,\"'data.csv'\"],[6,28,6,28,52,57,\"')'\",true,\")\"],[7,1,7,30,76,0,\"expr\",false,\"data2 <- read_csv('data2.csv')\"],[7,1,7,5,62,64,\"SYMBOL\",true,\"data2\"],[7,1,7,5,64,76,\"expr\",false,\"data2\"],[7,7,7,8,63,76,\"LEFT_ASSIGN\",true,\"<-\"],[7,10,7,30,74,76,\"expr\",false,\"read_csv('data2.csv')\"],[7,10,7,17,65,67,\"SYMBOL_FUNCTION_CALL\",true,\"read_csv\"],[7,10,7,17,67,74,\"expr\",false,\"read_csv\"],[7,18,7,18,66,74,\"'('\",true,\"(\"],[7,19,7,29,68,70,\"STR_CONST\",true,\"'data2.csv'\"],[7,19,7,29,70,74,\"expr\",false,\"'data2.csv'\"],[7,30,7,30,69,74,\"')'\",true,\")\"],[9,1,9,17,98,0,\"expr\",false,\"m <- mean(data$x)\"],[9,1,9,1,81,83,\"SYMBOL\",true,\"m\"],[9,1,9,1,83,98,\"expr\",false,\"m\"],[9,3,9,4,82,98,\"LEFT_ASSIGN\",true,\"<-\"],[9,6,9,17,96,98,\"expr\",false,\"mean(data$x)\"],[9,6,9,9,84,86,\"SYMBOL_FUNCTION_CALL\",true,\"mean\"],[9,6,9,9,86,96,\"expr\",false,\"mean\"],[9,10,9,10,85,96,\"'('\",true,\"(\"],[9,11,9,16,91,96,\"expr\",false,\"data$x\"],[9,11,9,14,87,89,\"SYMBOL\",true,\"data\"],[9,11,9,14,89,91,\"expr\",false,\"data\"],[9,15,9,15,88,91,\"'$'\",true,\"$\"],[9,16,9,16,90,91,\"SYMBOL\",true,\"x\"],[9,17,9,17,92,96,\"')'\",true,\")\"],[10,1,10,8,110,0,\"expr\",false,\"print(m)\"],[10,1,10,5,101,103,\"SYMBOL_FUNCTION_CALL\",true,\"print\"],[10,1,10,5,103,110,\"expr\",false,\"print\"],[10,6,10,6,102,110,\"'('\",true,\"(\"],[10,7,10,7,104,106,\"SYMBOL\",true,\"m\"],[10,7,10,7,106,110,\"expr\",false,\"m\"],[10,8,10,8,105,110,\"')'\",true,\")\"],[12,1,14,20,158,0,\"expr\",false,\"data %>%\\n\\tggplot(aes(x = x, y = y)) +\\n\\tgeom_point()\"],[12,1,13,33,149,158,\"expr\",false,\"data %>%\\n\\tggplot(aes(x = x, y = y))\"],[12,1,12,4,116,118,\"SYMBOL\",true,\"data\"],[12,1,12,4,118,149,\"expr\",false,\"data\"],[12,6,12,8,117,149,\"SPECIAL\",true,\"%>%\"],[13,9,13,33,147,149,\"expr\",false,\"ggplot(aes(x = x, y = y))\"],[13,9,13,14,120,122,\"SYMBOL_FUNCTION_CALL\",true,\"ggplot\"],[13,9,13,14,122,147,\"expr\",false,\"ggplot\"],[13,15,13,15,121,147,\"'('\",true,\"(\"],[13,16,13,32,142,147,\"expr\",false,\"aes(x = x, y = y)\"],[13,16,13,18,123,125,\"SYMBOL_FUNCTION_CALL\",true,\"aes\"],[13,16,13,18,125,142,\"expr\",false,\"aes\"],[13,19,13,19,124,142,\"'('\",true,\"(\"],[13,20,13,20,126,142,\"SYMBOL_SUB\",true,\"x\"],[13,22,13,22,127,142,\"EQ_SUB\",true,\"=\"],[13,24,13,24,128,130,\"SYMBOL\",true,\"x\"],[13,24,13,24,130,142,\"expr\",false,\"x\"],[13,25,13,25,129,142,\"','\",true,\",\"],[13,27,13,27,134,142,\"SYMBOL_SUB\",true,\"y\"],[13,29,13,29,135,142,\"EQ_SUB\",true,\"=\"],[13,31,13,31,136,138,\"SYMBOL\",true,\"y\"],[13,31,13,31,138,142,\"expr\",false,\"y\"],[13,32,13,32,137,142,\"')'\",true,\")\"],[13,33,13,33,143,147,\"')'\",true,\")\"],[13,35,13,35,148,158,\"'+'\",true,\"+\"],[14,9,14,20,156,158,\"expr\",false,\"geom_point()\"],[14,9,14,18,151,153,\"SYMBOL_FUNCTION_CALL\",true,\"geom_point\"],[14,9,14,18,153,156,\"expr\",false,\"geom_point\"],[14,19,14,19,152,156,\"'('\",true,\"(\"],[14,20,14,20,154,156,\"')'\",true,\")\"],[16,1,16,22,184,0,\"expr\",false,\"plot(data2$x, data2$y)\"],[16,1,16,4,163,165,\"SYMBOL_FUNCTION_CALL\",true,\"plot\"],[16,1,16,4,165,184,\"expr\",false,\"plot\"],[16,5,16,5,164,184,\"'('\",true,\"(\"],[16,6,16,12,170,184,\"expr\",false,\"data2$x\"],[16,6,16,10,166,168,\"SYMBOL\",true,\"data2\"],[16,6,16,10,168,170,\"expr\",false,\"data2\"],[16,11,16,11,167,170,\"'$'\",true,\"$\"],[16,12,16,12,169,170,\"SYMBOL\",true,\"x\"],[16,13,16,13,171,184,\"','\",true,\",\"],[16,15,16,21,179,184,\"expr\",false,\"data2$y\"],[16,15,16,19,175,177,\"SYMBOL\",true,\"data2\"],[16,15,16,19,177,179,\"expr\",false,\"data2\"],[16,20,16,20,176,179,\"'$'\",true,\"$\"],[16,21,16,21,178,179,\"SYMBOL\",true,\"y\"],[16,22,16,22,180,184,\"')'\",true,\")\"],[17,1,17,24,209,0,\"expr\",false,\"points(data2$x, data2$y)\"],[17,1,17,6,188,190,\"SYMBOL_FUNCTION_CALL\",true,\"points\"],[17,1,17,6,190,209,\"expr\",false,\"points\"],[17,7,17,7,189,209,\"'('\",true,\"(\"],[17,8,17,14,195,209,\"expr\",false,\"data2$x\"],[17,8,17,12,191,193,\"SYMBOL\",true,\"data2\"],[17,8,17,12,193,195,\"expr\",false,\"data2\"],[17,13,17,13,192,195,\"'$'\",true,\"$\"],[17,14,17,14,194,195,\"SYMBOL\",true,\"x\"],[17,15,17,15,196,209,\"','\",true,\",\"],[17,17,17,23,204,209,\"expr\",false,\"data2$y\"],[17,17,17,21,200,202,\"SYMBOL\",true,\"data2\"],[17,17,17,21,202,204,\"expr\",false,\"data2\"],[17,22,17,22,201,204,\"'$'\",true,\"$\"],[17,23,17,23,203,204,\"SYMBOL\",true,\"y\"],[17,24,17,24,205,209,\"')'\",true,\")\"],[19,1,19,20,235,0,\"expr\",false,\"print(mean(data2$k))\"],[19,1,19,5,215,217,\"SYMBOL_FUNCTION_CALL\",true,\"print\"],[19,1,19,5,217,235,\"expr\",false,\"print\"],[19,6,19,6,216,235,\"'('\",true,\"(\"],[19,7,19,19,230,235,\"expr\",false,\"mean(data2$k)\"],[19,7,19,10,218,220,\"SYMBOL_FUNCTION_CALL\",true,\"mean\"],[19,7,19,10,220,230,\"expr\",false,\"mean\"],[19,11,19,11,219,230,\"'('\",true,\"(\"],[19,12,19,18,225,230,\"expr\",false,\"data2$k\"],[19,12,19,16,221,223,\"SYMBOL\",true,\"data2\"],[19,12,19,16,223,225,\"expr\",false,\"data2\"],[19,17,19,17,222,225,\"'$'\",true,\"$\"],[19,18,19,18,224,225,\"SYMBOL\",true,\"k\"],[19,19,19,19,226,230,\"')'\",true,\")\"],[19,20,19,20,231,235,\"')'\",true,\")\"]","filePath":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}],".meta":{}},"normalize":{"ast":{"type":"RProject","files":[{"root":{"type":"RExpressionList","children":[{"type":"RFunctionCall","named":true,"location":[1,1,1,7],"lexeme":"library","functionName":{"type":"RSymbol","location":[1,1,1,7],"content":"library","lexeme":"library","info":{"fullRange":[1,1,1,15],"adToks":[],"id":0,"parent":3,"role":"call-name","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"arguments":[{"type":"RArgument","location":[1,9,1,14],"lexeme":"ggplot","value":{"type":"RSymbol","location":[1,9,1,14],"content":"ggplot","lexeme":"ggplot","info":{"fullRange":[1,9,1,14],"adToks":[],"id":1,"parent":2,"role":"arg-v","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"info":{"fullRange":[1,9,1,14],"adToks":[],"id":2,"parent":3,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"call-arg"}}],"info":{"fullRange":[1,1,1,15],"adToks":[],"id":3,"parent":90,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":0,"role":"el-c"}},{"type":"RFunctionCall","named":true,"location":[2,1,2,7],"lexeme":"library","functionName":{"type":"RSymbol","location":[2,1,2,7],"content":"library","lexeme":"library","info":{"fullRange":[2,1,2,14],"adToks":[],"id":4,"parent":7,"role":"call-name","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"arguments":[{"type":"RArgument","location":[2,9,2,13],"lexeme":"dplyr","value":{"type":"RSymbol","location":[2,9,2,13],"content":"dplyr","lexeme":"dplyr","info":{"fullRange":[2,9,2,13],"adToks":[],"id":5,"parent":6,"role":"arg-v","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"info":{"fullRange":[2,9,2,13],"adToks":[],"id":6,"parent":7,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"call-arg"}}],"info":{"fullRange":[2,1,2,14],"adToks":[],"id":7,"parent":90,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"el-c"}},{"type":"RFunctionCall","named":true,"location":[3,1,3,7],"lexeme":"library","functionName":{"type":"RSymbol","location":[3,1,3,7],"content":"library","lexeme":"library","info":{"fullRange":[3,1,3,14],"adToks":[],"id":8,"parent":11,"role":"call-name","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"arguments":[{"type":"RArgument","location":[3,9,3,13],"lexeme":"readr","value":{"type":"RSymbol","location":[3,9,3,13],"content":"readr","lexeme":"readr","info":{"fullRange":[3,9,3,13],"adToks":[],"id":9,"parent":10,"role":"arg-v","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"info":{"fullRange":[3,9,3,13],"adToks":[],"id":10,"parent":11,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"call-arg"}}],"info":{"fullRange":[3,1,3,14],"adToks":[],"id":11,"parent":90,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":2,"role":"el-c"}},{"type":"RBinaryOp","location":[6,6,6,7],"lhs":{"type":"RSymbol","location":[6,1,6,4],"content":"data","lexeme":"data","info":{"fullRange":[6,1,6,4],"adToks":[],"id":12,"parent":17,"role":"bin-l","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"rhs":{"type":"RFunctionCall","named":true,"location":[6,9,6,16],"lexeme":"read_csv","functionName":{"type":"RSymbol","location":[6,9,6,16],"content":"read_csv","lexeme":"read_csv","info":{"fullRange":[6,9,6,28],"adToks":[],"id":13,"parent":16,"role":"call-name","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"arguments":[{"type":"RArgument","location":[6,18,6,27],"lexeme":"'data.csv'","value":{"type":"RString","location":[6,18,6,27],"content":{"str":"data.csv","quotes":"'"},"lexeme":"'data.csv'","info":{"fullRange":[6,18,6,27],"adToks":[],"id":14,"parent":15,"role":"arg-v","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"info":{"fullRange":[6,18,6,27],"adToks":[],"id":15,"parent":16,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"call-arg"}}],"info":{"fullRange":[6,9,6,28],"adToks":[],"id":16,"parent":17,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"bin-r"}},"operator":"<-","lexeme":"<-","info":{"fullRange":[6,1,6,28],"adToks":[{"type":"RComment","location":[5,1,5,25],"lexeme":"# read data with read_csv","info":{"fullRange":[6,1,6,28],"adToks":[]}}],"id":17,"parent":90,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":3,"role":"el-c"}},{"type":"RBinaryOp","location":[7,7,7,8],"lhs":{"type":"RSymbol","location":[7,1,7,5],"content":"data2","lexeme":"data2","info":{"fullRange":[7,1,7,5],"adToks":[],"id":18,"parent":23,"role":"bin-l","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"rhs":{"type":"RFunctionCall","named":true,"location":[7,10,7,17],"lexeme":"read_csv","functionName":{"type":"RSymbol","location":[7,10,7,17],"content":"read_csv","lexeme":"read_csv","info":{"fullRange":[7,10,7,30],"adToks":[],"id":19,"parent":22,"role":"call-name","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"arguments":[{"type":"RArgument","location":[7,19,7,29],"lexeme":"'data2.csv'","value":{"type":"RString","location":[7,19,7,29],"content":{"str":"data2.csv","quotes":"'"},"lexeme":"'data2.csv'","info":{"fullRange":[7,19,7,29],"adToks":[],"id":20,"parent":21,"role":"arg-v","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"info":{"fullRange":[7,19,7,29],"adToks":[],"id":21,"parent":22,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"call-arg"}}],"info":{"fullRange":[7,10,7,30],"adToks":[],"id":22,"parent":23,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"bin-r"}},"operator":"<-","lexeme":"<-","info":{"fullRange":[7,1,7,30],"adToks":[],"id":23,"parent":90,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":4,"role":"el-c"}},{"type":"RBinaryOp","location":[9,3,9,4],"lhs":{"type":"RSymbol","location":[9,1,9,1],"content":"m","lexeme":"m","info":{"fullRange":[9,1,9,1],"adToks":[],"id":24,"parent":32,"role":"bin-l","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"rhs":{"type":"RFunctionCall","named":true,"location":[9,6,9,9],"lexeme":"mean","functionName":{"type":"RSymbol","location":[9,6,9,9],"content":"mean","lexeme":"mean","info":{"fullRange":[9,6,9,17],"adToks":[],"id":25,"parent":31,"role":"call-name","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"arguments":[{"type":"RArgument","location":[9,11,9,16],"lexeme":"data$x","value":{"type":"RAccess","location":[9,15,9,15],"lexeme":"$","accessed":{"type":"RSymbol","location":[9,11,9,14],"content":"data","lexeme":"data","info":{"fullRange":[9,11,9,14],"adToks":[],"id":26,"parent":29,"role":"acc","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"operator":"$","access":[{"type":"RArgument","location":[9,16,9,16],"lexeme":"x","value":{"type":"RSymbol","location":[9,16,9,16],"content":"x","lexeme":"x","info":{"fullRange":[9,16,9,16],"adToks":[],"id":27,"parent":28,"role":"arg-v","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"info":{"fullRange":[9,16,9,16],"adToks":[],"id":28,"parent":29,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"idx-acc"}}],"info":{"fullRange":[9,11,9,16],"adToks":[],"id":29,"parent":30,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":0,"role":"arg-v"}},"info":{"fullRange":[9,11,9,16],"adToks":[],"id":30,"parent":31,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"call-arg"}}],"info":{"fullRange":[9,6,9,17],"adToks":[],"id":31,"parent":32,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"bin-r"}},"operator":"<-","lexeme":"<-","info":{"fullRange":[9,1,9,17],"adToks":[],"id":32,"parent":90,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":5,"role":"el-c"}},{"type":"RFunctionCall","named":true,"location":[10,1,10,5],"lexeme":"print","functionName":{"type":"RSymbol","location":[10,1,10,5],"content":"print","lexeme":"print","info":{"fullRange":[10,1,10,8],"adToks":[],"id":33,"parent":36,"role":"call-name","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"arguments":[{"type":"RArgument","location":[10,7,10,7],"lexeme":"m","value":{"type":"RSymbol","location":[10,7,10,7],"content":"m","lexeme":"m","info":{"fullRange":[10,7,10,7],"adToks":[],"id":34,"parent":35,"role":"arg-v","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"info":{"fullRange":[10,7,10,7],"adToks":[],"id":35,"parent":36,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"call-arg"}}],"info":{"fullRange":[10,1,10,8],"adToks":[],"id":36,"parent":90,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":6,"role":"el-c"}},{"type":"RBinaryOp","location":[13,35,13,35],"lhs":{"type":"RFunctionCall","named":true,"infixSpecial":true,"lexeme":"data %>%\n\tggplot(aes(x = x, y = y))","location":[12,6,12,8],"functionName":{"type":"RSymbol","location":[12,6,12,8],"lexeme":"%>%","content":"%>%","info":{"id":37,"parent":52,"role":"call-name","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"arguments":[{"type":"RArgument","location":[12,1,12,4],"value":{"type":"RSymbol","location":[12,1,12,4],"content":"data","lexeme":"data","info":{"fullRange":[12,1,12,4],"adToks":[],"id":38,"parent":39,"role":"arg-v","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"lexeme":"data","info":{"id":39,"parent":52,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"call-arg"}},{"type":"RArgument","location":[13,9,13,14],"value":{"type":"RFunctionCall","named":true,"location":[13,9,13,14],"lexeme":"ggplot","functionName":{"type":"RSymbol","location":[13,9,13,14],"content":"ggplot","lexeme":"ggplot","info":{"fullRange":[13,9,13,33],"adToks":[],"id":40,"parent":50,"role":"call-name","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"arguments":[{"type":"RArgument","location":[13,16,13,32],"lexeme":"aes(x = x, y = y)","value":{"type":"RFunctionCall","named":true,"location":[13,16,13,18],"lexeme":"aes","functionName":{"type":"RSymbol","location":[13,16,13,18],"content":"aes","lexeme":"aes","info":{"fullRange":[13,16,13,32],"adToks":[],"id":41,"parent":48,"role":"call-name","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"arguments":[{"type":"RArgument","location":[13,20,13,20],"lexeme":"x","name":{"type":"RSymbol","location":[13,20,13,20],"content":"x","lexeme":"x","info":{"fullRange":[13,20,13,20],"adToks":[],"id":42,"parent":44,"role":"arg-n","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"value":{"type":"RSymbol","location":[13,24,13,24],"content":"x","lexeme":"x","info":{"fullRange":[13,24,13,24],"adToks":[],"id":43,"parent":44,"role":"arg-v","index":1,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"info":{"fullRange":[13,20,13,20],"adToks":[],"id":44,"parent":48,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"call-arg"}},{"type":"RArgument","location":[13,27,13,27],"lexeme":"y","name":{"type":"RSymbol","location":[13,27,13,27],"content":"y","lexeme":"y","info":{"fullRange":[13,27,13,27],"adToks":[],"id":45,"parent":47,"role":"arg-n","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"value":{"type":"RSymbol","location":[13,31,13,31],"content":"y","lexeme":"y","info":{"fullRange":[13,31,13,31],"adToks":[],"id":46,"parent":47,"role":"arg-v","index":1,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"info":{"fullRange":[13,27,13,27],"adToks":[],"id":47,"parent":48,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":2,"role":"call-arg"}}],"info":{"fullRange":[13,16,13,32],"adToks":[],"id":48,"parent":49,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":0,"role":"arg-v"}},"info":{"fullRange":[13,16,13,32],"adToks":[],"id":49,"parent":50,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"call-arg"}}],"info":{"fullRange":[13,9,13,33],"adToks":[],"id":50,"parent":51,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":0,"role":"arg-v"}},"lexeme":"ggplot","info":{"id":51,"parent":52,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":2,"role":"call-arg"}}],"info":{"adToks":[],"id":52,"parent":55,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","role":"bin-l"}},"rhs":{"type":"RFunctionCall","named":true,"location":[14,9,14,18],"lexeme":"geom_point","functionName":{"type":"RSymbol","location":[14,9,14,18],"content":"geom_point","lexeme":"geom_point","info":{"fullRange":[14,9,14,20],"adToks":[],"id":53,"parent":54,"role":"call-name","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"arguments":[],"info":{"fullRange":[14,9,14,20],"adToks":[],"id":54,"parent":55,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":1,"role":"bin-r"}},"operator":"+","lexeme":"+","info":{"fullRange":[12,1,14,20],"adToks":[],"id":55,"parent":90,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R","index":7,"role":"el-c"}},{"type":"RFunctionCall","named":true,"location":[16,1,16,4],"lexeme":"plot","functionName":{"type":"RSymbol","location":[16,1,16,4],"content":"plot","lexeme":"plot","info":{"fullRange":[16,1,16,22],"adToks":[],"id":56,"parent":67,"role":"call-name","index":0,"nest":0,"file":"/tmp/tmp-5315-Q301wS5nqQRL-.R"}},"arguments":[{"type":"RArgument","location":[16,6,16,12],"lexeme":"data2$x","value":{"type":"RAccess","location":[16,11,16,11],"lexeme":"$","accessed":{"type":"RSymbol","location":[16,6,16,10],"content":"data2","lexeme":"data2","info":{"fullRange":[16,6,16,10],"adToks":[],"id":57,"parent":60,"role":"acc","index":0,"nest":0,"fi
... [1030055 more characters cut, run the example to see the whole response]
```

</details>
</li>

<li> <b><code>request-query</code> (request)</b>
<details open> 

<summary> Show Details </summary>

```json
{"type":"request-query","id":"2","filetoken":"x","query":[{"type":"compound","query":"call-context","commonArguments":{"kind":"visualize","subkind":"text","callTargets":"global"},"arguments":[{"callName":"^mean$"},{"callName":"^print$","callTargets":"local"}]}]}
```

</details>
</li>

<li> <code>response-query</code> (response)
<details> 

<summary> Show Details </summary>

```json
{"type":"response-query","id":"2","results":{"call-context":{".meta":{},"kinds":{"visualize":{"subkinds":{"text":[{"id":31,"name":"mean","calls":["built-in:mean"]},{"id":87,"name":"mean","calls":["built-in:mean"]}]}}}},".meta":{}}}
```

</details>
</li>
</ol>

The complete round-trip covers validating the messages as well as starting and stopping the internal mock server.

</details>

<hr>

<details>
<summary style="color:gray">Message schema (<code>request-query</code>)</summary>

For the definition of the hello message, please see it's implementation at [`./src/cli/repl/server/messages/message-query.ts`](https://github.com/flowr-analysis/flowr/tree/main/src/cli/repl/server/messages/message-query.ts).

- _Request a query to be run on the file analysis information._ (object)
    - **type** [required] _The type of the message._ (string)
        Only allows: 'request-query'
    - **id** [optional] _If you give the id, the response will be sent to the client with the same id._ (string)
    - **filetoken** [required] _The filetoken of the file/data retrieved from the analysis request._ (string)
    - **query** [required] _The query to run on the file analysis information._ (array)
    Valid item types:
        - _A virtual or an active query!_ (alternatives)
            - _Supported queries_ (alternatives)
                - _Call context query used to find calls in the dataflow graph_ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'call-context'
                    - **callName** [required] _Regex regarding the function name!_ (string)
                    - **callNameExact** [optional] _Should we automatically add the `^` and `$` anchors to the regex to make it an exact match?_ (boolean)
                    - **kind** [optional] _The kind of the call, this can be used to group calls together (e.g., linking `plot` to `visualize`). Defaults to `.`_ (string)
                    - **subkind** [optional] _The subkind of the call, this can be used to uniquely identify the respective call type when grouping the output (e.g., the normalized name, linking `ggplot` to `plot`). Defaults to `.`_ (string)
                    - **callTargets** [optional] _Call targets the function may have. This defaults to `any`. Request this specifically to gain all call targets we can resolve._ (string)
                        Only allows: 'global', 'must-include-global', 'local', 'must-include-local', 'any'
                    - **callTargetNamespace** [optional] _Only keep calls that resolve to (or are explicitly qualified with) this package (e.g. `bar` to find `bar::foo`)._ (string)
                    - **ignoreParameterValues** [optional] _Should we ignore default values for parameters in the results?_ (boolean)
                    - **includeAliases** [optional] _Consider a case like `f <- function_of_interest`, do you want uses of `f` to be included in the results?_ (boolean)
                    - **fileFilter** [optional] _Filter that, when set, a node's file attribute must match to be considered_ (object)
                        - **fileFilter** [required] _Regex that a node's file attribute must match to be considered_ (string)
                        - **includeUndefinedFiles** [optional] _If `fileFilter` is set, but a nodes `file` attribute is `undefined`, should we include it in the results? Defaults to `true`._ (boolean)
                    - **linkTo** [optional] _Links the current call to the last call of the given kind. This way, you can link a call like `points` to the latest graphics plot etc._ (alternatives)
                        - (alternatives)
                            - _Links the current call to the last call of the given kind. This way, you can link a call like `points` to the latest graphics plot etc._ (object)
                                - **type** [required] _The type of the linkTo sub-query._ (string)
                                    Only allows: 'link-to-last-call'
                                - **callName** [required] _Test regarding the function name of the last call. Similar to `callName`, strings are interpreted as a regular expression, and string arrays are checked for containment._ (alternatives)
                                    - (string)
                                    - (array)
                                    Valid item types:
                                        - (string)
                                - **ignoreIf** [optional] _Should we ignore this (source) call? Currently, there is no well working serialization for this._ (function)
                                - **cascadeIf** [optional] _Should we continue searching after the link was created? Currently, there is no well working serialization for this._ (function)
                                - **attachLinkInfo** [optional] _Additional information to attach to the link._ (object)
                            - _Allows to link nested calls to their parent calls. This way, you can link an `assert_equal` call to the parent `test_that` call etc._ (object)
                                - **type** [required] _The type of the linkTo sub-query._ (string)
                                    Only allows: 'link-to-nested-call'
                                - **callName** [required] _Test regarding the function name of the last call. Similar to `callName`, strings are interpreted as a regular expression, and string arrays are checked for containment._ (alternatives)
                                    - (string)
                                    - (array)
                                    Valid item types:
                                        - (string)
                                - **ignoreIf** [optional] _Should we ignore this (source) call? Currently, there is no well working serialization for this._ (function)
                                - **attachLinkInfo** [optional] _Additional information to attach to the link._ (object)
                        - (array)
                        Valid item types:
                            - (alternatives)
                                - _Links the current call to the last call of the given kind. This way, you can link a call like `points` to the latest graphics plot etc._ (object)
                                    - **type** [required] _The type of the linkTo sub-query._ (string)
                                        Only allows: 'link-to-last-call'
                                    - **callName** [required] _Test regarding the function name of the last call. Similar to `callName`, strings are interpreted as a regular expression, and string arrays are checked for containment._ (alternatives)
                                        - (string)
                                        - (array)
                                        Valid item types:
                                            - (string)
                                    - **ignoreIf** [optional] _Should we ignore this (source) call? Currently, there is no well working serialization for this._ (function)
                                    - **cascadeIf** [optional] _Should we continue searching after the link was created? Currently, there is no well working serialization for this._ (function)
                                    - **attachLinkInfo** [optional] _Additional information to attach to the link._ (object)
                                - _Allows to link nested calls to their parent calls. This way, you can link an `assert_equal` call to the parent `test_that` call etc._ (object)
                                    - **type** [required] _The type of the linkTo sub-query._ (string)
                                        Only allows: 'link-to-nested-call'
                                    - **callName** [required] _Test regarding the function name of the last call. Similar to `callName`, strings are interpreted as a regular expression, and string arrays are checked for containment._ (alternatives)
                                        - (string)
                                        - (array)
                                        Valid item types:
                                            - (string)
                                    - **ignoreIf** [optional] _Should we ignore this (source) call? Currently, there is no well working serialization for this._ (function)
                                    - **attachLinkInfo** [optional] _Additional information to attach to the link._ (object)
                - _The config query retrieves the current configuration of the flowR instance and optionally also updates it._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'config'
                    - **update** [optional] _An optional partial configuration to update the current configuration with before returning it. Only the provided fields will be updated, all other fields will remain unchanged._ (object)
                    - **inspect** [optional] _An optional `.`-separated path (as a string array) to read a single configuration value instead of returning the whole configuration._ (array)
                    Valid item types:
                        - (string)
                    - **reset** [optional] _If true, discard every prior update and revert to the config the analyzer was created with, before returning it._ (boolean)
                - _The control flow query provides the control flow graph of the analysis, optionally simplified._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'control-flow'
                    - **config** [optional] _Optional configuration for the control flow query._ (object)
                        - **simplificationPasses** _The simplification passes to apply to the control flow graph. If unset, the default simplification order will be used._ (array)
                        Valid item types:
                            - (string)
                                Only allows: 'unique-cf-sets', 'analyze-dead-code', 'remove-dead-code', 'to-basic-blocks'
                - _A query to compute the Call Graph of the analyzed project._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'call-graph'
                    - **expandLibraryInternals** [optional] _Expand library/built-in leaf calls into their internal callees via the signature database (default false)._ (boolean)
                    - **reportUnreachable** [optional] _Also report the calls that top-level execution never reaches (default false)._ (boolean)
                - _Returns the dataflow graph, on request with a simplified view on it and its clusters. There is no need to pass it multiple times!_ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'dataflow'
                    - **environments** [optional] _Whether to include the environments of the vertices and function definitions (default: true). They make up most of the answer, so leave them out if only the graph itself is of interest._ (boolean)
                    - **simplified** [optional] _Also return the graph reduced to definitions, uses, and calls, which is easier to read (default: false)._ (boolean)
                    - **clusters** [optional] _Also return the connected parts of the graph (default: false)._ (boolean)
                - _Either returns all function definitions alongside whether they are recursive, or just those matching the filters._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'does-call'
                    - **queryId** [optional] _An optional unique identifier for this query, to identify it in the output._ (string)
                    - **call** [required] _The function from which calls are being made. This is a slicing criterion that resolves to a function definition node._ (string)
                    - **calls** [required] _The constraints on which functions are being called. This can be a combination of name-based or id-based constraints, combined with logical operators (and, or, one-of)._ (object)
                    - **expandLibraryInternals** [optional] _Expand a reached library/built-in leaf call into its internal callees via the signature database and match constraints against those too (default false)._ (boolean)
                - _Alias of @dataflow with {"simplified":true}._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'dataflow-lens'
                - _The abstract interpretation query retrieves inferred abstract values_ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'absint'
                    - **inference** [required] _The type of abstract interpretation inference._ (string)
                        Only allows: 'df-shape'
                    - **criteria** [optional] _The slicing criteria of the nodes to get the inferred abstract values for. Without them, the answer is the state at the end of the program, given per node (as `$id`) if batched with queries naming criteria._ (array)
                    Valid item types:
                        - (string)
                - _The taint query conducts taint analyses and returns their results._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'taint'
                    - **defs** [required] _The taint analyses to run._ (array)
                    Valid item types:
                        - (string)
                            Only allows: 'normalization-constant', 'normalization-reach', 'security', 'randomness', 'determinism', 'secret'
                    - **recordProvenance** [optional] _Whether to record where the taints of the findings originate from._ (boolean)
                - _The file query finds files in the project based on their roles and path patterns._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'files'
                    - **roles** [optional] _Optional roles of the files to query. If not provided, all roles are considered._ (array)
                    Valid item types:
                        - (string)
                            Only allows: 'description', 'namespace', 'news', 'vignette', 'test', 'install', 'data', 'documentation', 'license', 'virtual-env', 'manifest', 'startup', 'environment', 'source', 'other'
                    - **matchesPathRegex** [optional] _An optional regular expression to match the file paths against._ (string)
                - _Alias of @normalized-ast, only its `idMap`._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'id-map'
                - _The normalized AST query simply returns the normalized AST, there is no need to pass it multiple times!_ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'normalized-ast'
                - _Alias of @dataflow with {"clusters":true}._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'dataflow-cluster'
                - _Slice query used to slice the dataflow graph_ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'static-slice'
                    - **criteria** [required] _The slicing criteria to use._ (array)
                    Valid item types:
                        - (string)
                    - **direction** [optional] _The direction to slice in. Defaults to backward slicing if unset._ (string)
                        Only allows: 'backward', 'forward'
                    - **from** [optional] _Keep only what lies on a path from these criteria to the `criteria` (a dice), which fixes the direction._ (array)
                    Valid item types:
                        - (string)
                    - **provenance** [optional] _Only follow the dataflow back: cheaper and coarser than a slice, as it neither tells the calls of a function apart nor follows into the functions called._ (boolean)
                    - **withinFunction** [optional] _With `provenance`, stop at the function definition the criterion is in._ (boolean)
                    - **removal** [optional] _Compute the removal slice instead: the code that only exists for the criteria, which can go while the rest keeps working. The result holds the removed statements, the reconstruction the program without them._ (boolean)
                    - **name** [optional] _What to call this slice: the results are keyed by it instead of by the serialized query._ (string)
                    - **noReconstruction** [optional] _Do not reconstruct the slice into readable code._ (boolean)
                    - **noMagicComments** [optional] _Should the magic comments (force-including lines within the slice) be ignored?_ (boolean)
                    - **inlineSources** [optional] _Inline resolvable source() calls into the reconstruction so the result is a single self-contained R text; "banner" marks where each spliced file begins and ends with a banner comment naming it._ (alternatives)
                        - (boolean)
                        - (string)
                            Only allows: 'banner'
                    - **inlineFull** [optional] _Inline all files into the reconstruction, in flowR's loading order and independent of whether they are sourced explicitly; "banner" precedes every file with a banner comment naming it._ (alternatives)
                        - (boolean)
                        - (string)
                            Only allows: 'banner'
                    - **includeCallees** [optional] _If set (and slicing backward), continue the slice past a function-definition boundary, also including the definition's binding and call sites, if the callers can influence what the slice holds or it has a side effect like printing._ (boolean)
                    - **perFile** [optional] _Reconstruct the slice as the project's files, reported in `reconstruct.files` in loading order with their paths, instead of only the entry file._ (boolean)
                    - **reportPackages** [optional] _Also report the packages the slice calls into, i.e. what this selection needs installed rather than what the whole program loads._ (boolean)
                - _Alias of @static-slice with {"provenance":true,"noReconstruction":true}, for one `criterion`, only the ids, and `withinFunction` is called `restrictFdef`._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'provenance'
                    - **criterion** [required] _The slicing criterion to use, the only one of the `criteria`._ (string)
                    - **restrictFdef** [optional] _With `provenance`, stop at the function definition the criterion is in._ (boolean)
                - _Input Sources query definition_ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'input-sources'
                    - **criterion** [required] _The slicing criterion or array of criteria to use._ (alternatives)
                        - (string)
                        - (array)
                        Valid item types:
                            - (string)
                    - **config** [optional] (object)
                        - **pure** [optional] _Deterministic/pure functions: functions that preserve constantness of their inputs (e.g., arithmetic, parse)._ (array)
                        Valid item types:
                            - (string)
                        - **file** [optional] _Functions that read from the filesystem and produce data (e.g., read.csv, readRDS)._ (array)
                        Valid item types:
                            - (string)
                        - **tempfile** [optional] _Functions that produce a temporary file path, which on its own touches no file system (e.g., tempfile, tempdir)._ (array)
                        Valid item types:
                            - (string)
                        - **glob** [optional] _Functions that answer with the paths they match at run time (e.g., list.files, Sys.glob)._ (array)
                        Valid item types:
                            - (string)
                        - **net** [optional] _Functions that fetch data from the network (e.g., download.file, url connections)._ (array)
                        Valid item types:
                            - (string)
                        - **rand** [optional] _Functions that produce randomness (e.g., runif, rnorm)._ (array)
                        Valid item types:
                            - (string)
                        - **system** [optional] _Functions that execute system commands (e.g., system, system2, shell, pipe)._ (array)
                        Valid item types:
                            - (string)
                        - **ffi** [optional] _Functions that call native code via the R FFI (.C, .Call, .Fortran, .External, dyn.load)._ (array)
                        Valid item types:
                            - (string)
                        - **lang** [optional] _Functions that produce language objects (e.g., substitute, quote, bquote, expression)._ (array)
                        Valid item types:
                            - (string)
                        - **options** [optional] _Functions that access or set global options (e.g., options, getOption)._ (array)
                        Valid item types:
                            - (string)
                        - **cmdline** [optional] _Functions that hand back what the program was invoked with (e.g., commandArgs)._ (array)
                        Valid item types:
                            - (string)
                        - **user** [optional] _Functions that read interactive user input (e.g., file.choose, readline, menu, askYesNo)._ (array)
                        Valid item types:
                            - (string)
                        - **sanitizers** [optional] _Functions whose result counts as a derived constant whatever flows in (e.g., an escaping function)._ (array)
                        Valid item types:
                            - (string)
                        - **evaluating** [optional] _Functions that evaluate code or look up names at run time, whose result is unknown (e.g., eval, do.call, exists)._ (array)
                        Valid item types:
                            - (string)
                        - **editing** [optional] _Functions that cut or replace parts of a string, undoing what a sanitizer escaped (e.g., gsub, substr)._ (array)
                        Valid item types:
                            - (string)
                        - **linkedObjects** [optional] _Objects a framework provides without a definition in the code, e.g. shiny's input._ (array)
                        Valid item types:
                            - (object)
                                - **name** [required] _Name of the object, e.g. input._ (string)
                                - **type** [required] _How reads of the object (or of its fields) are classified._ (string)
                                    Only allows: 'param', 'file', 'tempfile', 'glob', 'net', 'rand', 'system', 'ffi', 'lang', 'options', 'cmdline', 'user', 'const', 'scope', 'dconst', 'unknown'
                                - **withParams** [optional] _Only link the object if the function binding it declares all of these parameters as well._ (array)
                                Valid item types:
                                    - (string)
                        - **linkedEntryPoints** [optional] _Calls that hand a function to a framework, which binds its objects to the parameters by position._ (array)
                        Valid item types:
                            - (object)
                                - **call** [required] _The call taking the function, e.g. shiny::shinyApp._ (string)
                                - **argName** [required] _Name of the argument holding the function._ (string)
                                - **argIdx** [required] _Index of that argument when it is passed positionally._ (number)
                                - **params** [required] _Which linkedObject the framework binds to each parameter, by position._ (array)
                                Valid item types:
                                    - (string)
                                        Only allows: 'null'
                - _The dependencies query retrieves and returns the set of all dependencies in the dataflow graph, which includes libraries, sourced files, read data, and written data._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'dependencies'
                    - **ignoreDefaultFunctions** [optional] _Should the set of functions that are detected by default be ignored/skipped? Defaults to false._ (boolean)
                    - **libraryFunctions** [optional] _The set of library functions to search for._ (array)
                    Valid item types:
                        - (object)
                            - **name** [required] _The name of the library function._ (string)
                            - **package** [optional] _The package name of the library function_ (string)
                            - **argIdx** [optional] _The index of the argument that contains the library name, `unnamed` for any argument given without a name._ (alternatives)
                                - (number)
                                - (string)
                                    Only allows: 'unnamed'
                            - **argName** [optional] _The name of the argument that contains the library name._ (string)
                            - **resolveValue** [optional] _Whether to resolve the value of the argument when it is no constant (`library` resolves it as a package name, as `library` does when `character.only` is set)._ (alternatives)
                                - (boolean)
                                - (string)
                                    Only allows: 'library'
                            - **defaultValue** [optional] _The value to report when the call names none._ (string)
                            - **ignoreIf** [optional] _When a call of the function is no dependency after all, e.g. `arg-missing` if the argument is not given._ (string)
                                Only allows: 'arg-missing', 'mode-only-read', 'mode-only-write', 'arg-true', 'arg-false'
                    - **remoteFunctions** [optional] _The set of remote functions to search for._ (array)
                    Valid item types:
                        - (object)
                            - **name** [required] _The name of the library function._ (string)
                            - **package** [optional] _The package name of the library function_ (string)
                            - **argIdx** [optional] _The index of the argument that contains the library name, `unnamed` for any argument given without a name._ (alternatives)
                                - (number)
                                - (string)
                                    Only allows: 'unnamed'
                            - **argName** [optional] _The name of the argument that contains the library name._ (string)
                            - **resolveValue** [optional] _Whether to resolve the value of the argument when it is no constant (`library` resolves it as a package name, as `library` does when `character.only` is set)._ (alternatives)
                                - (boolean)
                                - (string)
                                    Only allows: 'library'
                            - **defaultValue** [optional] _The value to report when the call names none._ (string)
                            - **ignoreIf** [optional] _When a call of the function is no dependency after all, e.g. `arg-missing` if the argument is not given._ (string)
                                Only allows: 'arg-missing', 'mode-only-read', 'mode-only-write', 'arg-true', 'arg-false'
                    - **sourceFunctions** [optional] _The set of source functions to search for._ (array)
                    Valid item types:
                        - (object)
                            - **name** [required] _The name of the library function._ (string)
                            - **package** [optional] _The package name of the library function_ (string)
                            - **argIdx** [optional] _The index of the argument that contains the library name, `unnamed` for any argument given without a name._ (alternatives)
                                - (number)
                                - (string)
                                    Only allows: 'unnamed'
                            - **argName** [optional] _The name of the argument that contains the library name._ (string)
                            - **resolveValue** [optional] _Whether to resolve the value of the argument when it is no constant (`library` resolves it as a package name, as `library` does when `character.only` is set)._ (alternatives)
                                - (boolean)
                                - (string)
                                    Only allows: 'library'
                            - **defaultValue** [optional] _The value to report when the call names none._ (string)
                            - **ignoreIf** [optional] _When a call of the function is no dependency after all, e.g. `arg-missing` if the argument is not given._ (string)
                                Only allows: 'arg-missing', 'mode-only-read', 'mode-only-write', 'arg-true', 'arg-false'
                    - **readFunctions** [optional] _The set of read functions to search for._ (array)
                    Valid item types:
                        - (object)
                            - **name** [required] _The name of the library function._ (string)
                            - **package** [optional] _The package name of the library function_ (string)
                            - **argIdx** [optional] _The index of the argument that contains the library name, `unnamed` for any argument given without a name._ (alternatives)
                                - (number)
                                - (string)
                                    Only allows: 'unnamed'
                            - **argName** [optional] _The name of the argument that contains the library name._ (string)
                            - **resolveValue** [optional] _Whether to resolve the value of the argument when it is no constant (`library` resolves it as a package name, as `library` does when `character.only` is set)._ (alternatives)
                                - (boolean)
                                - (string)
                                    Only allows: 'library'
                            - **defaultValue** [optional] _The value to report when the call names none._ (string)
                            - **ignoreIf** [optional] _When a call of the function is no dependency after all, e.g. `arg-missing` if the argument is not given._ (string)
                                Only allows: 'arg-missing', 'mode-only-read', 'mode-only-write', 'arg-true', 'arg-false'
                    - **writeFunctions** [optional] _The set of write functions to search for._ (array)
                    Valid item types:
                        - (object)
                            - **name** [required] _The name of the library function._ (string)
                            - **package** [optional] _The package name of the library function_ (string)
                            - **argIdx** [optional] _The index of the argument that contains the library name, `unnamed` for any argument given without a name._ (alternatives)
                                - (number)
                                - (string)
                                    Only allows: 'unnamed'
                            - **argName** [optional] _The name of the argument that contains the library name._ (string)
                            - **resolveValue** [optional] _Whether to resolve the value of the argument when it is no constant (`library` resolves it as a package name, as `library` does when `character.only` is set)._ (alternatives)
                                - (boolean)
                                - (string)
                                    Only allows: 'library'
                            - **defaultValue** [optional] _The value to report when the call names none._ (string)
                            - **ignoreIf** [optional] _When a call of the function is no dependency after all, e.g. `arg-missing` if the argument is not given._ (string)
                                Only allows: 'arg-missing', 'mode-only-read', 'mode-only-write', 'arg-true', 'arg-false'
                    - **visualizeFunctions** [optional] _The set of visualize functions to search for._ (array)
                    Valid item types:
                        - (object)
                            - **name** [required] _The name of the library function._ (string)
                            - **package** [optional] _The package name of the library function_ (string)
                            - **argIdx** [optional] _The index of the argument that contains the library name, `unnamed` for any argument given without a name._ (alternatives)
                                - (number)
                                - (string)
                                    Only allows: 'unnamed'
                            - **argName** [optional] _The name of the argument that contains the library name._ (string)
                            - **resolveValue** [optional] _Whether to resolve the value of the argument when it is no constant (`library` resolves it as a package name, as `library` does when `character.only` is set)._ (alternatives)
                                - (boolean)
                                - (string)
                                    Only allows: 'library'
                            - **defaultValue** [optional] _The value to report when the call names none._ (string)
                            - **ignoreIf** [optional] _When a call of the function is no dependency after all, e.g. `arg-missing` if the argument is not given._ (string)
                                Only allows: 'arg-missing', 'mode-only-read', 'mode-only-write', 'arg-true', 'arg-false'
                    - **transformFunctions** [optional] _The set of transform functions to search for._ (array)
                    Valid item types:
                        - (object)
                            - **name** [required] _The name of the library function._ (string)
                            - **package** [optional] _The package name of the library function_ (string)
                            - **argIdx** [optional] _The index of the argument that contains the library name, `unnamed` for any argument given without a name._ (alternatives)
                                - (number)
                                - (string)
                                    Only allows: 'unnamed'
                            - **argName** [optional] _The name of the argument that contains the library name._ (string)
                            - **resolveValue** [optional] _Whether to resolve the value of the argument when it is no constant (`library` resolves it as a package name, as `library` does when `character.only` is set)._ (alternatives)
                                - (boolean)
                                - (string)
                                    Only allows: 'library'
                            - **defaultValue** [optional] _The value to report when the call names none._ (string)
                            - **ignoreIf** [optional] _When a call of the function is no dependency after all, e.g. `arg-missing` if the argument is not given._ (string)
                                Only allows: 'arg-missing', 'mode-only-read', 'mode-only-write', 'arg-true', 'arg-false'
                    - **testFunctions** [optional] _The set of test functions to search for._ (array)
                    Valid item types:
                        - (object)
                            - **name** [required] _The name of the library function._ (string)
                            - **package** [optional] _The package name of the library function_ (string)
                            - **argIdx** [optional] _The index of the argument that contains the library name, `unnamed` for any argument given without a name._ (alternatives)
                                - (number)
                                - (string)
                                    Only allows: 'unnamed'
                            - **argName** [optional] _The name of the argument that contains the library name._ (string)
                            - **resolveValue** [optional] _Whether to resolve the value of the argument when it is no constant (`library` resolves it as a package name, as `library` does when `character.only` is set)._ (alternatives)
                                - (boolean)
                                - (string)
                                    Only allows: 'library'
                            - **defaultValue** [optional] _The value to report when the call names none._ (string)
                            - **ignoreIf** [optional] _When a call of the function is no dependency after all, e.g. `arg-missing` if the argument is not given._ (string)
                                Only allows: 'arg-missing', 'mode-only-read', 'mode-only-write', 'arg-true', 'arg-false'
                    - **statisticsFunctions** [optional] _The set of statistics functions to search for._ (array)
                    Valid item types:
                        - (object)
                            - **name** [required] _The name of the library function._ (string)
                            - **package** [optional] _The package name of the library function_ (string)
                            - **argIdx** [optional] _The index of the argument that contains the library name, `unnamed` for any argument given without a name._ (alternatives)
                                - (number)
                                - (string)
                                    Only allows: 'unnamed'
                            - **argName** [optional] _The name of the argument that contains the library name._ (string)
                            - **resolveValue** [optional] _Whether to resolve the value of the argument when it is no constant (`library` resolves it as a package name, as `library` does when `character.only` is set)._ (alternatives)
                                - (boolean)
                                - (string)
                                    Only allows: 'library'
                            - **defaultValue** [optional] _The value to report when the call names none._ (string)
                            - **ignoreIf** [optional] _When a call of the function is no dependency after all, e.g. `arg-missing` if the argument is not given._ (string)
                                Only allows: 'arg-missing', 'mode-only-read', 'mode-only-write', 'arg-true', 'arg-false'
                    - **interactiveFunctions** [optional] _The set of interactive functions to search for._ (array)
                    Valid item types:
                        - (object)
                            - **name** [required] _The name of the library function._ (string)
                            - **package** [optional] _The package name of the library function_ (string)
                            - **argIdx** [optional] _The index of the argument that contains the library name, `unnamed` for any argument given without a name._ (alternatives)
                                - (number)
                                - (string)
                                    Only allows: 'unnamed'
                            - **argName** [optional] _The name of the argument that contains the library name._ (string)
                            - **resolveValue** [optional] _Whether to resolve the value of the argument when it is no constant (`library` resolves it as a package name, as `library` does when `character.only` is set)._ (alternatives)
                                - (boolean)
                                - (string)
                                    Only allows: 'library'
                            - **defaultValue** [optional] _The value to report when the call names none._ (string)
                            - **ignoreIf** [optional] _When a call of the function is no dependency after all, e.g. `arg-missing` if the argument is not given._ (string)
                                Only allows: 'arg-missing', 'mode-only-read', 'mode-only-write', 'arg-true', 'arg-false'
                    - **enabledCategories** [optional] _A set of flags that determines what types of dependencies are searched for. If unset, all dependency types are searched for._ (array)
                    Valid item types:
                        - (string)
                    - **focus** [optional] _Focus on the dependencies at these slicing criteria: the result names every node taking part in them in `.meta.focus`._ (array)
                    Valid item types:
                        - (string)
                    - **assumedPackages** [optional] _Also report the base packages R attaches on startup (e.g. `stats` for a bare `sd()`) that the code uses but never asks for explicitly, as `library` entries marked `implicit`. `base` is reported too, additionally marked `alwaysAttached`. Defaults to false._ (boolean)
                    - **additionalCategories** [optional] _A set of additional, user-supplied dependency categories, whose results will be included in the query return value. Using the name of a built-in category extends it instead of replacing it._ (object)
                        Only allows: '[object Object]'
                - _The location map query retrieves the location of every id in the ast._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'location-map'
                    - **ids** [optional] _Optional list of ids to filter the results by._ (array)
                    Valid item types:
                        - (string)
                    - **span** [optional] _How much of the source the reported range covers: the token itself (default), the whole subtree of the node, or the top-level statement it belongs to._ (string)
                        Only allows: 'token', 'full', 'statement'
                - _The search query searches the normalized AST and dataflow graph for nodes that match the given search query._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'search'
                    - **search** [required] _The search to execute, built with the search API, e.g., `Q.var('x').build()`._ (object)
                - _Happens-Before tracks whether a always happens before b._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'happens-before'
                    - **a** [required] _The first slicing criterion._ (string)
                    - **b** [required] _The second slicing criterion._ (string)
                - _Returns what flowR knows about the function definitions of the program (recursion, higher-order functions, exceptions, properties, and what they ask of their calls), for all of them or just those matching the filter._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'inspect-function'
                    - **report** [optional] _What to report about each function, everything if left out._ (array)
                    Valid item types:
                        - (string)
                            Only allows: 'recursive', 'higher-order', 'exceptions', 'props', 'guards'
                    - **filter** [optional] _If given, only function definitions that match one of the given slicing criteria are considered. Each criterion can be either `line:column`, `line@variable-name`, or `$id`, where the latter directly specifies the node id of the function definition to be considered._ (array)
                    Valid item types:
                        - [required] (string)
                    - **formals** [optional] _For `props` and `guards`, keep only what is said about the formals written as one of these names._ (array)
                    Valid item types:
                        - (string)
                    - **natives** [optional] _For `props` and `guards`, the native routines of the analyzed package (as the signature database records them), whose purity, concurrency, and contracts the calls to them inherit._ (array)
                    Valid item types:
                        - (object)
                    - **maxDepth** [optional] _For `props`, how far a value is followed back through names and calls when deciding what a formal stands for (default 6)._ (number)
                    - **only** [optional] _For `props`, infer only what the formals do, or only what the function itself does; both are inferred when this is left out._ (string)
                        Only allows: 'arguments', 'function'
                    - **props** [optional] _For `props`, keep only these properties, named as the ArgProp/CallProp/SemanticCallTag members they are._ (array)
                    Valid item types:
                        - (string)
                            Only allows: 'Forced', 'NoDefault', 'Alias', 'Value', 'Shape', 'Flag', 'Resource', 'Written', 'Nse', 'Callee', 'Presence', 'Bounds', 'Atomic', 'Handle', 'Lazy', 'Injectable', 'Deparsed', 'Optional', 'Required', 'Guarded', 'Pure', 'MayPure', 'Throws', 'Invisible', 'Generic', 'Method', 'Scope', 'NonDet', 'Ambient', 'Configures', 'Ffi', 'Lang', 'Strict', 'Concurrent', 'Primitive', 'Random', 'File', 'TempFile', 'Network', 'Process', 'User', 'Interactive', 'CommandLine', 'Glob', 'Graphics', 'Console', 'Database', 'Opens', 'Closes', 'Reads', 'Writes', 'Prints', 'Narrows', 'Edits', 'Statistics', 'Transforms', 'Deprecated', 'Eval', 'Html', 'JavaScript', 'LoadsPackage', 'AttachesPackage', 'ChecksPackage', 'DetachesPackage', 'Declares', 'Frames', 'AsksExistence', 'GetsIfPresent', 'ListsNames', 'ShowsValue', 'SetDifference', 'EndsDocument', 'RecordsPlot', 'SetsParentEnv', 'DrawsPoints', 'DrawsLines', 'DrawsBars', 'DrawsAreas', 'DrawsDistribution', 'DrawsTiles', 'DrawsPie', 'DrawsMap', 'DrawsText', 'MapsAesthetics', 'ArrangesPlots', 'BuildsTable', 'ContinuousScale', 'DiscreteScale'
                    - **kind** [optional] _For `guards`, keep only the conditions the function checks itself, or only those R checks for it._ (string)
                        Only allows: 'explicit', 'implicit'
                    - **onlyPure** [optional] _For `guards`, keep only the conditions failing before any side effect._ (boolean)
                    - **builtIns** [optional] _For `guards`, also state what these functions of R ask for, written `name` or `pkg::name`._ (array)
                    Valid item types:
                        - (string)
                - _Alias of @inspect-function with {"report":["exceptions"]}._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'inspect-exception'
                    - **filter** [optional] _If given, only function definitions that match one of the given slicing criteria are considered. Each criterion can be either `line:column`, `line@variable-name`, or `$id`, where the latter directly specifies the node id of the function definition to be considered._ (array)
                    Valid item types:
                        - [required] (string)
                - _Alias of @inspect-function with {"report":["higher-order"]}._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'inspect-higher-order'
                    - **filter** [optional] _If given, only function definitions that match one of the given slicing criteria are considered. Each criterion can be either `line:column`, `line@variable-name`, or `$id`, where the latter directly specifies the node id of the function definition to be considered._ (array)
                    Valid item types:
                        - [required] (string)
                - _Alias of @inspect-function with {"report":["recursive"]}._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'inspect-recursion'
                    - **filter** [optional] _If given, only function definitions that match one of the given slicing criteria are considered. Each criterion can be either `line:column`, `line@variable-name`, or `$id`, where the latter directly specifies the node id of the function definition to be considered._ (array)
                    Valid item types:
                        - [required] (string)
                - _Alias of @inspect-function with {"report":["props"]}._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'inspect-fn-props'
                    - **filter** [optional] _If given, only function definitions that match one of the given slicing criteria are considered. Each criterion can be either `line:column`, `line@variable-name`, or `$id`, where the latter directly specifies the node id of the function definition to be considered._ (array)
                    Valid item types:
                        - [required] (string)
                    - **natives** [optional] _For `props` and `guards`, the native routines of the analyzed package (as the signature database records them), whose purity, concurrency, and contracts the calls to them inherit._ (array)
                    Valid item types:
                        - (object)
                    - **maxDepth** [optional] _For `props`, how far a value is followed back through names and calls when deciding what a formal stands for (default 6)._ (number)
                    - **only** [optional] _For `props`, infer only what the formals do, or only what the function itself does; both are inferred when this is left out._ (string)
                        Only allows: 'arguments', 'function'
                    - **formals** [optional] _For `props` and `guards`, keep only what is said about the formals written as one of these names._ (array)
                    Valid item types:
                        - (string)
                    - **props** [optional] _For `props`, keep only these properties, named as the ArgProp/CallProp/SemanticCallTag members they are._ (array)
                    Valid item types:
                        - (string)
                            Only allows: 'Forced', 'NoDefault', 'Alias', 'Value', 'Shape', 'Flag', 'Resource', 'Written', 'Nse', 'Callee', 'Presence', 'Bounds', 'Atomic', 'Handle', 'Lazy', 'Injectable', 'Deparsed', 'Optional', 'Required', 'Guarded', 'Pure', 'MayPure', 'Throws', 'Invisible', 'Generic', 'Method', 'Scope', 'NonDet', 'Ambient', 'Configures', 'Ffi', 'Lang', 'Strict', 'Concurrent', 'Primitive', 'Random', 'File', 'TempFile', 'Network', 'Process', 'User', 'Interactive', 'CommandLine', 'Glob', 'Graphics', 'Console', 'Database', 'Opens', 'Closes', 'Reads', 'Writes', 'Prints', 'Narrows', 'Edits', 'Statistics', 'Transforms', 'Deprecated', 'Eval', 'Html', 'JavaScript', 'LoadsPackage', 'AttachesPackage', 'ChecksPackage', 'DetachesPackage', 'Declares', 'Frames', 'AsksExistence', 'GetsIfPresent', 'ListsNames', 'ShowsValue', 'SetDifference', 'EndsDocument', 'RecordsPlot', 'SetsParentEnv', 'DrawsPoints', 'DrawsLines', 'DrawsBars', 'DrawsAreas', 'DrawsDistribution', 'DrawsTiles', 'DrawsPie', 'DrawsMap', 'DrawsText', 'MapsAesthetics', 'ArrangesPlots', 'BuildsTable', 'ContinuousScale', 'DiscreteScale'
                - _Alias of @inspect-function with {"report":["guards"]}._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'inspect-fn-guards'
                    - **filter** [optional] _If given, only function definitions that match one of the given slicing criteria are considered. Each criterion can be either `line:column`, `line@variable-name`, or `$id`, where the latter directly specifies the node id of the function definition to be considered._ (array)
                    Valid item types:
                        - [required] (string)
                    - **kind** [optional] _For `guards`, keep only the conditions the function checks itself, or only those R checks for it._ (string)
                        Only allows: 'explicit', 'implicit'
                    - **onlyPure** [optional] _For `guards`, keep only the conditions failing before any side effect._ (boolean)
                    - **formals** [optional] _For `props` and `guards`, keep only what is said about the formals written as one of these names._ (array)
                    Valid item types:
                        - (string)
                    - **builtIns** [optional] _For `guards`, also state what these functions of R ask for, written `name` or `pkg::name`._ (array)
                    Valid item types:
                        - (string)
                    - **natives** [optional] _For `props` and `guards`, the native routines of the analyzed package (as the signature database records them), whose purity, concurrency, and contracts the calls to them inherit._ (array)
                    Valid item types:
                        - (object)
                - _What code reads and writes of the global state (options, environment variables, devices, ...)._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'ambient-access'
                    - **criteria** [optional] _The code to ask for, each slicing criterion with all the code its node spans. Without, every file and the whole project._ (array)
                    Valid item types:
                        - (string)
                    - **functions** [optional] _Also answer for every function definition the code writes._ (boolean)
                    - **includeCallees** [optional] _Whether what the called functions access counts as well (default true)._ (boolean)
                - _The resolve value query used to get definitions of an identifier_ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'resolve-value'
                    - **criteria** [required] _The slicing criteria to use._ (array)
                    Valid item types:
                        - (string)
                - _The project query provides information on the analyzed project._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'project'
                    - **withDf** [optional] _Whether to include Dataflow information in the result._ (boolean)
                    - **showFiles** [optional] _Whether to include the list of files in the result._ (boolean)
                - _Inspects the loaded signature database(s): loaded databases, a package, a function, or wildcard matches (optionally filtered by parameter name or required-parameter count). Names no database records are answered from flowR's own built-in configuration instead and marked as such._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'signature'
                    - **package** [optional] _The package to inspect (glob wildcards allowed); omit for a summary of the loaded databases, or, with a function, for the attached base package exporting it, else every package._ (string)
                    - **function** [optional] _A function/symbol to inspect (glob wildcards allowed)._ (string)
                    - **version** [optional] _A version spec: an exact version, a glob (3.*), a semver range (>=3.0.0, 3.x), or a release-date bound (<=2026, >=2021.05 in YYYY.MM.DD)._ (string)
                    - **parameters** [optional] _Keep only functions that have a parameter matching every one of these names (glob wildcards allowed, position-independent)._ (array)
                    Valid item types:
                        - (string)
                    - **requiredParameters** [optional] _Keep only functions with exactly this many required (no-default) parameters, excluding `...`._ (number)
                    - **flowr** [optional] _A spec over flowR's own built-in view: name(arg, [role], name[role], *) [prop], e.g. p*([alias]) [invisible]._ (string)
                    - **callGraph** [optional] _For a single function, also render its transitive call graph as a mermaid.live link (`--cg`)._ (boolean)
                    - **callGraphMaxNodes** [optional] _How many nodes the rendered call graph may hold before the expansion stops (default 300, `--cg-max <n>`)._ (number)
                    - **origins** [optional] _Answer where the function comes from instead: every package exporting the name and the definitions flowR has built in (`--origins`)._ (boolean)
                    - **packages** [optional] _With `origins`, only consider these packages, every exporting package when omitted._ (array)
                    Valid item types:
                        - (string)
                - _Returns where the value of a node comes from, as the origins it reads from, or forward, where it lives on._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'origin'
                    - **criterion** [required] _The slicing criterion of the node whose origin to find._ (string)
                    - **direction** [optional] _`backward` (default) asks where the value comes from, `forward` for its aliases, everything that later holds the same value._ (string)
                        Only allows: 'backward', 'forward'
                - _The linter query lints for the given set of rules and returns the result._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'linter'
                    - **format** [optional] _Print the findings in a machine-readable format instead of the human-readable summary._ (string)
                        Only allows: 'text', 'sarif', 'github'
                    - **rules** _The rules to lint for. If unset, all rules will be included._ (array)
                    Valid item types:
                        - (string)
                            Only allows: 'deprecated-functions', 'file-path-validity', 'seeded-randomness', 'absolute-file-paths', 'unused-definitions', 'naming-convention', 'network-functions', 'dataframe-access-validation', 'dead-code', 'useless-loop', 'problematic-inputs', 'stop-call', 'roxygen-arguments', 'software-has-license', 'software-has-tests', 'no-leaked-credentials', 'undefined-symbol', 'unused-import', 'syntactically-valid', 'unclosed-connection', 'overwritten-file', 'unescaped-arguments', 'namespace-access', 'class-string-comparison', 'description-metadata', 'documentation-mismatch', 'non-ascii-code', 'true-false-abbreviation', 'bogus-return', 'package-hooks', 'global-environment-modification', 'namespace-tampering', 's3-method-consistency', 'foreign-function-calls', 'dependency-declaration', 'call-arguments', 'package-structure', 'compiled-code', 'package-metafiles', 'rd-files', 'package-data', 'package-runtime', 'secret-exfiltration', 'process-state-in-session', 'code-clones', 'call-contracts', 'interactive-functions', 'autoload-files', 'notebook-cell-order', 'project-entry-point', 'package-version'
                        - (object)
                            - **name** [required] (string)
                                Only allows: 'deprecated-functions', 'file-path-validity', 'seeded-randomness', 'absolute-file-paths', 'unused-definitions', 'naming-convention', 'network-functions', 'dataframe-access-validation', 'dead-code', 'useless-loop', 'problematic-inputs', 'stop-call', 'roxygen-arguments', 'software-has-license', 'software-has-tests', 'no-leaked-credentials', 'undefined-symbol', 'unused-import', 'syntactically-valid', 'unclosed-connection', 'overwritten-file', 'unescaped-arguments', 'namespace-access', 'class-string-comparison', 'description-metadata', 'documentation-mismatch', 'non-ascii-code', 'true-false-abbreviation', 'bogus-return', 'package-hooks', 'global-environment-modification', 'namespace-tampering', 's3-method-consistency', 'foreign-function-calls', 'dependency-declaration', 'call-arguments', 'package-structure', 'compiled-code', 'package-metafiles', 'rd-files', 'package-data', 'package-runtime', 'secret-exfiltration', 'process-state-in-session', 'code-clones', 'call-contracts', 'interactive-functions', 'autoload-files', 'notebook-cell-order', 'project-entry-point', 'package-version'
                            - **config** (object)
                    - **tags** [optional] _Lint for every rule carrying one of these tags, e.g. cmd-check for the R CMD check rules._ (array)
                    Valid item types:
                        - (string)
                            Only allows: 'bug', 'deprecated', 'documentation', 'experimental', 'performance', 'robustness', 'rver3', 'rver4', 'readability', 'reproducibility', 'security', 'shiny', 'smell', 'style', 'usability', 'cmd-check', 'quickfix'
                - _Alias of @static-slice, between `from` and its `criteria`, here called `to`._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'dice'
                    - **from** [required] _Keep only what lies on a path from these criteria to the `criteria` (a dice), which fixes the direction._ (array)
                    Valid item types:
                        - (string)
                    - **to** [required] _The slicing criteria to use._ (array)
                    Valid item types:
                        - (string)
                    - **name** [optional] _What to call this slice: the results are keyed by it instead of by the serialized query._ (string)
                    - **noReconstruction** [optional] _Do not reconstruct the slice into readable code._ (boolean)
                    - **noMagicComments** [optional] _Should the magic comments (force-including lines within the slice) be ignored?_ (boolean)
                    - **inlineSources** [optional] _Inline resolvable source() calls into the reconstruction so the result is a single self-contained R text; "banner" marks where each spliced file begins and ends with a banner comment naming it._ (alternatives)
                        - (boolean)
                        - (string)
                            Only allows: 'banner'
                    - **inlineFull** [optional] _Inline all files into the reconstruction, in flowR's loading order and independent of whether they are sourced explicitly; "banner" precedes every file with a banner comment naming it._ (alternatives)
                        - (boolean)
                        - (string)
                            Only allows: 'banner'
                    - **includeCallees** [optional] _If set (and slicing backward), continue the slice past a function-definition boundary, also including the definition's binding and call sites, if the callers can influence what the slice holds or it has a side effect like printing._ (boolean)
                    - **perFile** [optional] _Reconstruct the slice as the project's files, reported in `reconstruct.files` in loading order with their paths, instead of only the entry file._ (boolean)
                    - **reportPackages** [optional] _Also report the packages the slice calls into, i.e. what this selection needs installed rather than what the whole program loads._ (boolean)
                - _Guesses the possible version range of every dependency from declared constraints and signature-database usage._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'guess-dep-versions'
                    - **packages** [optional] _Restrict the guess to these packages; omit to guess for every declared and used dependency._ (array)
                    Valid item types:
                        - (string)
                    - **date** [optional] _Only consider versions released on or before this day, written YYYY.MM.DD (also YYYY or YYYY.MM)._ (string)
                    - **maxCandidates** [optional] _Cap the number of candidate versions listed per dependency._ (number)
                    - **maxIterations** [optional] _Bound both fixpoint loops (mutual transitive refinement and arc consistency)._ (number)
                    - **clean** [optional] _Ignore the project declared constraints (DESCRIPTION/lockfile/transitive); guess purely from code usage and the date/R bounds._ (boolean)
                    - **disabled** [optional] _Exclude these evidence sources from consideration entirely (repl: --disabled followed by their one-letter codes, e.g. --disabled ds for declared+signature)._ (array)
                    Valid item types:
                        - (string)
                            Only allows: 'declared', 'transitive', 'signature', 'date', 'base-r', 'available', 'indirect'
                    - **explode** [optional] _Also explode the guessed space into concrete per-dependency version assignments._ (object)
                        - **order** [optional] _Iterate each dependency newest-first (default) or oldest-first._ (string)
                            Only allows: 'newest', 'oldest'
                        - **prefer** [optional] _A version to prefer per dependency when it survives the constraints._ (object)
                        - **limit** [optional] _Cap the number of version combinations considered. Combinations whose versions cannot be loaded together are skipped, so fewer assignments may come out._ (number)
                - _Alias of @signature with {"origins":true}, for one `function`, here called `name`._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'function-info'
                    - **name** [required] _The bare function/symbol name to look up._ (string)
                    - **packages** [optional] _With `origins`, only consider these packages, every exporting package when omitted._ (array)
                    Valid item types:
                        - (string)
                - _Finds code clones with a configurable selection of algorithms (AST, token, and fingerprint based)._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'code-clones'
                    - **algorithms** [optional] _The clone detection algorithms to run (default: gst)._ (array)
                    Valid item types:
                        - (string)
                            Only allows: 'baxter', 'gst', 'winnowing'
                    - **perspective** [optional] _How the code is presented to the algorithms: as written (syntax), with sugar and newer R features rewritten (canonical, default), or additionally with single-use temporaries inlined along the dataflow (dataflow)._ (string)
                        Only allows: 'syntax', 'canonical', 'dataflow'
                    - **config** [optional] _Thresholds and options of the algorithms, merged into the defaults._ (object)
                        - **scope** [optional] (string)
                            Only allows: 'all', 'cross-file'
                        - **maxPairs** [optional] (number)
                        - **gst** [optional] (object)
                            - **tokens** (string)
                                Only allows: 'normalized', 'exact'
                            - **minimumMatchLength** (number)
                            - **threshold** (number)
                            - **unit** (string)
                                Only allows: 'function', 'file'
                        - **winnowing** [optional] (object)
                            - **tokens** (string)
                                Only allows: 'normalized', 'exact'
                            - **k** (number)
                            - **t** (number)
                            - **threshold** (number)
                            - **maxDocumentFrequency** (number)
                            - **unit** (string)
                                Only allows: 'function', 'file'
                        - **baxter** [optional] (object)
                            - **massThreshold** (number)
                            - **similarityThreshold** (number)
                    - **exportIndex** [optional] _Also return the clone index of the analyzed files, to search against it later._ (boolean)
                    - **against** [optional] _Previously exported clone indices to search the analyzed files against. They must use the same perspective as the query._ (array)
                    Valid item types:
                        - (object)
                            - **format** [required] (string)
                                Only allows: 'flowr-clone-index'
                            - **version** [required] (number)
                                Only allows: '1'
                            - **perspective** [required] (string)
                                Only allows: 'syntax', 'canonical', 'dataflow'
                            - **files** [required] (array)
                            Valid item types:
                                - (object)
                - _The data columns query returns the columns of a data frame that can be written at a position, after `df$` or within the arguments a call evaluates within its data._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'data-columns'
                    - **positions** [required] _The positions to ask about, as `line:column` of the cursor._ (array)
                    Valid item types:
                        - (string)
                    - **file** [optional] _The file the positions are in, if the analysis holds more than one._ (string)
                - _Alias of @origin with {"direction":"forward"}, for several elements at once, given as `criteria` (answered with locations) or as `id`._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'aliases'
                    - **criteria** [optional] _The slicing criteria of the nodes we want to find the alias for, answered with locations._ (array)
                    Valid item types:
                        - (string)
                    - **id** [optional] _The NodeId of the nodes we want to find the alias for, answered with ids._ (array)
                    Valid item types:
                        - (number)
                        - (string)
                - _Checks whether the cells of a notebook run in a given order, lists the orders they run in, and which cells a change affects._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'cell-order'
                    - **order** [optional] _The order of the cells to check, top to bottom if omitted._ (array)
                    Valid item types:
                        - (number)
                    - **orders** [optional] _How many working orders to list._ (number)
                    - **session** [optional] _The cells in the order a session ran them, to find which cells are stale, out of order, or lacked something._ (array)
                    Valid item types:
                        - (number)
                    - **edited** [optional] _Cells whose code changed since they last ran in the session._ (array)
                    Valid item types:
                        - (number)
                    - **changed** [optional] _Cells that ran again or changed, to find which cells this affects._ (array)
                    Valid item types:
                        - (number)
                    - **cells** [optional] _The cells as line ranges, if not those of the analyzed notebook._ (array)
                    Valid item types:
                        - (object)
                            - **from** [required] (number)
                            - **to** [required] (number)
                            - **head** [optional] (number)
                            - **tail** [optional] (number)
                            - **file** [optional] (string)
                            - **runner** [optional] (string)
                            - **sets** [optional] (array)
                            Valid item types:
                                - (string)
                            - **inline** [optional] (boolean)
                                Only allows: 'true'
                    - **graph** [optional] _Whether to return the cell graph: the dataflow graph of what the cells read of each other._ (boolean)
                    - **files** [optional] _Whether the units are the files of the project (each notebook as one) rather than the cells of a notebook; every makes each file a unit, also those another file sources._ (alternatives)
                        - (boolean)
                        - (any)
                            Only allows: 'every'
                    - **names** [optional] _What to call the cells, to have the answer in words as well._ (array)
                    Valid item types:
                        - (string)
                    - **runs** [optional] _How often an order runs each cell (once, at-most-once, at-least-once, any), for all cells or for code cells and inline code apart; notebook.runsPerCell of the configuration if omitted._ (alternatives)
                        - (string)
                            Only allows: 'once', 'at-most-once', 'at-least-once', 'any'
                        - (object)
                            - **code** [required] (string)
                                Only allows: 'once', 'at-most-once', 'at-least-once', 'any'
                            - **inline** [required] (string)
                                Only allows: 'once', 'at-most-once', 'at-least-once', 'any'
                    - **moves** [optional] _Which cell an order may run next after the last one (any, never-jump-back, never-jump-ahead, blocks); notebook.moves of the configuration if omitted._ (string)
                        Only allows: 'any', 'never-jump-back', 'never-jump-ahead', 'blocks'
                    - **evalBindsAny** [optional] _Whether an eval of code flowR cannot see may bind any name; overrides notebook.evalBindsAny of the configuration, true if both are omitted._ (boolean)
                    - **runner** [optional] _What runs the cells: knitr (each chunk starts with a fresh plot and the directory of the document), a session (an R console keeping both across cells), or jupyter; the runner of the format by default._ (string)
                        Only allows: 'session', 'knitr', 'jupyter'
                - _Lists the plots and tables the code builds and what each of them shows._ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'inspect-entity'
                    - **filter** [optional] _Keep the entities built by a call at one of these slicing criteria._ (array)
                    Valid item types:
                        - (string)
                    - **kinds** [optional] _Keep only these kinds: plot, composite (several plots arranged into one), or table._ (array)
                    Valid item types:
                        - (string)
                            Only allows: 'plot', 'composite', 'table'
                    - **name** [optional] _Keep the entities assigned to a variable matching this regular expression._ (string)
                    - **match** [optional] _Keep the entities where every facet given (`comment` for the comments above, `any` for all text) matches its regular expression, ignoring case, e.g. `{ "title": "mpg" }`._ (object)
                        - **title** (string)
                        - **subtitle** (string)
                        - **caption** (string)
                        - **note** (string)
                        - **alt** (string)
                        - **reference** (string)
                        - **x-label** (string)
                        - **y-label** (string)
                        - **x-ticks** (string)
                        - **y-ticks** (string)
                        - **x-tick-labels** (string)
                        - **y-tick-labels** (string)
                        - **x-limits** (string)
                        - **y-limits** (string)
                        - **ticks** (string)
                        - **tick-labels** (string)
                        - **side** (string)
                        - **legend** (string)
                        - **legend-title** (string)
                        - **legend-position** (string)
                        - **label** (string)
                        - **x** (string)
                        - **y** (string)
                        - **color** (string)
                        - **fill** (string)
                        - **size** (string)
                        - **shape** (string)
                        - **alpha** (string)
                        - **line-type** (string)
                        - **line-width** (string)
                        - **group** (string)
                        - **plot-type** (string)
                        - **panels-by** (string)
                        - **panels** (string)
                        - **panel-label** (string)
                        - **column-labels** (string)
                        - **comment** (string)
                        - **any** (string)
                    - **facets** [optional] _Report only these facets._ (array)
                    Valid item types:
                        - (string)
                            Only allows: 'title', 'subtitle', 'caption', 'note', 'alt', 'reference', 'x-label', 'y-label', 'x-ticks', 'y-ticks', 'x-tick-labels', 'y-tick-labels', 'x-limits', 'y-limits', 'ticks', 'tick-labels', 'side', 'legend', 'legend-title', 'legend-position', 'label', 'x', 'y', 'color', 'fill', 'size', 'shape', 'alpha', 'line-type', 'line-width', 'group', 'plot-type', 'panels-by', 'panels', 'panel-label', 'column-labels'
            - _Virtual queries (used for structure)_ (alternatives)
                - _Compound query used to combine queries of the same type_ (object)
                    - **type** [required] _The type of the query._ (string)
                        Only allows: 'compound'
                    - **query** [required] _The query to run on the file analysis information._ (string)
                    - **commonArguments** [required] _Common arguments for all queries._ (object)
                    - **arguments** [required] _Arguments for each query._ (array)
                    Valid item types:
                        - (object)

</details>

<details>
<summary style="color:gray">Message schema (<code>response-query</code>)</summary>

For the definition of the hello message, please see it's implementation at [`./src/cli/repl/server/messages/message-query.ts`](https://github.com/flowr-analysis/flowr/tree/main/src/cli/repl/server/messages/message-query.ts).

- _The response to a query request._ (object)
    - **type** [required] (string)
        Only allows: 'response-query'
    - **id** [optional] _The id of the message, will be the same for the request._ (string)
    - **results** [required] _The results of the query._ (object)

</details>

<hr>

</details>
	</li>

</ul>

### 📡 Ways of Connecting

If you are interested in clients that communicate with _flowR_, please check out the [R adapter](https://github.com/flowr-analysis/flowr-r-adapter)
as well as the [Visual Studio Code extension](https://github.com/flowr-analysis/vscode-flowr).

<ol>

<li>
<a id="using-netcat-without-websocket"></a>Using Netcat

<details>

<summary>Without Websocket</summary>

Suppose, you want to launch the server using a docker container. Then, start the server by (forwarding the internal default port):

```shell
docker run -p1042:1042 -it --rm eagleoutice/flowr --server
```

Now, using a tool like [_netcat_](https://linux.die.net/man/1/nc) to connect:

```shell
nc 127.0.0.1 1042
```

Within the started session, type the following message (as a single line) and press enter to see the response:

```json
{"type":"request-file-analysis","content":"x <- 1","id":"1"}
```

</details>
</li>

<li> Using Python
<details>
<summary>Without Websocket</summary>

In Python, a similar process would look like this. After starting the server as with using [netcat](#using-netcat-without-websocket), you can use the following script to connect:

```python

import socket

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.connect(('127.0.0.1', 1042))
    print(s.recv(4096))  # for the hello message

    s.send(b'{"type":"request-file-analysis","content":"x <- 1","id":"1"}\n')

    print(s.recv(65536))  # for the response (please use a more sophisticated mechanism)
```

</details>
</li>

</ol>
