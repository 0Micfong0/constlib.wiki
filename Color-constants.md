# Color constants

The color constants' names are exactly the same as those of **HTML standard colors**.

## Usage

The color constants can be accessed in the following way:

```Python
from constlib import color
print(color.red)
```

The code above will print a `Color` object, which has two auto-generated attributes:
* `string`, which is an RGB HEX string of the color
* `array`, which is an RGB int-based tuple of the color

### Example

```Python
from constlib import color
print('forestgreen', color.forestgreen.string, color.forestgreen.array)
```

## Constant List

🚧 Under Construction 🚧 