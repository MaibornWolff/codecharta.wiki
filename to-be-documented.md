Coding Convention:
* variables with an _ before its name e.g. _myVariable are ignored by the "no unused vars" linting rule. Reason: angular uses some variables in html templates. The linter does not recognize them as used.
* Tip: You can inject services with their name or with _name_. This is helpful when injectin services which only get used in the template. Example: constructor(private _myService_ : MyService) ... // linting succeeds, devs "know" it is template bound
* template bound variables should be prefixed with an _