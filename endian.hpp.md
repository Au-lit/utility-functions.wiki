## A set of utility functions for handling endianness.
Note: There is one missing functionality from this library: inplace variants for all funcs. It will be added soon though. But at least currently all functions: 
- are `constexpr`.
- don’t throw.
- are in the `Aulit::endian` namespace. (this _might_ not be a positive point...)

Below is the (actual) documentation.
***
#### `swap_endian(auto value)`
Returns a copy of `value` with endianness swapped. With it you can implement all other functions from here.
#### `native_to_little(auto value)`
Converts `value` from native byte order to little-endian byte order.
#### `native_to_big(auto value)`
Converts `value` from native byte order to big-endian byte order.
```cpp
auto networkData = Aulit::endian::native_to_big(nativeData);
```
#### `big_to_native(auto value)`
Converts `value` from big-endian byte order to native byte order.

Example usage:
```cpp
// From a soon to release library...
// (code inspired by https://gist.github.com/XProger/96253e93baccfbf338de)
constexpr std::uint32_t blend(std::uint32_t color1, 
                              std::uint32_t color2,
                              std::uint8_t alpha) noexcept {
    // The colour is RGBA8
    constexpr auto rbMask = Aulit::endian::big_to_native(0xff00ff00);
    constexpr auto gMask = Aulit::endian::big_to_native(0x00ff0000);
    std::uint32_t rb = color1 & rbMask;
    std::uint32_t g = color1 & gMask;
    rb += ((color2 & rbMask) - rb) * alpha >> 8;
    g  += ((color2 & gMask) -  g) * alpha >> 8;
    return (rb & rbMask) | (g & gMask);
}
```
#### `little_to_native(auto value)`
Converts `value` from little-endian byte order to native byte order.

***
#### Notes:
- There is one missing functionality from this library: inplace variants for all funcs. It will be added soon though. 
- Currently all functions: 
    - are `constexpr`.
    - don’t throw.
    - are in the `Aulit::endian` namespace. (this _might_ not be a positive point...)
