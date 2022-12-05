## Library list

- **Base** - Framework base for all other libraries.
- **Angles** - Extended **Vector** functionality with methods for euler angles manipulation in 2D and 3D space.
- **Data** - Functions for working with raw data (bytes).
- **Files** - Functions for file and path manipulations.
- **Formatting** - Functions for helping with string formatting.
- **Hashing** - Different cryptographic algorithms and hash value generators.
- **IO** - Implementations of Qt-styled data streams and IO devices.
- **JSON** - [JavaScript Object Notation](https://www.json.org/) text tokenizer.
- **MarkovChain** - Simplistic [Markov Chain](https://en.wikipedia.org/wiki/Markov_chain) implementation of any kind of type.
- **Math** - Functions and algorithms for specific calculations.
- **Matrix** - Fixed-size grid of a certain number type used primarily for rotation manipulation in 2D and 3D space.
- **Parser** - Simplistic text parser and tokenizer.
- **Quaternion** - Axis-angle representation as rotation in 3D space.
- **Strings** - Functions for string manipulations.
- **Types** - Various custom class types.
- **Variant** - Values of predefined dynamic types that support expansion with custom types.
- **Vector** - Fixed-size array of a certain number type used primarily for position manipulation in 2D and 3D space.

## Customizable macros

There are a few macros that can be defined before including any of the **Dreamy Utilities** headers to customize the framework's behavior. If left undefined, the framework either defines them with a default value or locks specific functionality.

| Macro | Description | Default behavior |
| --- | --- | --- |
| `_DREAMY_CPP11` | Allow using features from `C++11`. | Set to `0` or `1`, depending on the compiler used (e.g. `0` if using `MSVC 6.0`). |
| `_DREAMY_NDEBUG_ASSERT` | Allows run-time errors upon assertion failure in non-Debug mode. | Assertions are disabled in non-Debug mode. |
| `_DREAMY_BYTE_ORDER` | Sets default endianness for the current architecture. | Set to `0` (little endian) instead of `1` (big endian). |
| `_DREAMY_BOOST_RANDOM_DEVICE` | Allows usage of Boost's non-deterministic randomization algorithms in MarkovChain library (doesn't work with `MSVC 6.0`). | Uses STL's non-deterministic randomization algorithms (in `C++11`) or simplistic `rand()` randomization (in `C++98`). |
| `_DREAMY_STL_EXCEPTION` | Allows `dreamy::CException` class to be derived from STL's exception class. | Isn't derived from the STL's exception class. |
| `_DREAMY_INDENT_WITH_SPACES` | `dreamy::CVariant` values can be indented with a specific amount of spaces upon formatted printout. | If not defined with a positive integer, indents with a singular `\t` character. |
| `_DREAMY_DEFAULT_AXES` | Sets default axes in 3D coordinate space. | Y faces upwards instead of Z. |

## General rules

- Naming conventions follow the [camelCase](https://en.wikipedia.org/wiki/Camel_case) format for the variable names and PascalCase for classes and function names.
- Identifiers follow the Apps [Hungarian notation](https://en.wikipedia.org/wiki/Hungarian_notation). 
  - If there are too many class/structure members being utilized, they are prefixed with a shortened class/structure name (e.g. `mch_rng` is a random number generator of the `CMarkovChain` class).
  - Otherwise they're just prefixed with an underscore and with no type specified (e.g. `s32 _index`).
- All functions related to trigonometry and angles use radians (use `DegToRad` and `RadToDeg` functions for conversions between radians and degrees).
- Class definitions are divided into several blocks by access specifiers (`public`, `private` etc.).
  - First come the type definitions, such as `typedef TNumVec<Type, 4> QuatVector;`.
    - Template classes include an extra type definition as `typedef Type T;`.
  - Then class fields and properties, such as `u8 _byte;`, `Str_t _name;`.
  - And finally, class methods, starting with constructors and destructors.
  - After that, division by access specifiers is mostly cosmetic to divide methods into certain "groups" (e.g. arithmetic operators).