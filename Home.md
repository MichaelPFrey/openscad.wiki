https://github.com/openscad/openscad/issues/1843

https://github.com/openscad/openscad/blob/a1f1bd502ca633984ff5c7483df046bb63568211/src/expression.h#L260

https://github.com/openscad/openscad/blob/master/src/parser.y#L488

https://github.com/openscad/openscad/blob/master/src/expr.cc#L447

https://github.com/openscad/openscad/blob/master/src/expr.cc#L458

https://github.com/openscad/openscad/blob/master/src/expr.cc#L469

----

https://github.com/openscad/openscad/blob/master/src/context.cc#L150

----

Location::NONE

----

ctest -C All

-> regenerate tests

----

a=100;

for (i = [0:a*a]){
    echo(i);
}

----