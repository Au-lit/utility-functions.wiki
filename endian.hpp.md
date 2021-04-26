## A set of utility functions for handling endianness.
Note : all functions are in the `Aulit::endian` namespace.
#### `swap_endian(auto value)`
Returns a copy of `value` with endianness swapped.
#### `native_to_little(auto value)`
Converts `value` from native byte order to little-endian byte order.
#### `native_to_big(auto value)`
Converts `value` from native byte order to big-endian byte order.
#### `big_to_native(auto value)`
Converts `value` from big-endian byte order to native byte order.
#### `little_to_native(auto value)`
Converts `value` from little-endian byte order to native byte order.