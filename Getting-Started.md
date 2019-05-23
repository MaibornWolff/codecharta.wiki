TODO: this is a work in progress

Explain purpose on main page, make a short reference here

# Build

* TravisCI

# Analysis (Kotlin)

* Kotlin
* Pipes&Filters Architecture. 
* What are importers, exporters, filters

## Important Concepts

* Metrics

## How to write a new Importer/Exporter/Filter

# Visualization (Typescript)

## Important Tech

* Typescript
* npm
* plopjs
* AngularJs 1.x, specifically what are Components, Services
* Jest for tests. Tip: Jest can mock everyting
* ThreeJs for 3d visualization
* d3 for tree map algorithm and tree hierarchy (parent-child relations)
* webpack for packing
* nwjs

## Important Concepts

* Dependency Injection
* Observer Pattern (`.subscribe(...)`)
* 2D Squarified TreeMap

## Coding Conventions from ts-lint:
* variables with an `_` (underscore) before its name e.g. `_myVariable` is ignored by the *no unused vars* linting rule. Reason: angular uses some variables in html templates. The linter does not recognize them as used.
* Tip: You can inject services like `fooService` or with `_fooService_`. This is helpful when injecting services which only get used in the template. Example: `constructor(private _myService_ : MyService) ... // linting succeeds`, devs "know" it is template bound
* template bound variables should be prefixed with an `_` (underscore)
* NearW: functions with no member-access are declared `public` now (they were `public` by default before anyway). Inform team to check files from time to time, if some functions can be declared private