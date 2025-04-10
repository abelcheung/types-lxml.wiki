Lxml parsers support [accepting a custom defined target object][lxml-target-parser] via `target` parameter.

Page TBD

[lxml-target-parser]: https://lxml.de/parsing.html#the-target-parser-interface

## Boilerplate code for parser target

```python
if TYPE_CHECKING:
    from lxml.etree import ParserTarget
else:
    from typing import GenericAlias
    class ParserTarget:
        __class_getitem__ = classmethod(GenericAlias)
```

After including above code, it is possible to inherit `ParserTarget` in your custom target. Here is a superfluous example target that calculates input content length:

```python
class MyTarget(ParserTarget[int]):
    def __init__(self) -> None:
        self._len = 0

    def data(self, data: str) -> None:
        self._len += len(data)

    def close(self) -> int:
        return self._len
```
