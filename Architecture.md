# Overview
This section of the wiki discusses the technical requirements for Stealth FPS Core, what architectural options we have considered to deliver the project, a specific architecture which we will implement, and the reasoning behind the choice.

It also shows the planned architecture of the game, with all of it's classes, objects, and components.


# Architectural Options
Three different architecture options were considered for this project:  
## Inheritance-based
![inheritance architecture](https://github.com/user-attachments/assets/7e8bbb40-9ea6-4826-a0b8-df3661068fb8)

**Pros**
- Provides a base set of attributes for every child class to use.
- Simplifies creating variations of classes for the client (new enemies, new weapons, etc.).

**Cons**
- There don't seem to be many opportunities to make use of inheritance's benefits in this project; there are few types of weapons and one enemy.
- Highly coupled. If a change needs to be made to the parent class to accommodate for a new child class, it could have adverse effects on existing children.

## Component-based
![component architecture](https://github.com/user-attachments/assets/3a12969b-5d18-4586-b137-b285f0577fce)

**Pros**
- The client is "very familiar" with component-based architectures.
- A relatively simple architecture to plan and implement.
- Loosely coupled, easier for the client to make changes without breaking other aspects of the project.
- The client has expressed their interest in adding more weapons and player abilities. Creating new components and adding them to new or existing classes would be simpler than creating new child classes with inheritance.

**Cons**
- May lead to high project complexity when overused.
- Not flexible when two classes need to use the same component but slightly differently.

## Interfaces
![interfaces architecture](https://github.com/user-attachments/assets/78476832-4573-4615-b67b-72c40ca812e2)

**Pros**
- Similar to components, but allows every class that uses it to implement its functions differently.
- Very loosely coupled architecture.

**Cons**
- Team isn’t familiar with this architecture method. Classes such as enemy and player both need a move method, but would be too different for interfaces to be useful.
- Unity doesn't seem to have full support for interfaces [(source)](https://discussions.unity.com/t/code-organization-inheritance-components-based-interfaces-requesting-opinions/569276/5).



# Chosen Architecture

For this project, we chose to design a component-based architecture. The benefits of using components over inheritance or interfaces, including the client's preference for it, influenced our decision.

Below is a UML diagram showing every class and component, as well as their attributes, methods, and relationships.

![architecture](https://github.com/user-attachments/assets/e1da7ee6-9b98-42ba-b610-d567be837f16)

