# Vulkan - CPU Development Blog

## July 21, 2017 Status Update

I'm still working on the LLVM IR generating code.

I discovered that, when building with CMake and LLVM 3.8 installed from the Ubuntu Xenial packages, LLVM is statically linked to my program and it doesn't have any debug info for the statically-linked LLVM libraries. This is annoying when trying to debug a SIGSEGV in llvm due to bad pointers I passed in, I was hoping to view the stack frame of the LLVM function I called to see what variables were messed up, but, without the debug info available, that didn't go well.

The SPIR-V capabilities that I am initially implementing are:
* Matrix
* Shader
* InputAttachment
* Sampled1D
* Image1D
* SampledBuffer
* ImageBuffer
* ImageQuery
* DerivativeControl
* Int64

All but Int64 are required for any conforming Vulkan implementation. I'm implementing Int64 because it's really simple to add and because I want to ensure I don't run into the [mis-parsed OpSwitch bug that I found in Mesa](https://bugs.freedesktop.org/show_bug.cgi?id=101560).

## July 14, 2017 Status Update

I've finished [`generate_spirv_parser`](https://github.com/programmerjake/vulkan-cpu/tree/master/src/generate_spirv_parser) and am now working on the `master` branch again. It turns out that there are only about 20 instructions where I need to determine the integer sizes, so that took a whole lot less time than anticipated.

I'm now working on the LLVM IR generating code.

I came up with an idea for fast approximate normalization that I need for converting edge-equations from floating-point to 32-bit integers and not overflowing or underflowing the integers. I represent the edge equations in the form `a * x + b * y + c >= 0`, where `x` and `y` are in pixels, and `a`, `b`, and `c` are 32-bit integers so I can use associative arithmetic (floating-point arithmetic is [not associative due to roundoff error](http://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)). After calculating the edge-equations in floating-point form, I calculate a normalization factor by exploiting the [IEEE-754 32-bit floating-point format](https://en.wikipedia.org/wiki/Single-precision_floating-point_format#IEEE_754_single-precision_binary_floating-point_format:_binary32):

<table style="border-collapse: collapse">
<tr><th colspan="3" style="text-align: center">IEEE-754 32-bit format</td></tr>
<tr><td>Sign</td><td>Exponent</td><td>Mantissa</td></tr>
<tr><td>1 bit</td><td>8 bits</td><td>23 bits</td></tr>
</table>

The normalization method I came up with is to interpret the input floating-point number as an integer, subtract the exponent I want to end up with from the exponent field, use a bitwise-and operation to mask off the sign and mantissa, reinterpret the result as a floating-point number again, then finally multiply the resulting floating-point by all of the values I want to normalize.

See [getApproximateNormalizationFactor](https://github.com/programmerjake/tiled-renderer/blob/47e09f5d711803b8e899c3669fbeae3e62c9e32c/value_list.h#L1027) for the details.

## July 7, 2017 Status Update

Writing [`generate_spirv_parser`](https://github.com/programmerjake/vulkan-cpu/tree/master/src/generate_spirv_parser) is taking more time than I anticipated, it's rather complex for an IR parser as you have to do some global code analysis to determine if you read some integers as 32 or 64-bit, and the JSON description of the grammar doesn't state how to determine that, so I'm having to read through the spec to determine that part separately for each instruction. I may just change it to not generate the parser for the instructions that I haven't told it how to determine the integer sizes. That way, I can use less time to implement the core instructions, and leave things like OpenCL-specific operations till later.

I've decided, with some input from my mentor, to rearrange the order in which I will work on the different parts of this project: I will delay the implementation of the control-barrier lowering pass till later, and work on writing the rasterizer right after the SPIR-V to LLVM IR translator.

I've implemented [`spirv::Literal_string`](https://github.com/programmerjake/vulkan-cpu/blob/refactor_generator/src/spirv/literal_string.h) as a `std::string_view`-like class so I can represent SPIR-V strings without having to allocate memory to store them in a `std::string`.

I'm currently working in the [refactor_generator](https://github.com/programmerjake/vulkan-cpu/tree/refactor_generator) branch, so I can easily use the old code if my rewriting doesn't work.

I've added more utility code:

- [`util::Enum_map<K, V>`](https://github.com/programmerjake/vulkan-cpu/blob/refactor_generator/src/util/enum.h): `std::map` equivalent designed for using an enum as the key. Implemented using an array of a `union` containing a `std::pair<const K, V>` to hold the values and a `util::bitset` to hold a bit for each array entry to denote if that entry holds a value.

- [util/endian.h](https://github.com/programmerjake/vulkan-cpu/blob/refactor_generator/src/util/endian.h): detects endian using CMake.

I've also fixed several bugs in `util::variant`, `util::Enum_set`, and `util::filesystem::path`.

## June 30, 2017 Status Update

I didn't get much done this week partially because I've been fixing my car.

I'm still working on finishing off [`generate_spirv_parser`](https://github.com/programmerjake/vulkan-cpu/tree/master/src/generate_spirv_parser), I'm rewriting it so it's easier to modify, more understandable, and so the output has a consistent code style with the rest of the project.

I've added more utility code:

- [`text.h`](https://github.com/programmerjake/vulkan-cpu/blob/master/src/util/text.h): text encoding/decoding for `char` (UTF-8), `char16_t` (UTF-16), `char32_t` (UTF-32), and `wchar_t` (automatically picks between UTF-16 and UTF-32). Basic encoding/decoding is completely `constexpr`. Also has a handy `string_cast` function template that converts to a chosen string type.  
Example:  
`string_cast<std::u16string>(s)` converts `s` to UTF-16, where `s` is a `basic_string_view`.

- [`util::filesystem`](https://github.com/programmerjake/vulkan-cpu/blob/master/src/util/filesystem.h): partial implementation of C++17's [`std::filesystem`](http://en.cppreference.com/w/cpp/filesystem) (as of 2017-07-30, cppreference.com is not completely up-to-date)
    - follows [N4659](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/n4659.pdf), the latest working draft for C++17 (as of 2017-07-30), so, paths ending in a slash have a last element of `""`, rather than `"."`.
    - has a handy `filesystem::basic_path` template (non-standard) so you can manipulate Windows paths on Unix, and vice versa.
    - complete on Windows and Linux:
        - `filesystem::path` except for constructors that take a `std::locale`. Uses UTF-8 for narrow strings. Defined as a `typedef` of `filesystem::basic_path`. Implements the (not required by standard, see N4659 section 30.10.8.5.2) requirement of forward iterators that, for two equal iterators `a` and `b`, either `a` and `b` are non-dereferenceable or `*a` and `*b` are references bound to the same object (see N4659 section 27.2.5.6).
        - `filesystem::u8path`
        - `filesystem::is_*` except for `is_empty`: implemented in terms of `status` and `symlink_status`
        - `filesystem::filesystem_error`
        - `filesystem::file_time_type`: based on `clock_gettime` on Linux, and `GetSystemTimeAsFileTime` on Windows.
    - complete only on Linux:
        - `filesystem::directory_entry`
        - `filesystem::directory_iterator`
        - `filesystem::file_size`
        - `filesystem::hard_link_count`
        - `filesystem::last_write_time`
        - `filesystem::status`
        - `filesystem::symlink_status`
    - functions that are implemented on Linux but not Windows will `#error` when compiled on Windows, so it's not currently usable there.
    - During GSOC, I probably won't finish anything other than the Windows implementation for functions that are currently implemented on Linux because I wrote this because I needed path manipulation and directory iteration.

## June 23, 2017 Status Update

I've mostly finished [`generate_spirv_parser`](https://github.com/programmerjake/vulkan-cpu/tree/master/src/generate_spirv_parser). The generated parsers can currently parse most SPIR-V shaders (missing support for 64-bit `LiteralInteger`). I have two things left to do before it's completely finished:

- Refactor the AST to represent multiple JSON input files. This is necessary to also generate the parsers for the GLSL and OpenCL instruction set extensions.
- I need to change my code to implement [64-bit `LiteralInteger`s as needed in `OpSwitch`](https://github.com/KhronosGroup/SPIRV-Headers/issues/38#issuecomment-310430147).

I've added more utility code:

- [`util::Constexpr_array`](https://github.com/programmerjake/vulkan-cpu/blob/master/src/util/constexpr_array.h): version of `std::array` that is completely `constexpr`
- [`util::Enum_set`](https://github.com/programmerjake/vulkan-cpu/blob/master/src/util/enum.h): `std::set<Enum>` equivalent, where `Enum` is an enumeration, implemented over a `util::bitset`, requires using the `vulkan_cpu_util_generate_enum_traits` macro:

      enum My_enum
      {
          Value1 = 123, Value2 = 456, Value3 = 789
      };

      vulkan_cpu_util_generate_enum_traits(My_enum,
          My_enum::Value1,
          My_enum::Value2,
          My_enum::Value3);
- [`util::string_view`](https://github.com/programmerjake/vulkan-cpu/blob/master/src/util/string_view.h): implementation of C++17 `std::string_view`

I've made several bug reports for assorted projects:

- Intel Vulkan Driver: [SPIR-V OpSwitch with int64 not supported even though shaderInt64 is true](https://bugs.freedesktop.org/show_bug.cgi?id=101560)
- KDE's KDevelop: [AppRun script missing quotes](https://bugs.kde.org/show_bug.cgi?id=381555)
- Khronos's SPIRV-Headers: [Inconsistent documentation for LiteralInteger](https://github.com/KhronosGroup/SPIRV-Headers/issues/38) - turns out to actually be a documentation bug in [`SPIRV-Tools`](https://github.com/KhronosGroup/SPIRV-Tools), haven't reported it there yet.

## June 16, 2017 Generating spirv.h

I've mostly finished implementing the code to generate `spirv.h`, so I thought I'd write a little about what exactly gets generated.

### Background

I'm writing a utility program ([`generate_spirv_parser`](https://github.com/programmerjake/vulkan-cpu/tree/master/src/generate_spirv_parser)) that generates a SPIR-V parser from JSON descriptions of SPIR-V's grammar. This will reduce the amount of effort needed to implement future versions of SPIR-V because I will only need to implement the code that converts from the SPIR-V AST to LLVM-IR instead of having to repeat all of the SPIR-V parser code every time.

`generate_spirv_parser` will generate `spirv/spirv.h`, `spirv/parser.h`, and `spirv/parser.cpp` files from `spirv.core.grammar.json`. I have not decided how to handle `extinst.*.grammar.json` yet.

### spirv.h

`spirv.h` contains the types and enums for the SPIR-V AST. It is generated from `spirv.core.grammar.json`.

It contains:

- `Word`: a `std::uint32_t`, a SPIR-V shader is an array of `Word`s
- `magic_number`: the magic number that begins every SPIR-V shader.
- version information: the version of the SPIR-V spec. If I need to have multiple versions of the SPIR-V spec simultaneously compiled together, I'll put each version in a separate namespace.
- `Extension` and `Capability` enums: for representing which extensions and/or capabilities are enabled by a particular shader.
- `enum_traits<T>` for non-bit-mask enums: code reflection for enums. Used by `util::Enum_set`.
- `get_enumerant_name`: get the name for enum values.
- `get_directly_required_capability_set`: returns the set of required capabilities listed in the JSON source for each enum value.
- `get_directly_required_extension_set`: likewise for extensions.
- `Op` enum: enum for SPIR-V instructions.
- <code>struct Op\*</code>: AST node for each instruction.  
Members:
    - `get_opcode()`: returns the `Op` enumerant that corresponds to this instruction, for use in `template` code.
    - default constructor
    - member variable for each operand of this particular instruction
    - constructor that takes a parameter for each member variable

#### Example generated code:

`OpName` assigns a name to a particular variable (`target`) for debugging purposes.

    struct OpName
    {
        static constexpr Op get_opcode() noexcept
        {
            return Op::OpName;
        }
        IdRef target;
        LiteralString name;
        OpName() : target(), name()
        {
        }
        OpName(IdRef target, LiteralString name) : target(std::move(target)), name(std::move(name))
        {
        }
    };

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
