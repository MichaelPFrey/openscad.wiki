retire boost-utils.cc with boost 1.60.0 or C++17

This is mend as a reminder once the minimum version gets bumped for other reasons and long therm goal. Short to mid therm we need to maintain boost-utils.cc.

https://github.com/openscad/openscad/blob/master/src/boost-utils.cc is a work around. I think that both boost and c++ standard libraries will be better tested and support then a down stream workaround.

boost has lexically_relative as of 1.60.0 [1](https://www.boost.org/doc/libs/1_60_0/libs/filesystem/doc/reference.html)

c++ has lexically_relative as of c++17 [2](https://en.cppreference.com/w/cpp/filesystem/path/lexically_normal)