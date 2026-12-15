# Golang CheatSheet

## Golang Conversion
| Name | Comment |
| --- | --- |
| Convert string to int | `i, _ := strconv.ParseInt("12345", 10, 64)` |
| Convert string to int | `i, err := strconv.Atoi("-42")` |
| Convert string to list | `L := strings.Split("hi,golang", "")` |
| Convert string to []byte | `[]byte("abcXX")` |
| Convert string to byte | `byte(str1[])` |
| Convert byte to string | `string(byte('a'))`= |
| Convert string to float32 | `f, _ := strconv.ParseFloat("3.1415", 32)` |
| Convert int to float32 | `0.5*float32(age)+7>= float32(age2)` |
| Convert int to string | `s := strconv.Itoa(-42)`. Notice: not `string(-42)` |
| Convert rune to string | `string(rune1)` |
| Convert string list to string | `strings.Join(list, ", ")` |
| Convert int list to string | `fmt.Sprintf("%s", l)` |
| Convert list to byte | byteI := byte(65) |
| Convert byte to int | `int(byte('a'))` |
| Convert byte to string | `string(byte('a'))` |
| Convert bytes to string | `string([]byte("abcXX"))` |
| Convert int32 to int32 Pointer | `func int32Ptr(i int32) *int32 { return &i }` |
| Convert string[] to string | `strings.Join([]string{"a", "b"}, ",")` |
| Format string | `fmt.Sprintf("%.3f", float64(v)/1000)` |
| Format string | `fmt.Sprintf("At %v, %s", e.When, e.What)` |
| Format string | `fmt.Printf("int: %d, float: %f, bool: %t\n", 123, 78.9, true)` |

## Deep Dive Into Golang
- Go's original target was networked system infrastructure, what we now call cloud software
| Name | Comment |
| --- | --- |
| Golang goroutine |  |
| How Golang implement `defer` | Execute a piece of code before a function returns with FILO mechanism |
| How Golang implement timer |  |
| Golang for vs loop |  |
| Garbage Colection |  |
| Golang CSP vs Erlang Actor Model | Each actor model, which actor has its own queue |
| How Golang channel feature is implement? | YouTube: GopherCon 2017: Understanding Channels, Link: Golang Channel |
| Golang return a tuple | `func dfs(root **TreeNode, max **float64) (sum int, cnt int)`, LeetCode: Maximum Average Subtree |
| Use strings.Builder, instead of string | LeetCode: Unique Email Addresses |
| Variable Conversion | `float64(x_int*y_int)` !` `float64(x_int)*float64(y_int)=, LeetCode: Maximum Average Subtree |
| For a list of objects, pass by value or reference | `f(l []**TreeNode)` vs `f(l **[]*TreeNode)`, LeetCode: Lowest Common Ancestor of a Binary Tree |
## Golang Quality Improvement Tools
| Name | Comment |
| --- | --- |
| gosec | Golang security checker, `gosec ./...` |
| golangci-lint | lint check, `golint` |
| errcheck | errcheck checks that you checked errors, `errcheck ./...` |
| delve | Delve is a debugger for the Go programming language. |
| ginkgo | BDD Testing Framework for Go |
| mock | GoMock is a mocking framework for Golang |
| envtest | provides libraries for integration testing by starting a local control plane |
| go-junit-report | Convert go test output to junit xml |
| gocover-cobertura | go tool cover to XML (Cobertura) export tool |
| gocovmerge | Merge coverprofile results from multiple go cover runs |
## Golang Dependencies
| Name | Comment |
| --- | --- |
| goimports | updates your Go import lines, adding missing ones and removing unreferenced ones |
| dep | Go deps, now recommend `go modules` |
| Install go dep | `go get -u github.com*golang*dep*cmd*dep` |
| Go modules | export GO111MODULE`on, `go mod download= |
| Initialize new module in current directory | `go mod init XXX` |
| Download modules to local cache | `go mod download` |
| Add missing and remove unused modules | `go mod tidy` |
| Make vendored copy of dependencies | `go mod vendor` |
| Reference | Link: Using Go Modules |

## Golang Errors
| Name | Comment |
| --- | --- |
| ... does not support indexing | `**variable[0]` -> `(**variable)[0]` |

## Golang Common
| Name | Comment |
| --- | --- |
| Upgrade golang to 1.12 in mac | `brew upgrade go`, `go version` |
| Reference | Link: The Go Programming Language Specification |

## Golang Code Structure & Common Algorithms
| Name | Comment |
| --- | --- |
| Online Go Playgroud |  |
| One line if statement | if a >= 1 { fmt.Print("yes") } |
| Declare variables with initializers | var ischecked, v, str  = false, 2, "yes!" |
| goroutine | Define functions to run as distince subprocesses |
| switch | code/example-switch.go |
| queue | LeetCode: Number of Recent Calls |
| bfs | code/tree-bfs.go |
| trie tree | code/tree-trie.go |

## Syntax Sugar: From Python To Golang
| Name | Python | Golang |
| --- | --- | --- |
| sum slice | `sum([1, 2, 3])` | sum :` 0; for i :` range nums { sum += nums[i] } |
| Get last item | `nums[-1]` | nums[len(nums)-1] |
| For | `for i in range(10):` | for i :` 0; i `'a' && ch > 3)= // 128 |
## Golang BBD Testing
| Name | Summary |
| --- | --- |
| ginkgo | BDD Testing Framework for Go |
| Ubuntu install ginkgo | `apt-get install golang-ginkgo-dev` |
| gomega | Ginkgo's Preferred Matcher Library |
| Add tags to tests | `/* +build availability`, `go test -v --tags`availability .*test*e2e*...= |
## Golang Misc
| Name | Comment |
| --- | --- |
| Golang sleep | `time.Sleep(4* time.Second)` |
| Golang logging | `import "log"`, `log.Info`, `log.Print`, `log.Error(err)` |
| Golang print function name | `runtime.Callers` |
## More Resources

 License: Code is licensed under MIT License.

# org-mode configuration
# Code snippets
- Create 2D arrays
```go
// static
board := [][]string{
         []string{"_", "_", "_"},
         []string{"_", "_", "_"},
         []string{"_", "_", "_"},
}

// dynamic
a := make([][]uint8, dy)
for i := range a {
    a[i] = make([]uint8, dx)
}
```

- Logging
```go
import "github.com*op*go-logging"
log := logging.MustGetLogger("my-app")
log.Info("Some info...")
log.Warning("Some warning...")
log.Error("Some error!")
log.Critical("Some critical!")
```

- struct
```go
type Point struct {
  X, Y int
}

var (
  v1 = Point{10, 8}
  v2 = Point{X: 1}  // Y would be 0
  v3 = Point{}      // Both X and Y is 0
  p  = &Point{10, 8} // reference: type *Point
)

func main() {
  fmt.Println(p, v1, v2, v3)
}
```

- Print Map

```go
import "encoding/json"

b, err := json.MarshalIndent(x, "", "  ")
fmt.Println(string(b))
```

```go
for key := range record {
   fmt.Printf("key: %s, value: %s\n", key, record[key])
}
```

- Print TreeNode
```go
func printTreeNodePreOrder(root *TreeNode) {
    if root == nil { return }
    fmt.Println(root.Val)
    if root.Left != nil { printTreeNodePreOrder(root.Left) }
    if root.Right != nil { printTreeNodePreOrder(root.Right) }
}
```

- Goroutines & Channels
```go
// Goroutines
go func() {
  // do something
}
```

```go
// Channels
c := make(chan T [, capacity ])
c 8-- :noexport:
** DONE golang json
  CLOSED: [2018-04-07 Sat 19:10]
Marshalling to JSON
#+BEGIN_SRC go
import "encoding/json"
data := []int{1,2,3,4,5}
json.Marshal(data)
Marshalling structs
type Object struct {
    ExportedField string `json:"exported_field"`
}
json.Marshal(&Object{
    ExportedField: "some info",
})
// {"exported_field":"some info"}
```
## golang one line if
var c int
if c = b; a > b {
    c = a
}
## Install Golang
### Ubuntu install Go 1.6 by source code

cd *tmp*
curl -O
tar -xvf go1.6.linux-amd64.tar.gz
mv go *usr*local

export GOROOT=*usr*local/go
export PATH=$PATH:$GOROOT/bin

go version
### install go
sudo easy_install mercurial

hg clone -u release  go

cd go/src

./all.bash
#### 安装the parser generator Bison: sudo apt-get install bison
Bison is a general-purpose parser generator that converts an annotated context-free grammar into an LALR or GLR parser for that grammar. Once you are proficient with Bison, you can use it to develop a wide range of language parsers, from those used in simple desk calculators to complex programming languages.

::Techs Worldwide:: Installing Bison (GNU Parser Generator) on Ubuntu Linux
##### ./all.bash Cannot find 'bison' on search path.
denny@ubuntu:*tmp*google-go*go*src$ ./all.bash
Cannot find 'bison' on search path.
See
### Ubuntu 16.04 install google golang

## Golang regexp
### regexp允许大小写

	title := regexp.MustCompile(`([^`).FindAllStringSubmatch(content, -1)

Ubuntu: What They're Doing Right and Wrong - Datamation

*home*denny*go*src*pkg*regexp/exec_test.go
### Regex to match any character including new lines ?(m)

## basic use
```text
Go is an expressive, concurrent, garbage-collected programming language.

Go所需的内存和执行占用空间要比C和C++高得多
在Go中可以实现原始且直接控制内存访问.

Go语言最初定位于网络服务器`存储系统和数据库的程序设计,同时在语言中包含并发构造体,以方便的帮助开发者创建并行任务.

现有的语言都没有针对多核心处理器进行优化,为了解决此类编程问题,Google工程师们开发了Go语言.
```
### go的个人感悟
- 数组的切片功能
- 指针和引用依然存在
- 相较于继承,Go鼓励使用组合和委派
- 多返回值: 函数返回多维变量
- 每行代码没有结束符
- channel的消息队列
### The Go compilers support three instruction sets.
```text
amd64 (a.k.a. x86-64); 6g,6l,6c,6a
 The most mature implementation. The compiler has an effective optimizer (registerizer) and generates good code (although gccgo can do noticeably better sometimes).
386 (a.k.a. x86 or x86-32); 8g,8l,8c,8a
 Comparable to the amd64 port.
arm (a.k.a. ARM); 5g,5l,5c,5a
 Incomplete. It only supports Linux binaries, the optimizer is incomplete, and floating point uses the VFP unit. However, all tests pass. Work on the optimizer is continuing. Tested against a Nexus One.
```
### Environment variables
```text


The Go compilation environment can be customized by environment variables. None are required by the build, but you may wish to set them to override the defaults.

$GOROOT
 The root of the Go tree, often $HOME/go. This defaults to the parent of the directory where all.bash is run. If you choose not to set $GOROOT, you must run gomake instead of make or gmake when developing Go programs using the conventional makefiles.
$GOROOT_FINAL
 The value assumed by installed binaries and scripts when $GOROOT is not set. It defaults to the value used for $GOROOT. If you want to build the Go tree in one location but move it elsewhere after the build, set $GOROOT_FINAL to the eventual location.
$GOOS and $GOARCH
 The name of the target operating system and compilation architecture. These default to the values of $GOHOSTOS and $GOHOSTARCH respectively (described below).

 Choices for $GOOS are linux, freebsd, darwin (Mac OS X 10.5 or 10.6), and windows (Windows, an incomplete port). Choices for $GOARCH are amd64 (64-bit x86, the most mature port), 386 (32-bit x86), and arm (32-bit ARM, an incomplete port). The valid combinations of $GOOS and $GOARCH are:
 	$GOOS 	$GOARCH
 	darwin 	386
 	darwin 	amd64
 	freebsd 	386
 	freebsd 	amd64
 	linux 	386
 	linux 	amd64
 	linux 	arm 	incomplete
 	windows 	386 	incomplete
$GOHOSTOS and $GOHOSTARCH
 The name of the host operating system and compilation architecture. These default to the local system's operating system and architecture.

 Valid choices are the same as for $GOOS and $GOARCH, listed above. The specified values must be compatible with the local system. For example, you should not set $GOHOSTARCH to arm on an x86 system.
$GOBIN
 The location where binaries will be installed. The default is $GOROOT/bin. After installing, you will want to arrange to add this directory to your $PATH, so you can use the tools.
$GOARM (arm, default=6)
 The ARM architecture version the run-time libraries should target. ARMv6 cores have more efficient synchronization primitives. Setting $GOARM to 5 will compile the run-time libraries using just SWP instructions that work on older architectures as well. Running v6 code on an older core will cause an illegal instruction trap.

Note that $GOARCH and $GOOS identify the target environment, not the environment you are running on. In effect, you are always cross-compiling. By architecture, we mean the kind of binaries that the target environment can run: an x86-64 system running a 32-bit-only operating system must set GOARCH to 386, not amd64.

If you choose to override the defaults, set these variables in your shell profile ($HOME*.bashrc, $HOME*.profile, or equivalent). The settings might look something like this:

export GOROOT=$HOME/go
export GOARCH=386
export GOOS=linux
```
## useful link

 编程语言 Google Go 的初级读本 - 讨论区 - 开源中国社区

 The Go Programming Language
## Channel提供一个FIFO通信队列
channel的阻塞行为并非永远是最佳的.该语言提供了两种对其进行定制的方式:

 1. 程序员可以指定缓冲大小--想缓冲的channel发送消息不会阻塞,除非缓冲已满,同样从缓冲的channel读取也不会阻塞,除非缓 冲是空的.
 2. 该语言同时还提供了不会被阻塞的发送和接收的能力,而操作成功是仍然要报告.
### 通过两个channel实现, fabonaci计算
```go
// Copyright 2009 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

// Compute Fibonacci numbers with two goroutines
// that pass integers back and forth. No actual
// concurrency, just threads and synchronization
// and foreign code on multiple pthreads.

package main

import (
	big "gmp"
	"runtime"
)

func fibber(c chan *big.Int, out chan string, n int64) {
	// Keep the fibbers in dedicated operating system
	// threads, so that this program tests coordination
	// between pthreads and not just goroutines.
	runtime.LockOSThread()

	i := big.NewInt(n)
	if n == 0 {
		c ( },
}

```
## golang与C/C++不同, package不同文件定义的include没有先后顺序的依赖问题
## 使用golang后,深刻怀念erlang的lists:sort, lists:map之类的功能
```go
func Generator_haowenzcom_1(url string) []Task {
	tasks := make([]Task, 0)
        _, content := webcrawler.Webcrawler(url)
        content = webcrawler.Filter_content(content,"当前位置", "首页")
        match_strings := regexp.MustCompile("#.**耽美微小说.**日期.**点击.**").FindAllStringSubmatch(content, -1)
        for i := range match_strings {
		record_string := match_strings[i][0]
		//fmt.Print(record_string)
                url_match_record := regexp.MustCompile("# ([0-9-: ]*)").FindAllStringSubmatch(record_string, -1)
		// fmt.Print("\ndate:"+date_match_record[0][1]+"\n")

                // count_match_record := regexp.MustCompile("([0-9]*) ").FindAllStringSubmatch(record_string, -1)
		// fmt.Print("\ncount:"+count_match_record[0][1]+"\n")
        }

	//fmt.Print(tasks)

        return tasks
}
```
## golang允许两个函数名相同,但大小写不一样的情况; 但不允许函数重载
```go
package main

import (
	"fmt"
)
func test1() string {
	return "test1"
}

func Test1() string {
	return "Test1"
}
func main() {
	fmt.Printf(test1())
	fmt.Printf("\n")
	fmt.Printf(Test1())
	fmt.Printf("\n")
}
```
## getopt

go run ./test.go -help -version --monkey business
```go
package main
import ("fmt"; "os")
func main() {
	i := 0
	for _,arg := range os.Args {
		if arg == "-help" {
			fmt.Printf ("I need somebody\n")
		} else if arg == "-version" {
			fmt.Printf ("Version Zero\n")
		} else {
			fmt.Printf("arg %d: %s\n", i, os.Args[i])
		}
                i = i + 1
	}
}
```

```go
func parse_opt(args []string) bool {
        /* go run .*src/main.go --fetch_url " --shall_generator --dst_dir "webcrawler_raw_haowenz"
        /* go run .*src/main.go --fetch_url " --dst_dir "webcrawler_raw_haowenz"
	count := len(args)
	for i := 0; i8-- :noexport:
** [#A] Goroutine是轻量级的并行程序执行路径,与线程,coroutine或者进程类似 :Important:

#+begin_example

Goroutine是轻量级的并行程序执行路径,与线程,coroutine或者进程类似.然而,它们彼此相当不同,因此Go作者决定给它一个新的 名字并 放弃其它术语可能隐含的意义.

创建一个goroutine来运行名为DoThis的函数十分简单:

go DoThis() // but do not wait for it to complete

匿名的函数可以这样使用:

go func() {
 for { *** do something forever *** }
}() // Note that the function must be invoked

这些goroutine将会通过Go运行时而映射到适当的操作系统原语(比如,POSIX线程).
#+end_example
** 重要网页                                                        :noexport:
*** [#A] web page: The Go Programming Language Specification
#+BEGIN_EXAMPLE

#+END_EXAMPLE
**** wecontent                                                     :noexport:
#+begin_example
Location:
The Go Programming Language

  * Home
  * Getting Started
  * Documentation
  * Contributing
  * Community

References: Packages | Commands | Specification

The Go Programming Language Specification

Version of July 14, 2011

Introduction

This is a reference manual for the Go programming language. For more information and other
documents, see

Go is a general-purpose language designed with systems programming in mind. It is strongly typed
and garbage-collected and has explicit support for concurrent programming. Programs are constructed
from packages, whose properties allow efficient management of dependencies. The existing
implementations use a traditional compile/link model to generate executable binaries.

The grammar is compact and regular, allowing for easy analysis by automatic tools such as
integrated development environments.

Notation

The syntax is specified using Extended Backus-Naur Form (EBNF):

Production  ` production_name "`" [ Expression ] "." .
Expression  = Alternative { "|" Alternative } .
Alternative = Term { Term } .
Term        = production_name | token [ "..." token ] | Group | Option | Repetition .
Group       = "(" Expression ")" .
Option      = "[" Expression "]" .
Repetition  = "{" Expression "}" .

Productions are expressions constructed from terms and the following operators, in increasing
precedence:

|   alternation
()  grouping
[]  option (0 or 1 times)
{}  repetition (0 to n times)

Lower-case production names are used to identify lexical tokens. Non-terminals are in CamelCase.
Lexical symbols are enclosed in double quotes "" or back quotes ``.

The form a ... b represents the set of characters from a through b as alternatives. The horizontal
ellipis ... is also used elsewhere in the spec to informally denote various enumerations or code
snippets that are not further specified. The character ... (as opposed to the three characters ...)
is not a token of the Go language.

Source code representation

Source code is Unicode text encoded in UTF-8. The text is not canonicalized, so a single accented
code point is distinct from the same character constructed from combining an accent and a letter;
those are treated as two code points. For simplicity, this document will use the term character to
refer to a Unicode code point.

Each code point is distinct; for instance, upper and lower case letters are different characters.

Implementation restriction: For compatibility with other tools, a compiler may disallow the NUL
character (U+0000) in the source text.

Characters

The following terms are used to denote specific Unicode character classes:

newline        = *** the Unicode code point U+000A *** .
unicode_char   = *** an arbitrary Unicode code point except newline *** .
unicode_letter = *** a Unicode code point classified as "Letter" *** .
unicode_digit  = *** a Unicode code point classified as "Decimal Digit" *** .

In The Unicode Standard 6.0, Section 4.5 "General Category" defines a set of character categories.
Go treats those characters in category Lu, Ll, Lt, Lm, or Lo as Unicode letters, and those in
category Nd as Unicode digits.

Letters and digits

The underscore character _ (U+005F) is considered a letter.

letter        = unicode_letter | "_" .
decimal_digit = "0" ... "9" .
octal_digit   = "0" ... "7" .
hex_digit     = "0" ... "9" | "A" ... "F" | "a" ... "f" .

Lexical elements

Comments

There are two forms of comments:

 1. Line comments start with the character sequence // and stop at the end of the line. A line
    comment acts like a newline.
 2. General comments start with the character sequence /* and continue through the character
    sequence */. A general comment that spans multiple lines acts like a newline, otherwise it acts
    like a space.

Comments do not nest.

Tokens

Tokens form the vocabulary of the Go language. There are four classes: identifiers, keywords,
operators and delimiters, and literals. White space, formed from spaces (U+0020), horizontal tabs
(U+0009), carriage returns (U+000D), and newlines (U+000A), is ignored except as it separates
tokens that would otherwise combine into a single token. Also, a newline or end of file may trigger
the insertion of a semicolon. While breaking the input into tokens, the next token is the longest
sequence of characters that form a valid token.

Semicolons

The formal grammar uses semicolons ";" as terminators in a number of productions. Go programs may
omit most of these semicolons using the following two rules:

 1. When the input is broken into tokens, a semicolon is automatically inserted into the token
    stream at the end of a non-blank line if the line's final token is

      + an identifier
      + an integer, floating-point, imaginary, character, or string literal
      + one of the keywords break, continue, fallthrough, or return
      + one of the operators and delimiters ++, --, ), ], or }
 2. To allow complex statements to occupy a single line, a semicolon may be omitted before a
    closing ")" or "}".

To reflect idiomatic use, code examples in this document elide semicolons using these rules.

Identifiers

Identifiers name program entities such as variables and types. An identifier is a sequence of one
or more letters and digits. The first character in an identifier must be a letter.

identifier = letter { letter | unicode_digit } .

a
_x9
ThisVariableIsExported
αβ

Some identifiers are predeclared.

Keywords

The following keywords are reserved and may not be used as identifiers.

break        default      func         interface    select
case         defer        go           map          struct
chan         else         goto         package      switch
const        fallthrough  if           range        type
continue     for          import       return       var

Operators and Delimiters

The following character sequences represent operators, delimiters, and other special tokens:

+    &     +`    &`     &&    `=    !`    (    )
-    |     -`    |`     ||         >=    {    }
/    >    %`    >>`    --    !     ...   .    :
     &^          &^=

Integer literals

An integer literal is a sequence of digits representing an integer constant. An optional prefix
sets a non-decimal base: 0 for octal, 0x or 0X for hexadecimal. In hexadecimal literals, letters
a-f and A-F represent values 10 through 15.

int_lit     = decimal_lit | octal_lit | hex_lit .
decimal_lit = ( "1" ... "9" ) { decimal_digit } .
octal_lit   = "0" { octal_digit } .
hex_lit     = "0" ( "x" | "X" ) hex_digit { hex_digit } .

42
0600
0xBadFace
170141183460469231731687303715884105727

Floating-point literals

A floating-point literal is a decimal representation of a floating-point constant. It has an
integer part, a decimal point, a fractional part, and an exponent part. The integer and fractional
part comprise decimal digits; the exponent part is an e or E followed by an optionally signed
decimal exponent. One of the integer part or the fractional part may be elided; one of the decimal
point or the exponent may be elided.

float_lit = decimals "." [ decimals ] [ exponent ] |
            decimals exponent |
            "." decimals [ exponent ] .
decimals  = decimal_digit { decimal_digit } .
exponent  = ( "e" | "E" ) [ "+" | "-" ] decimals .

0.
72.40
072.40  // == 72.40
2.71828
1.e+0
6.67428e-11
1E6
.25
.12345E+5

Imaginary literals

An imaginary literal is a decimal representation of the imaginary part of a complex constant. It
consists of a floating-point literal or decimal integer followed by the lower-case letter i.

imaginary_lit = (decimals | float_lit) "i" .

0i
011i  // == 11i
0.i
2.71828i
1.e+0i
6.67428e-11i
1E6i
.25i
.12345E+5i

Character literals

A character literal represents an integer constant, typically a Unicode code point, as one or more
characters enclosed in single quotes. Within the quotes, any character may appear except single
quote and newline. A single quoted character represents itself, while multi-character sequences
beginning with a backslash encode values in various formats.

The simplest form represents the single character within the quotes; since Go source text is
Unicode characters encoded in UTF-8, multiple UTF-8-encoded bytes may represent a single integer
value. For instance, the literal 'a' holds a single byte representing a literal a, Unicode U+0061,
value 0x61, while 'ä' holds two bytes (0xc3 0xa4) representing a literal a-dieresis, U+00E4, value
0xe4.

Several backslash escapes allow arbitrary values to be represented as ASCII text. There are four
ways to represent the integer value as a numeric constant: \x followed by exactly two hexadecimal
digits; \u followed by exactly four hexadecimal digits; \U followed by exactly eight hexadecimal
digits, and a plain backslash \ followed by exactly three octal digits. In each case the value of
the literal is the value represented by the digits in the corresponding base.

Although these representations all result in an integer, they have different valid ranges. Octal
escapes must represent a value between 0 and 255 inclusive. Hexadecimal escapes satisfy this
condition by construction. The escapes \u and \U represent Unicode code points so within them some
values are illegal, in particular those above 0x10FFFF and surrogate halves.

After a backslash, certain single-character escapes represent special values:

\a   U+0007 alert or bell
\b   U+0008 backspace
\f   U+000C form feed
\n   U+000A line feed or newline
\r   U+000D carriage return
\t   U+0009 horizontal tab
\v   U+000b vertical tab
\\   U+005c backslash
\'   U+0027 single quote  (valid escape only within character literals)
\"   U+0022 double quote  (valid escape only within string literals)

All other sequences starting with a backslash are illegal inside character literals.

char_lit         = "'" ( unicode_value | byte_value ) "'" .
unicode_value    = unicode_char | little_u_value | big_u_value | escaped_char .
byte_value       = octal_byte_value | hex_byte_value .
octal_byte_value = `\` octal_digit octal_digit octal_digit .
hex_byte_value   = `\` "x" hex_digit hex_digit .
little_u_value   = `\` "u" hex_digit hex_digit hex_digit hex_digit .
big_u_value      = `\` "U" hex_digit hex_digit hex_digit hex_digit
                           hex_digit hex_digit hex_digit hex_digit .
escaped_char     = `\` ( "a" | "b" | "f" | "n" | "r" | "t" | "v" | `\` | "'" | `"` ) .

'a'
'ä'
'本'
'\t'
'\000'
'\007'
'\377'
'\x07'
'\xff'
'\u12e4'
'\U00101234'

String literals

A string literal represents a string constant obtained from concatenating a sequence of characters.
There are two forms: raw string literals and interpreted string literals.

Raw string literals are character sequences between back quotes ``. Within the quotes, any
character is legal except back quote. The value of a raw string literal is the string composed of
the uninterpreted characters between the quotes; in particular, backslashes have no special meaning
and the string may span multiple lines.

Interpreted string literals are character sequences between double quotes "". The text between the
quotes, which may not span multiple lines, forms the value of the literal, with backslash escapes
interpreted as they are in character literals (except that \' is illegal and \" is legal). The
three-digit octal (\nnn) and two-digit hexadecimal (\xnn) escapes represent individual bytes of the
resulting string; all other escapes represent the (possibly multi-byte) UTF-8 encoding of
individual characters. Thus inside a string literal \377 and \xFF represent a single byte of value
0xFF=255, while ÿ, \u00FF, \U000000FF and \xc3\xbf represent the two bytes 0xc3 0xbf of the UTF-8
encoding of character U+00FF.

string_lit             = raw_string_lit | interpreted_string_lit .
raw_string_lit         = "`" { unicode_char | newline } "`" .
interpreted_string_lit = `"` { unicode_value | byte_value } `"` .

`abc`  // same as "abc"
`\n
\n`    // same as "\\n\n\\n"
"\n"
""
"Hello, world!\n"
"日本語"
"\u65e5本\U00008a9e"
"\xff\u00FF"

These examples all represent the same string:

"日本語"                                 // UTF-8 input text
`日本語`                                 // UTF-8 input text as a raw literal
"\u65e5\u672c\u8a9e"                    // The explicit Unicode code points
"\U000065e5\U0000672c\U00008a9e"        // The explicit Unicode code points
"\xe6\x97\xa5\xe6\x9c\xac\xe8\xaa\x9e"  // The explicit UTF-8 bytes

If the source code represents a character as two code points, such as a combining form involving an
accent and a letter, the result will be an error if placed in a character literal (it is not a
single code point), and will appear as two code points if placed in a string literal.

Constants

There are boolean constants, integer constants, floating-point constants, complex constants, and
string constants. Integer, floating-point, and complex constants are collectively called numeric
constants.

A constant value is represented by an integer, floating-point, imaginary, character, or string
literal, an identifier denoting a constant, a constant expression, a conversion with a result that
is a constant, or the result value of some built-in functions such as unsafe.Sizeof applied to any
value, cap or len applied to some expressions, real and imag applied to a complex constant and
complex applied to numeric constants. The boolean truth values are represented by the predeclared
constants true and false. The predeclared identifier iota denotes an integer constant.

In general, complex constants are a form of constant expression and are discussed in that section.

Numeric constants represent values of arbitrary precision and do not overflow.

Constants may be typed or untyped. Literal constants, true, false, iota, and certain constant
expressions containing only untyped constant operands are untyped.

A constant may be given a type explicitly by a constant declaration or conversion, or implicitly
when used in a variable declaration or an assignment or as an operand in an expression. It is an
error if the constant value cannot be represented as a value of the respective type. For instance,
3.0 can be given any integer or any floating-point type, while 2147483648.0 (equal to 1" | ">=" .
add_op     = "+" | "-" | "|" | "^" .
mul_op     = "*" | "/" | "%" | ">" | "&" | "&^" .

unary_op   = "+" | "-" | "!" | "^" | "*" | "&" | ">  &  &^
    4             +  -  |  ^
    3             `=  !`    >=
    2             &&
    1             ||

Binary operators of the same precedence associate from left to right. For instance, x / y * z is
the same as (x / y) * z.

+x
23 + 3*x[i]
x > b
f() || g()
x == y+1 &&  0

Arithmetic operators

Arithmetic operators apply to numeric values and yield a result of the same type as the first
operand. The four standard arithmetic operators (+, -, *, /) apply to integer, floating-point, and
complex types; + also applies to strings. All other arithmetic operators apply to integers only.

+    sum                    integers, floats, complex values, strings
-    difference             integers, floats, complex values
#    product                integers, floats, complex values
/    quotient               integers, floats, complex values
%    remainder              integers

&    bitwise and            integers
|    bitwise or             integers
^    bitwise xor            integers
&^   bit clear (and not)    integers

>   right shift            integer >> unsigned integer

Strings can be concatenated using the + operator or the += assignment operator:

s := "hi" + string(c)
s += " and good bye"

String addition creates a new string by concatenating the operands.

For two integer values x and y, the integer quotient q ` x / y and remainder r ` x % y satisfy the
following relationships:

x = q*y + r  and  |r| > 2     x & 3
 11      2         3         2          3
-11     -2        -3        -3          1

The shift operators shift the left operand by the shift count specified by the right operand. They
implement arithmetic shifts if the left operand is a signed integer and logical shifts if it is an
unsigned integer. There is no upper limit on the shift count. Shifts behave as if the left operand
is shifted n times by 1 for a shift count of n. As a result, x > 1
is the same as x/2 but truncated towards negative infinity.

For integer operands, the unary operators +, -, and ^ are defined as follows:

+x                          is 0 + x
-x    negation              is 0 - x
^x    bitwise complement    is m ^ x  with m = "all bits set to 1" for unsigned x
                                      and  m = -1 for signed x

For floating-point numbers, +x is the same as x, while -x is the negation of x. The result of a
floating-point division by zero is not specified beyond the IEEE-754 standard; whether a run-time
panic occurs is implementation-specific.

Integer overflow

For unsigned integer values, the operations +, -, *, and      greater
>=    greater or equal

The operands must be comparable; that is, the first operand must be assignable to the type of the
second operand, or vice versa.

The operators `= and !` apply to operands of all types except arrays and structs. All other
comparison operators apply only to integer, floating-point and string values. The result of a
comparison is defined as follows:

  * Integer values are compared in the usual way.
  * Floating point values are compared as defined by the IEEE-754 standard.
  * Two complex values u, v are equal if both real(u) `= real(v) and imag(u) `= imag(v).
  * String values are compared byte-wise (lexically).
  * Boolean values are equal if they are either both true or both false.
  * Pointer values are equal if they point to the same location or if both are nil.
  * Function values are equal if they refer to the same function or if both are nil.
  * A slice value may only be compared to nil.
  * Channel and map values are equal if they were created by the same call to make (§Making slices,
    maps, and channels) or if both are nil.
  * Interface values are equal if they have identical dynamic types and equal dynamic values or if
    both are nil.
  * An interface value x is equal to a non-interface value y if the dynamic type of x is identical
    to the static type of y and the dynamic value of x is equal to y.
  * A pointer, function, slice, channel, map, or interface value is equal to nil if it has been
    assigned the explicit value nil, if it is uninitialized, or if it has been assigned another
    value equal to nil.

Logical operators

Logical operators apply to boolean values and yield a result of the same type as the operands. The
right operand is evaluated conditionally.

&&    conditional and    p && q  is  "if p then q else false"
||    conditional or     p || q  is  "if p then true else q"
!     not                !p      is  "not p"

Address operators

For an operand x of type T, the address operation &x generates a pointer of type *T to x. The
operand must be addressable, that is, either a variable, pointer indirection, or slice indexing
operation; or a field selector of an addressable struct operand; or an array indexing operation of
an addressable array. As an exception to the addressability requirement, x may also be a composite
literal.

For an operand x of pointer type **T, the pointer indirection **x denotes the value of type T pointed
to by x.

&x
&a[f(2)]
*p
*pf(x)
Receive operator

For an operand ch of channel type, the value of the receive operation > 1  // illegal    (float64(2) is a typed floating-point constant)
const h ` "foo" > "bar"    // h `= true  (type bool)

Imaginary literals are untyped complex constants (with zero real part) and may be combined in
binary operations with untyped integer and floating-point constants; the result is an untyped
complex constant. Complex constants are always constructed from constant expressions involving
imaginary literals or constants derived from them, or calls of the built-in function complex.

const Σ = 1 - 0.707i
const Δ = Σ + 2.0e-4 - 1/1i
const Φ = iota * 1i
const iΓ = complex(0, Γ)

Constant expressions are always evaluated exactly; intermediate values and the constants themselves
may require precision significantly larger than supported by any predeclared type in the language.
The following are legal declarations:

const Huge = 1 > 98

The values of typed constants must always be accurately representable as values of the constant
type. The following constant expressions are illegal:

uint(-1)       // -1 cannot be represented as a uint
int(3.14)      // 3.14 cannot be represented as an int
int64(Huge)    // 1 max {
    x = max
}

The expression may be preceded by a simple statement, which executes before the expression is
evaluated.

if x := f(); x  z {
    return z
} else {
    return y
}

Switch statements

"Switch" statements provide multi-way execution. An expression or type specifier is compared to the
"cases" inside the "switch" to determine which branch to execute.

SwitchStmt = ExprSwitchStmt | TypeSwitchStmt .

There are two forms: expression switches and type switches. In an expression switch, the cases
contain expressions that are compared against the value of the switch expression. In a type switch,
the cases contain types that are compared against the type of a specially annotated switch
expression.

Expression switches

In an expression switch, the switch expression is evaluated and the case expressions, which need
not be constants, are evaluated left-to-right and top-to-bottom; the first one that equals the
switch expression triggers execution of the statements of the associated case; the other cases are
skipped. If no case matches and there is a "default" case, its statements are executed. There can
be at most one default case and it may appear anywhere in the "switch" statement. A missing switch
expression is equivalent to the expression true.

ExprSwitchStmt = "switch" [ SimpleStmt ";" ] [ Expression ] "{" { ExprCaseClause } "}" .
ExprCaseClause = ExprSwitchCase ":" { Statement ";" } .
ExprSwitchCase = "case" ExpressionList | "default" .

In a case or default clause, the last statement only may be a "fallthrough" statement (§Fallthrough
statement) to indicate that control should flow from the end of this clause to the first statement
of the next clause. Otherwise control flows to the end of the "switch" statement.

The expression may be preceded by a simple statement, which executes before the expression is
evaluated.

switch tag {
default: s3()
case 0, 1, 2, 3: s1()
case 4, 5, 6, 7: s2()
}

switch x := f(); {  // missing switch expression means "true"
case x  0 {
    f()
    n--
L1:
    f()
    n--
}

is erroneous because the label L1 is inside the "for" statement's block but the goto is not.

Fallthrough statements

A "fallthrough" statement transfers control to the first statement of the next case clause in a
expression "switch" statement (§Expression switches). It may be used only as the final non-empty
statement in a case or default clause in an expression "switch" statement.

FallthroughStmt = "fallthrough" .

Defer statements

A "defer" statement invokes a function whose execution is deferred to the moment the surrounding
function returns.

DeferStmt = "defer" Expression .

The expression must be a function or method call. Each time the "defer" statement executes, the
parameters to the function call are evaluated and saved anew but the function is not invoked.
Deferred function calls are executed in LIFO order immediately before the surrounding function
returns, after the return values, if any, have been evaluated, but before they are returned to the
caller. For instance, if the deferred function is a function literal and the surrounding function
has named result parameters that are in scope within the literal, the deferred function may access
and modify the result parameters before they are returned.

lock(l)
defer unlock(l)  // unlocking happens before surrounding function returns

// prints 3 2 1 0 before surrounding function returns
for i := 0; i 8-- :noexport:
* TODO golang lint                                                 :noexport:

* TODO consolidate and think beyond:  :noexport:
* TODO golang rune, byte                                           :noexport:
* HALF golang set: doesn't have                                    :noexport:

Coming from Python one of the things I miss is the superbly wonderful set collection.

This is my attempt to mimic the primary features of the set from Python. You can of course argue that there is no need for a set in Go, otherwise the creators would have added one to the standard library. To those I say simply ignore this repository and carry-on and to the rest that find this useful please contribute in helping me make it better by
* TODO golang byte, rune, string:  :noexport:
* HALF doc: release ram usage earlier, thus we can lower the space complexity:  :noexport:
* TODO ginkgo unfocus; ginkgo -r; ginkgo -r -v                     :noexport:
* TODO golang Focus, Pend                                          :noexport:
* TODO golang timeout                                              :noexport:
* TODO golang net.Listener accept timeout                          :noexport:

* TODO [#A] golang zero or more syntax                             :noexport:
* TODO golang json add tags                                        :noexport:
* TODO golang compare byte                                         :noexport:
* TODO golang stack                                                :noexport:

* #  --88-- :noexport:
* HALF golang check type of variable                               :noexport:
* TODO golang loop character in string: string to a slice of unicode code: range []rune(input) :noexport:
* TODO consolidate:             :noexport:
* HALF avoid global variable:  :noexport:
* #  --88-- :noexport:
* TODO golang implement a queue                                    :noexport:
* HALF golang byte, rune, string                                   :noexport:
#+BEGIN_SRC go
// Blog link:
// Basic Ideas: Examine from left to right.
//     If current is smaller than the next, substract. Otherwise, add
//
// Complexity: Time O(n), Space O(1)
// Related reading:
func romanToInt(s string) int {
    m := map[byte]int{'I': 1, 'V':5, 'X':10, 'L':50, 'C':100, 'D':500, 'M':1000}
    res := 0
    for i, _ := range s {
        if i == len(s)-1 {
            res += m[s[i]]
        } else{
            if m[s[i]] 8-- :noexport:
* TODO local notes                                                 :noexport:
** TODO golang initialize array with -1                             :noexport:
    l := [26]int{}
    for i, _ :` range l{ l[i]`-1 }
** TODO golang add assertion:  :noexport:
** TODO golang check whether element exists in slices               :noexport:

** HALF golang create a set for (i, j)                              :noexport:
** HALF golang hashmap can't use struct as key

** TODO golang []rune to string
** TODO golang abs

func abs(v int) int {
    if v: {
          s: "unable to find go path dir",
      }
      unable to find go path dir
  not to have occurred

  *Users*zdenny*Dropbox*private_data*work*vmware*denny_code*fluent-bit-out-syslog*cmd*cmd_suite_test.go:55
------------------------------

Ran 3 of 0 Specs in 0.015 seconds
FAIL! -- 0 Passed | 3 Failed | 0 Pending | 0 Skipped
--- FAIL: TestCmd (0.02s)
FAIL
exit status 1
FAIL	_*Users*zdenny*Dropbox*private_data*work*vmware*denny_code*fluent-bit-out-syslog/cmd	0.067s
bash-3.2$
#+END_EXAMPLE

#+BEGIN_EXAMPLE
package main_test

import (
	"errors"
	"io/ioutil"
	"os"
	"os/exec"
	"path"
	"path/filepath"
	"strings"
	"testing"
	"time"
	"fmt"

	. "github.com*onsi*ginkgo"
	. "github.com*onsi*gomega"
	"github.com*onsi*gomega/gexec"
)

func TestCmd(t *testing.T) {
	RegisterFailHandler(Fail)
	RunSpecs(t, "Cmd Suite")
}

var (
	pluginPath string
	cleanup    = func() {}
)

var _ = BeforeSuite(func() {
	detectDocker()
	pluginPath, cleanup = buildPlugin()
})

var _ = AfterSuite(func() {
	cleanup()
})

func detectDocker() {
	cmd := exec.Command("which", "docker")
	sess, err := gexec.Start(cmd, GinkgoWriter, GinkgoWriter)
	Expect(err).ToNot(HaveOccurred())
	sess.Wait()
	if sess.ExitCode() != 0 {
		Fail("docker is required to be installed and running on your machine" +
			" in order to build the plugin and run it with fluent bit")
	}
}

func buildPlugin() (string, func()) {
	tmpPath, err := ioutil.TempDir("/tmp", "")
	Expect(err).ToNot(HaveOccurred())

	gopath, err := goPath()
	Expect(err).ToNot(HaveOccurred())
	cmd := exec.Command(
		"docker",
		"run",
		"--volume", gopath+":/go",
		"--volume", tmpPath+":/output",
		"golang:latest",
		"go",
		"build",
		"-buildmode", "c-shared",
		"-o", "*output*out_syslog.so",
		"github.com*oratos*out_syslog/cmd",
	)
	sess, err := gexec.Start(cmd, GinkgoWriter, GinkgoWriter)
	Expect(err).ToNot(HaveOccurred())
	sess.Wait(5 * time.Minute)

	return path.Join(tmpPath, "out_syslog.so"), func() {
		err := os.RemoveAll(tmpPath)
		Expect(err).ToNot(HaveOccurred())
	}
}

func goPath() (string, error) {
	wd, err := os.Getwd()
	if err != nil {
		return "", err
	}
	absWd, err := filepath.Abs(wd)
	if err != nil {
		return "", err
	}
	for _, path := range strings.Split(os.Getenv("GOPATH"), ":") {
		absPath, err := filepath.Abs(path)
		fmt.Println("absWd:", absWd, " path:", path, " absPath:", absPath)
		if err != nil {
			continue
		}
		if strings.Contains(absWd, absPath) {
			return absPath, nil
		}
	}
	return "", errors.New("unable to find go path dir")
}

#+END_EXAMPLE

** TODO golang use switch:
** TODO golang use pointer as hashmap key
** HALF golang get map keys

** TODO golang whether needs to delete pointer?

** TODO golang glog
"github.com*golang*glog"

** TODO [#A]
** TODO [#A]
** TODO golang HTTP.GET()
** TODO golang []unit8, []byte
** TODO golang coverage: go tool cover
go test -cover
** HALF golang $GOROOT and $GOPATH

export GOROOT=*usr*local*Cellar*go*1.10.3*libexec
export GOPATH=*usr*local*Cellar*go/packages

#+BEGIN_EXAMPLE
export GOPATH="*Users*****work*go"
export GO="*usr*local*Cellar*go/1.8.3"
export GOROOT=$GO/libexec
export PATH=$GO*bin:$GOPATH*bin:$PATH
#+END_EXAMPLE

** TODO golang rune vs byte
** TODO golang check whether item in a int slice
** TODO golang:
** TODO golang:
** TODO emacs golang:

** HALF golang copy a map: you need to copy them by yourself
package main

import (
"fmt"
)
func main() {
    map1 := map[string]int{
        "x":1,
        "y":2,
    }
    map2 := map[string]int{}

    *** Copy Content from Map1 to Map2***
    for index,element := range map1{
         map2[index] = element
    }

    for index,element := range map2{
        fmt.Println(index,"=>",element)
    }
}

** TODO golang struct: by pointer or by reference
** TODO golang import and golang import .
#+BEGIN_EXAMPLE
import (
	"testing"

	. "github.com*onsi*ginkgo"
	. "github.com*onsi*gomega"
)
#+END_EXAMPLE

** TODO [#A] emacs setup for golang

godoc.org
Command goimports
Command goimports updates your Go import lines, adding missing ones and removing unreferenced ones.
This tool is a superset of gofmt that also fixes import statements.

** TODO golang strings.EqualFold

** HALF golang add assertion
** HALF golang create tmp folders/files
#+BEGIN_SRC go

+func openWriteFile() (*os.File, func()) {
+	tmpDir, err := ioutil.TempDir("/tmp", "")
+	Expect(err).ToNot(HaveOccurred())
+
+	f, err := ioutil.TempFile(tmpDir, "")
+	Expect(err).ToNot(HaveOccurred())
+
+	return f, func() {
+		err := os.RemoveAll(tmpDir)
+		Expect(err).ToNot(HaveOccurred())
+	}
+}
```

## effective go:

## golang workspace:
## why golang name it slice, instead of list or array?
## understand golang interfaces
Interfaces are one of most important building blocks of golang. Also, its usage make golang as language very simpler to use. for example, you can look into "io" package.

## emacs flymake for golang: when we save file, run code static check
## golang ...
	ts.start(handlerOptions...)
	return ts
}

func (t *tcpServer) start(handlerOptions ...HandlerOptions) {
	log.Printf("Starting syslog server on: %s", t.syslogAddr)
	var err error
## go mod
## go test --gingo -v
## types.go
## go bin
bin.go

MustAsset
doc.go

go generate
## operator: go code generator
## go path issue
 out.go    10   2 error           cannot find package "code.cloudfoundry.org/rfc5424" in any of:
 	*usr*local*Cellar*go*1.10.3*libexec*src*code.cloudfoundry.org/rfc5424 (from $GOROOT)
 	*Users*zdenny*go*src*code.cloudfoundry.org*rfc5424 (from $GOPATH) (go-build)
## go test -race:
go test $(eval "$PKGS_HOOK") -race
## go test $(go list ./... | grep -v vendor) -race
## go spew
## go module
cd cmd

go build

~*go*pkg/mod
## go test ./... -race
## Go Buildpack
## go get, go mod

## go over the nsx-t process manually:
## go swagger
# Ginkgo choose test scenario conditionally: env_type

# ginkgo BeforeEach check context name
# golang channel:
# consolidate
# golang mod code
```golang
	if -3 % 2 == 1 {
		fmt.Println("Yes")
	} else {
		fmt.Println("No")
	}
```
# go-dep

 curl  | sh
 apt-get install -y go-dep
# golang rune vs byte
# golang heap

# golang deepcopy an array
# one of Go's distinguishing features is the goroutine

# golang profiling:
# Read:
# golang BDD test: ginkgo gomega
Check
| Name | Summary |
| --- | --- |
| Equal | primitives comparision |
| reflect.DeepEqual | recursively dig into maps, slices, arrays, and even your own structs |
| BeEquivalentTo | compare across different types |
| ContainSubstring |  |
| HavePrefix |  |
| Equal |  |
| BeTrue |  |
| BeNil |  |
## Making Assertions in Helper Functions

```go
var _ = Describe("Turbo-encabulator", func() {
    ...
    func assertTurboEncabulatorContains(components ...string) {
        teComponents, err := turboEncabulator.GetComponents()
        Expect(err).NotTo(HaveOccurred())

        Expect(teComponents).To(HaveLen(components))
        for _, component := range components {
            Expect(teComponents).To(ContainElement(component))
        }
    }

    It("should have components", func() {
        assertTurboEncabulatorContains("semi-boloid slots", "grammeters")
    })
})
```
## NotTo vs ToNot

```text
  Expect(ACTUAL).To(Equal(EXPECTED))
  Expect(ACTUAL).NotTo(Equal(EXPECTED))
  Expect(ACTUAL).ToNot(Equal(EXPECTED))
```
## GomegaAssertion interface: Should, ShouldNot, To, ToNot, NotTo

```text
  Expect(ACTUAL).To(Equal(EXPECTED))
  Expect(ACTUAL).NotTo(Equal(EXPECTED))
  Expect(ACTUAL).ToNot(Equal(EXPECTED))
```

Expect(err).To(HaveOccurred())
Expect("foo").To(Equal("foo"))
## example: gexec-example

## Add msg to assertions: Ω(SprocketsAreLeaky()).Should(BeFalse(), "Sprockets shouldn't leak")
## Asynchronous Assertions: Eventually, Consistently

- Eventually will poll the passed in function (which must have zero-arguments and at least one return value) repeatedly and check the return value against the GomegaMatcher
  Eventually then blocks until the match succeeds or until a timeout interval has elapsed.

- Consistently checks that an assertion passes for a period of time. It does this by polling its argument repeatedly during the period. It fails if the matcher ever fails during that period.

```text
Eventually(func() []int {
    return thing.SliceImMonitoring
}).Should(HaveLen(2))

Eventually(func() string {
    return thing.Status
}).ShouldNot(Equal("Stuck Waiting"))
```

```text
Consistently(func() []int {
    return thing.MemoryUsage()
}).Should(BeNumerically("8-- :noexport:
** ginkgo structure

Structure your BDD-style tests expressively:

Nestable Describe, Context and When container blocks
BeforeEach and AfterEach blocks for setup and teardown
It and Specify blocks that hold your assertions
JustBeforeEach blocks that separate creation from configuration (also known as the subject action pattern).
BeforeSuite and AfterSuite blocks to prep for and cleanup after a suite.
** Concept: defer
** Concept: context
** #  --88-- :noexport:
** TODO DescribeTable
** TODO gexec.Build("github.com*amitkgupta*gexec-example"):
How I distribute my test code
* golang questions                                                 :noexport:
** TODO golang hashmap: map[[4]int] vs map[[]int]
** TODO golang garbage collection
** TODO go get -u k8s.io*client-go*..., vs  go get -u k8s.io*client-go vs go get -d -v k8s.io*client-go

* TODO golang hashmap use struct as key                            :noexport:
Need to be hashable
* #  --88-- :noexport:
* TODO Q: Is golang runtime like JVM?                              :noexport:
```
