Text utilities

`os.loadAPI("apis/gobText")`

## gobText.WriteLine(text)
Writes text and moves cursor into next line

`gobText.WriteLine("Hello World")`

## gobText.ReadLine([subst])
Reads user input and moves cursor into next line.
Optional parameter subst (string) specifies character to mask user input with

`foo = gobText.ReadLine()` will store user input in variable `foo`

`password = gobText.ReadLine("*")` will show asterisks instead of letters