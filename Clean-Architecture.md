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

```mermaid
classDiagram
  class CFO {
  }
  class COO {
  }
  class CTO {
  }

  class Employee {
    + calculatePay()
    + reportHours()
    + save()
  }

  CFO --|> Employee
  COO --|> Employee
  CTO --|> Employee
```

***

**Figure 7.1** The `Employee` class

The class violates the SRP because those 3 methods are responsible to 3 very different actors.

* `calculatePay()` specified by accounting department, reports to CFO
* `reportHours()` specified and used by human resources department, reports to COO
* `save()` is specified by the database admins (DBAs), reports to CTO

**Consequence**
* Developers have coupled each of these actors to the others
* Causes the actions of CFO's team to affect something that the COO's team depends on.

**Example**

* calculating non-overtime hours share a common algorithm
* Suppose developers who are careful and do not want to duplicate code, put that algorithm into a function named `regularHours()`

```mermaid
flowchart TD
    A[calculatePay]-->B[regularHours]
    C[reportHours]-->B[regularHours]
```

**Figure 7.2** Shared algorithm
