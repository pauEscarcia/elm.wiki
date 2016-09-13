## Elm-repl
`elm-repl` lets you play with simple Elm expressions.
### Use 
You can type in expressions, definitions, union types, and module imports using normal Elm syntax.
```
> 1 + 1
2 : number

> "hello" ++ "world"
"helloworld" : String 
```
The same can be done with definitions and union types:
```
> fortyTwo = 42
42 : number

> f n = n + 1
<function> : number -> number

> f 41
42 : number

> factorial n = \
|   if n < 1 then 1 \
|            else n * factorial (n-1)
<function> : number -> number

> factorial 5   
120 : number

> type Either a b = Left a | Right b

> case Left 32 of \
|   Left n -> 2 * n \
|   Right m -> m + 1
64 : number
```
You can import standard libraries and any library reachable from the directory where elm-repl is running:
```
> import String

> String.length "hello"
5 : Int

> String.reverse "flow"
"wolf" : String
```
You can import your modules too, so if you create a module named MyThing in your project, you can say import MyThing in the REPL and get access to all the values it exposes.

## Elm-Reactor
Interactive developemt tool that makes it easier to develop Elm programas. Key features include:
* Automatically compile any elm program
* Compatible with any editor 

###Use 
Navigate to the Elm project you want to work on. A great proyect to get started with is elm-architecture-tutorial which contains some simple programs that should be fun to debug.

In the root of your Elm proyect start reactor with:
```
elm-reactor
```
Now open `http://localhost:8000` in your browser. You should see a navigation page for your project.

Click on any file to see what it looks like. For example, you can navigate to an Elm file like examples/1-button.elm and try it out. If you modify the file, you can just refresh that page and see the new version!

##Elm-make
`elm-make` builds Elm projects. It can compile Elm code to HTML or JavaScript. It is the most general way to compile Elm code, so if your project becomes too advanced for `elm-reactor`, you will want to start using `elm-make` directly.

Say you want to compile `Main.elm` to an HTML file named `main.html`. You would run this command:
```
elm-make Main.elm --output=main.html
```
**Notable flags:**
Notable flags:

* `--warn` prints warnings to improve code quality

##Elm-package
`elm-package` downloads and publishes packages from our package catalog. As community members solve problems in a nice way, they share their code in the package catalog for anyone to use!

Say you want to use evancz/elm-http and NoRedInk/elm-decode-pipeline to make HTTP requests to a server and turn the resulting JSON into Elm values. You would say:
```
elm-package install evancz/elm-http
elm-package install NoRedInk/elm-decode-pipeline
```
This will add the dependencies to your `elm-package.json` file that describes your project. (Or create it if you do not have one yet!) More information about all this here!

**Notable commands:**
* `install`: install the dependencies in elm-package.json
* `publish`: publish your library to the Elm Package Catalog
* `bump`: bump version numbers based on API changes
* `diff`: get the difference between two APIs