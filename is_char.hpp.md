### This header defines the `is_char<T>` type trait, and the `character` concept (if C++20).
```cpp
bool is_char_char = Aulit::is_char<char>::value; // true
bool is_char_int = Aulit::is_char<int>::value; // false
```
There are some functionalities which requires a certain compiler support (for example inline vars). Theses are enabled when available.
If you have C++17 an alias to `Aulit::is_char<T>::value` exists : `Aulit::is_char_v<T>`.
```cpp
bool is_char_v_char16_t = Aulit::is_char_v<char16_t>; // true
```
If you have C++20 `Aulit::is_char_v<char8_t>` will return true.
Also with C++20 a concept `character` is defined :
```cpp
bool is_char_char8_t = Aulit::character<char8_t>; // true, in C++20