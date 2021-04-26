### `Aulit::uniform_random_value()`, defined in header `random_value.hpp`

To use `Aulit::uniform_random_value()` include/paste the header `random_value.hpp` in your project; you can after simply write :
```cpp
int randomInt = Aulit::uniform_random_value(1, 100);
float randomFloat = Aulit::uniform_random_value(1.0f, 100.0f);
double randomDouble = Aulit::uniform_random_value(1.0, 100.0);
```
For the instance where you want a random boolean you can write :
```cpp
bool randomBool = Aulit::uniform_random_value<bool>();
```

When you have diferrent input types (assuming they are implicitly convertible) choose the right one with the syntax :
```cpp
auto randomValue = Aulit::uniform_random_value<theTypeYouWant>(aValue, anOtherValueWithAnOtherType);
// For example :
float randomFloat = Aulit::uniform_random_value<float>(1u, 100.0f); // (a mix of unsigned and float)
```
_© Copyright 2021 Ollivier Roberge_