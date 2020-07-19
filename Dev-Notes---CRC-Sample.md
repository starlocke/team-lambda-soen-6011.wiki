A sample CRC Diagram, based on:
http://www.agilemodeling.com/artifacts/crcModel.htm

![](out/Dev-Notes---CRC-Sample/CRC-Sample.svg)

<!--
```
@startuml CRC-Sample

left to right direction
skinparam handwritten true
skinparam packageStyle rectangle
skinparam ClassFontStyle italic
hide circle
hide empty fields
hide empty methods

namespace Customer {
  class responsibilities {
    places orders
    knows name
    knows address
    knows customer number
    knows order history
  }
  class collaborators{
    Order
  }
  responsibilities -[hidden]- collaborators
}

namespace Order {
  class responsibilities {
    knows placement date
    knows delivery date
    knows total
    knows applicable taxes
    knows order number
    knows order items
  }
  class collaborators{
    OrderItem
  }
  responsibilities -[hidden]- collaborators
}

@enduml
```
-->

Further reference materials:

- http://c2.com/doc/oopsla89/paper.html
