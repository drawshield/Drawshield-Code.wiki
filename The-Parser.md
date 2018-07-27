# The DrawShield Parser

The parser is responsible for reading the blazon and converting to an intermediate form - parse tree conforming to the custom designed XML schema called BlazonML.

The parser is coded as a PHP object which is invoked for the duration of the parsing and can be deleted and garbage collected at the end of the parsing phase.

It is a top-down parser implemented by a finite state machine. Top-down parsers are straight-forward to write and understand but not very good at error recovery - Drawshield is a classic example of this!

As suggested by the name, top-down parsers start by looking for the top level element (a shield description) and looks for the lower level elements that it is composed of - in this case a shield description is composed of a field (mandatory), zero or more ordinaries or charges, and, optionally, something to go “overall”. Hence the parser will try to find a shield description by looking for a field. The field itself can take the form of simple tincture, a divided field, a treatment or a quartered shield, so it will look for each of these in turn. (Another name for top-down parser is “Recursive sde