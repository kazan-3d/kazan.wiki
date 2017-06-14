# Vulkan-CPU Development Blog

## June 13, 2017 Initial Status Report

This project is to implement the [Vulkan API](https://www.khronos.org/vulkan/) by using software rendering powered by [LLVM](http://llvm.org/).  
[GSOC 2017 Project Proposal - Software Renderer for Vulkan](https://github.com/programmerjake/vulkan-cpu/blob/master/docs/GSOC%202017%20Project%20Proposal%20-%20Software%20Renderer%20for%20Vulkan.pdf)

### Licensing
I am licensing all of the non-test code under the [MIT license](https://opensource.org/licenses/MIT). Some of the test code (everything in the [compile-performance-test](https://github.com/programmerjake/vulkan-cpu/tree/compile-performance-test) branch) is [licensed](https://github.com/programmerjake/vulkan-cpu/blob/compile-performance-test/COPYING) under the [GPL license](https://www.gnu.org/licenses/gpl.html) because it uses code from [SuperTuxKart](https://supertuxkart.net/Main_Page).

### Implementation
I am using C++14 as the implementation language.
I have decided to use [CMake](https://cmake.org/) to build my project.
I have decided to design my project to use [clang](http://clang.llvm.org/) as the only supported compiler as I will need clang anyway in order to compile code, like the rasterizer, that will end up being linked with the user's [SPIR-V](https://www.khronos.org/registry/spir-v/) shaders after being translated into LLVM IR and JIT compiled to machine code.

The code I've completed so far:
- a [JSON](http://www.json.org/) parser - in [src/json](https://github.com/programmerjake/vulkan-cpu/tree/master/src/json). I copied and re-licensed the number to text conversion algorithm from my incomplete [ECMAScript engine](https://github.com/programmerjake/javascript-tasklets).
- some of the C++17 type traits and utilities
   - [`variant`](http://en.cppreference.com/w/cpp/utility/variant) - in [src/util/variant.h](https://github.com/programmerjake/vulkan-cpu/blob/master/src/util/variant.h)
   - [`optional`](http://en.cppreference.com/w/cpp/utility/optional) - in [src/util/optional.h](https://github.com/programmerjake/vulkan-cpu/blob/master/src/util/optional.h)
   - [`void_t`](http://en.cppreference.com/w/cpp/types/void_t) - in [src/util/void_t.h](https://github.com/programmerjake/vulkan-cpu/blob/master/src/util/void_t.h)
   - [swappable traits](http://en.cppreference.com/w/cpp/types/is_swappable) - in [src/util/is_swappable.h](https://github.com/programmerjake/vulkan-cpu/blob/master/src/util/is_swappable.h)
   - [`invoke`](http://en.cppreference.com/w/cpp/utility/functional/invoke) and [related](http://en.cppreference.com/w/cpp/types/is_invocable) [traits](http://en.cppreference.com/w/cpp/types/result_of) - in [src/util/invoke.h](https://github.com/programmerjake/vulkan-cpu/blob/master/src/util/invoke.h)
- a soft float implementation - in [src/util/soft_float.h](https://github.com/programmerjake/vulkan-cpu/blob/master/src/util/soft_float.h). Based on the IEEE 754 floating-point standard. Uses a 16 bit exponent and a 64 bit mantissa and supports infinities, NaNs, and denormal values. Used by the JSON parser to convert between text and IEEE754 double precision (C++ `double`) values. I copied and re-licensed it from my incomplete [ECMAScript engine](https://github.com/programmerjake/javascript-tasklets). It is completely C++14 `constexpr` (except for conversion from/to `double` and `long double`, because the required functions from `<cmath>` are not `constexpr`). It supports correctly rounded (to nearest, ties to even, except for conversion to integer) unary +, unary -, binary +, binary -, binary *, binary /, and conversion from/to `double`, `long double`, `std::int64_t`, and `std::uint64_t`. It also supports all 6 comparison operators (<, >, <=, >=, ==, and !=), all rounding to integer operations (round, trunc, floor, and ceil), pow (only when the exponent is an integer), ilogb, scalbn, log2, log10, and log operations.
- a completely `constexpr` `std::bitset` implementation - in [src/util/bitset.h](https://github.com/programmerjake/vulkan-cpu/blob/master/src/util/bitset.h). Also supports fast bit search operations (`find_first`, and `find_last`).
- a completely `constexpr` `std::array` implementation - in [src/util/constexpr_array.h](https://github.com/programmerjake/vulkan-cpu/blob/master/src/util/bitset.h). Also supports fast bit search operations (`find_first`, and `find_last`).

Code I'm still working on:
- [`generate_spirv_parser`](https://github.com/programmerjake/vulkan-cpu/tree/master/src/generate_spirv_parser) - utility program that will create the SPIR-V parser and associated headers from the JSON descriptions of SPIR-V's grammar (in [src/khronos-spirv](https://github.com/programmerjake/vulkan-cpu/tree/master/src/khronos-spirv), copied from [Khronos's SPIRV-Headers](https://github.com/KhronosGroup/SPIRV-Headers/tree/63e1062a194750b354d48be8c16750d7a4d0dc4e/include/spirv/1.2)).

