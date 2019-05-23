Coding Conventions from ts-lint:
* variables with an `_` (underscore) before its name e.g. `_myVariable` is ignored by the *no unused vars* linting rule. Reason: angular uses some variables in html templates. The linter does not recognize them as used.
* Tip: You can inject services like `fooService` or with `_fooService_`. This is helpful when injecting services which only get used in the template. Example: `constructor(private _myService_ : MyService) ... // linting succeeds`, devs "know" it is template bound
* template bound variables should be prefixed with an `_` (underscore)
* NearW: functions with no member-access are declared `public` now (they were `public` by default before anyway). Inform team to check files from time to time, if some functions can be declared private