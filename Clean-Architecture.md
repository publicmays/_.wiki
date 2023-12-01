# Clean Architecture
_A Craftsman's Guide to Software Structure and Design_

> Robert C. Martin

## SRP: The Single Responsibility Principle

* A module should be responsible to on, and only one, actor.

Key
| Word | Definition | 
| --- | --- |
| actor | a group: one or more people who require that change |
| module | cohesive set of functions and data structures (ex. source file) |
| cohesion | force that binds together the code responsible to a single actor |

* What happens when you violate this principle? 
### Symptom 1: Accidental Duplication