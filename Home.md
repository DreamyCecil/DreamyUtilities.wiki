## This project is still heavily work-in-progress as well as any documentation for it!

*It's made primarily for my own personal use to make all modules compatible with each other and to avoid code duplication across several projects.*

*The framework is designed to be as self-documenting and easily understandable as possible by having a lot of comments attached to each class and function. Proper documentation will be released at a later point.*

---

**Dreamy Utilities** is a framework of simple header libraries that extend C++ functionality via a collection of convenient modules.

The main inspirations behind many design choices are Boost and Qt frameworks.

## Utilizes

- C++ Standard Library
- [Boost 1.34.1](https://www.boost.org/users/history/version_1_34_1.html) classes per library:
  - **MarkovChain** (optional): `boost::mt19937`, `boost::uniform_int`, `boost::uniform_real`, `boost::random_device`

## Notes

- It is written primarily for `MSVC` and `GCC` compilers:
  - **MSVC**: 6.0 (`C++98`), 12.0 (`C++11`)
  - **GCC**: 9.4.0 (`C++98` and `C++11`)
- It's been decided to settle on Boost 1.34.1 because it's the highest version that's still properly supported by `MSVC 6.0`.
  - Any version higher than 1.34.1 causes internal compiler errors (without Service Pack 6) or just isn't supported by `MSVC 6.0`.
  - You may utilize any version you'd like if you're using `C++11`.

## License

**Dreamy Utilities** is licensed under the MIT license (see `LICENSE` file).