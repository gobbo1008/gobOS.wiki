Text utilities
os.loadAPI("apis/gobText")

**gobText.WriteLine(text)**

Writes text and moves cursor into next line
_gobText.WriteLine("Hello World")_

**gobTect.ReadLine([subst])**

Reads user input and moves cursor into next line.
Optional parameter subst (string) specifies character to mask user input with
_foo = gobText.ReadLine()_
_password = gobText.ReadLine("*")_ will show asterisks instead of letters