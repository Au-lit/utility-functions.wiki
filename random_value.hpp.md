## `Aulit::uniform_random_value()`, a somewhat easy to use function for generating random values.
### Example usage:
```cpp
int randomInt = Aulit::uniform_random_value(1, 100);
float randomFloat = Aulit::uniform_random_value(1.0f, 100.0f);
double randomDouble = Aulit::uniform_random_value(1.0, 100.0);
```
For the instance where you want a random boolean you can write :
```cpp
bool randomBool = Aulit::uniform_random_value<bool>();
```
If you don't provide one or two of the values it will still “work”:
```cpp
// interval : [1.0, 100.0]
Aulit::uniform_random_value(1.0, 100.0);
// interval : [1.0, std::numeric_limits<double>::max()]
Aulit::uniform_random_value(1.0);
// interval : [static_cast<double>(0), std::numeric_limits<double>::max()]
Aulit::uniform_random_value<double>();
```
When you have diferrent input types (assuming they are implicitly convertible) choose the right one with the syntax :
```cpp
auto randomValue = Aulit::uniform_random_value<theTypeYouWant>(aValue, anOtherValueWithAnOtherType);
// For example :
float randomFloat = Aulit::uniform_random_value<float>(1u, 100.0f); // (a mix of unsigned int and float)
```
### Reseeding
You can reseed with the syntax below.
```cpp
Aulit::uniform_random_value<Aulit::reseed_engine>();
```
The function will then return the seed used so in reality this is more like:
```cpp
auto seed_used = Aulit::uniform_random_value<Aulit::reseed_engine>();
```
Here `decltype(seed_used)` is `Aulit::reseed_engine` which is implicitly convertible to `unsigned int`. I.e. :
```cpp
unsigned int seed_used = Aulit::uniform_random_value<Aulit::reseed_engine>();
```
is just as much valid valid and (in theory) better.

***
#### Notes: 
- `uniform_random_value()` is not marked as `[[nodiscard]]` (even when available) because it is perfectly fine to discard the value when [reseeding](https://github.com/Au-lit/utility-functions/wiki/random_value.hpp#reseeding).
- `uniform_random_value()` will not work with `char` or `unsigned char` because `std::uniform_int_distribution` won't too (this problem might be addressed soon).
- [Reseeding](https://github.com/Au-lit/utility-functions/wiki/random_value.hpp#reseeding) can issue a warning.