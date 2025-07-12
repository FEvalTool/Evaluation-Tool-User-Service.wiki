**Table of contents:**

- [Introduction of the repository](#introduction-of-the-repository)
- [High-level design](#high-level-design)
- [Low level design](#low-level-design)

## Introduction of the repository
This repository is the backend side of the Evaluation Tool project, where all the APIs and logics are defined.

## High-level design
In business perspective, one team has 3 types of users in the priority order: developers (dev and qa), team lead and project manager. The higher priority users can evaluate the lower one (team lead can evaluate developers and project manager can evaluate both team lead and developers).

Each type of user will have different criteria to evaluate (For example, developer will have some criteria such as how many tasks and defects he/she complete, does they write code clean and logic), and the criteria will be change over time (1-2 years per change).

There will be a special user, where they can managed criteria design and user management (ADMIN)

In technical perspective, this project has 3 main entities: Users, Criteria, and Evaluations.

## Low level design
Here is the pages for low level design:
- [ERD Design](ERD-Design)