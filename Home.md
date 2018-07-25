The DrawShield code is organised into three sections which function as a pipeline:

*The Parser* - responsible for reading and understanding the blazon language, this produces a parse tree in a custom XML format conforming to a custom schema known as BlazonML.

*The Analyser* - this takes as input the parse tree XML and carries out additional processing such as adding links, resolving cross references and so on. Its output is in the same format but with additions to the XML content.

*The SVG Renderer* - this takes as input the XML parse tree from the analyser and produces an SVG representation of the blazon (the XML parse tree is included as meta-data within the SVG file).