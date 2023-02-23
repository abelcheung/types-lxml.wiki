## Summary

_(This document is still a WIP)_

Since `types-lxml` release (_TBD_), some incompatible change of `lxml Element` inheritance is introduced,
primarily intended to simplify type checking usage.

## Rationale

One of the biggest surprise for annotation is that, though `_Comment`, `_PI` and `_Entity`
are inherited from `_Element`, the HTML counterparts are _not_ true for `HtmlElement` &mdash;
they exist independently.  Their common denominator is a mixin class (`HtmlMixin`), which
unfortunately contains quite a few methods / properties that only make sense in `HtmlElement`
(for example, `HtmlComment` never contains any `class` attribute nor associates with any
label element).

## Inheritance in source

`lxml.etree._Element` and their descendants in source code can be illustrted by following abirdged diagram.

- Most prominent element classes from each package are colored in teal.
- `lxml.html` and `lxml.objectify` package are stripped down for simplicity,
  subelements from these subpackages do not play any important role in the topic discussed here.

![Diagram showing inheritance of lxml Element in source code](https://user-images.githubusercontent.com/83110/220244500-4a7e7eac-e1ca-4424-a309-c419769e5878.png)

## Inheritance in stub

This illustrates how inheritance is changed in `types-lxml` stub. 
Note the following changes when compared with above diagram:

1. `lxml.html.HtmlMixin` methods and properties are merged into `HtmlElement`.
2. `HtmlComment` and `HtmlEntity` used to be a subclass of `HtmlMixin`; now
   they inherit from `HtmlElement` instead. _(They are marked in pink)_
3. `HtmlProcessingInstruction` is completely removed.

![Diagram showing inheritance of lxml Element in types-lxml stub](https://user-images.githubusercontent.com/83110/220820761-fec638e5-2daa-4622-92ea-f4d3ef03da06.png)

## Notes about diagrams

Please visit [this gist](https://gist.github.com/abelcheung/6dd02527d3073176836d93aa9ecea7ba) to access all UML source of diagrams as well as their description.