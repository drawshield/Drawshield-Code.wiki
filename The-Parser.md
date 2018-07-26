# The DrawShield Parser

The parser is responsible for reading the blazon and converting to an intermediate form - parse tree conforming to the custom designed XML schema called BlazonML.

The parser is coded as a PHP object which is invoked for the duration of the parsing and can be deleted and garbage collected at the end of the parsing phase.

It is a top-down parser implemented by a finite state machine. Top-down parsers are straight-forward to write and understand but not very good at error recovery - Drawshield is a classic example of this!

