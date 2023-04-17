## TL;DR

To migitate type error, either:

1. Quote all subscripted annotations as string
2. Use `from __future__ import annotations`

## Description of problem, part 1

Starting from Python 3.7, classes support subscript notation
([PEP 560 &mdash; Core support for typing module and generic types](https://peps.python.org/pep-0560/)) to denote, e.g.,
a collection of some other types. Python native data types
(`list`, `dict` etc) supported this since 3.9, such as `list[int]`,
`dict[str, str]` etc.

It is used extensively in `types-lxml` for 'specialising' classes
in lxml. Sometimes, classes behave differently depending on
initialisation arguments. However, when writing functions or methods
that make use of such classes as argument, it is unavoidable to
encounter errors like the following, if not taking precaution:

    TypeError: 'type' object is not subscriptable

## Example

For example,
[Element Tree](https://lxml.de/tutorial.html#the-elementtree-class)
can contain different kinds of elements:

- Normal XML elements (`lxml.etree._Element` and friends)
- HTML elements (`lxml.html.HtmlElement` and friends)
- Objectified Element (`lxml.objectify.ObjectifiedElement`)

This difference depends on input `parser` argument of certain
lxml functions that produce Element Tree, such as:

- `lxml.etree.ElementTree()` factory function
- `lxml.etree.parse()` module function

And in turn, this affects the type of `.parser` property and type of
root element inside the tree.

## Description of problem, part 2

However, lxml runtime will probably never support subscripted usage
due to its nature; lxml is implemented in Cython, and maintains
compatibility with _very_ ancient Python versions.
Such situation will lead to conflict when aforementioned classes
are used and annotated directly in, say, function arguments,
as illustrated in following example:

```python
from lxml.etree import _Element, _ElementTree, XMLParser

def get_parser(tree: _ElementTree[_Element]) -> XMLParser[_Element]:
    ...
```

Usage of above code would lead to `TypeError` message mentioned before,
because runtime `lxml` classes actually don't support subscripts
during runtime.

## The fix

Similar problem has already been [asked and answered](https://stackoverflow.com/a/75801151/3830926)
on StackOverflow, but that deals with native data types. Our sitatuion is
a little bit different (and simpler).

### 1. Quote subscripted annotation as string

Modifying above code example:

```python
from lxml.etree import _Element, _ElementTree, XMLParser

def get_parser(tree: "_ElementTree[_Element]") -> "XMLParser[_Element]":
    ...
```

This allows Python interpreter to skip evaluating the annotation, but static
type checkers can still understand.

### 2. Use `from __future__ import annotations`

This is established in ([PEP 563 &mdash; Postponed Evaluation of Annotations](https://peps.python.org/pep-0563/)). It is effectively the same as automatically applying method (1) to all annotations in the same file.

## Scope of subscript usage

Here are the classes making use of subscripts in annotation:

| Class | Description |
| --- | --- |
| `lxml.etree._ElementTree` | As described above. Its subscript denotes the type of element contained in ElementTree. |
| `lxml.etree.XMLParser`, `lxml.etree.HTMLParser` | Document / content parsers. They  are the main factor deciding which kind of elements are produced. More on it in next document section. |
| `lxml.builder.ElementMaker` | Element factory function. Similar to parsers, the subscript denotes what kind of elements would be produced. |
| `lxml.sax.ElementTreeContentHandler` | lxml adapter for official python sax event handler. Its subscript denotes the kind of Element Tree that would be produced in `.etree` property. |
| `lxml.etree._IDDict` | Dictionary-like class that contains mapping of `XML:ID` attribute name to corresponding element. The subscript indicates type of element. |
| `lxml.etree._ElementUnicodeResult` | One of the possible output (string) when evaluating XPath expressions, as described in [official document](https://lxml.de/xpathxslt.html#xpath-return-values). This string subclass contains `.getparent()` method, allowing to access the original element that produced the string. |
| `lxml.etree.ParserTarget` | (Temporarily abandoned in `types-lxml`) [Custom parser target support](https://lxml.de/parsing.html#events-with-custom-targets) |
