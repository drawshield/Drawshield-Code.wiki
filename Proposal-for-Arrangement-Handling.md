# Proposal for Arrangement Handling

This page is a placeholder for some thoughts about some new code to manage the arrangement of charges on the field. The placement of any given charge depends on many variables, not limited to:

* How many other charges there are
* The "shape" of the area available
* Specific ordering of rows given in the blazon
* A specific arrangement given in the blazon
* Whether the charges are "on" or "around" an ordinary, or another charge
* Whether the charges, once arranged, are then placed in a specific location by the blazon

At present this functionality is implemented by a 1,200+ line if/then/else statement. This is not ideal(!). It is fragile, hard to debug and not clear what combinations of the criteria above are actually handled.