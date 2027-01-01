# Suez Canal Navigation Management System — Database Design

> **This is a university course project.** It is a conceptual database design exercise for a
> Database Systems course. It is **not** official work for the Suez Canal Authority, was not
> commissioned or endorsed by it, and is not affiliated with it in any way. The Suez Canal
> Authority name appears only as the real-world domain chosen to model.

**Course:** Database Systems Design - course project
**Supervisor:** Dr. Ahmed Fathalla
**Team:** Abeer Ahmed, Eman Ebrahiem, Mariam Abdalluh, Mariem Mohammed, [Rahma Essam](https://github.com/rahmaessam22), [Shrouq Ramadan](https://github.com/shrouq406)

---

## What the project is

A navigation management system for the Suez Canal, modelled from scratch: an ER diagram for the
operational, logistics and administrative side of canal transit, mapped into a relational schema
with explicit integrity constraints.

**The problem.** Transit traffic is dense and bidirectional (northbound and southbound convoys run
daily), and every vessel has to be matched to pilots, tugboat escorts and a berth according to its
size and safety requirements. Handled manually across disconnected records, that scheduling
produces delays, duplicated data and errors.

**The proposed solution.** One centralised relational database covering owners, vessels, crew,
voyages, permits, convoys, cargo and customers, with:

- automated transit permits, fee handling and per-convoy vessel tracking,
- each voyage linked to its assigned pilots and escort tugboats,
- integrity rules enforced by the schema rather than by people.

## Domain model at a glance

| Group | Entities |
| --- | --- |
| Fleet and crew | `OWNER_COMPANY`, `SHIP`, `CREW`, `PILOT`, `TUGBOAT` |
| Navigation and ports | `VOYAGE`, `ROUTE`, `CONVOY`, `TRANSIT_PERMIT`, `PORT`, `BERTH` |
| Commercial | `CARGO`, `CUSTOMER` |

## Modelling decisions

### Weak entity: `BERTH`

A berth has no identity of its own — "berth 3" only means something inside a specific port. `BERTH`
is drawn as a weak entity (double rectangle) and reaches its owner `PORT` through the identifying
relationship `CONTAINS` (double diamond). It carries a partial key, `BerthID`, and no separate
primary key of its own.

### Multivalued attributes: phone numbers

Every party in the system can hold more than one phone number, so `Phone` is modelled as a
multivalued attribute (double oval) rather than a single column. The mapping keeps that shape:
four separate tables, `OWNER_PHONE`, `CREW_PHONE`, `PILOT_PHONE` and `CUSTOMER_PHONE`, each keyed by
the owner's ID plus the phone number itself.

### Relationship attributes

Two many-to-many relationships carry facts that belong to the relationship, not to either entity:

- `GUIDED_BY` (transit permit ↔ pilot) carries `Boarding_Time` and `Sector`.
- `ESCORTED_BY` (transit permit ↔ tugboat) carries `Position` — bow or stern.

Both become associative tables with the relationship attributes as ordinary columns, which is the
only way to record them without losing the pairing.

### Composite and derived attributes

`Name` on `CREW` and `PILOT`, and `Address`/`Location` on `CUSTOMER`, `PORT`, `OWNER_COMPANY` and
`CREW`, are composite and are flattened into their parts (`First_Name` + `Last_Name`,
`Street` + `City` + `Country`, `Latitude` + `Longitude`). `Convoy.Total_Ships` is derived (dashed
oval): it is computed from the permits that join a convoy rather than stored.

### From ER model to 19 tables

The mapping follows the standard rules, applied consistently:

| ER element | Becomes | Constraint |
| --- | --- | --- |
| Strong entity | A relation with its own PK | PK is `NOT NULL` (entity integrity) |
| Attribute | One column, one domain | Domain constraint, e.g. `Tonnage > 0` |
| Composite attribute | Flattened into simple columns | Each component its own column |
| Multivalued attribute | A separate table | Composite PK = owner FK + the attribute |
| Weak entity | A dependent table | Composite PK = owner FK + partial key |
| 1:1 relationship | FK on one side | FK plus `UNIQUE`, so no second permit per voyage |
| 1:N relationship | FK on the N side | PK of the 1 side copied as FK |
| M:N relationship | An associative table | Composite PK (FK1 + FK2) + relationship attributes |

That gives 13 entity tables, 4 multivalued-attribute tables and 2 associative tables — 19 in total:

`OWNER_COMPANY`, `OWNER_PHONE`, `SHIP`, `CREW`, `CREW_PHONE`, `PILOT`, `PILOT_PHONE`, `TUGBOAT`,
`PORT`, `BERTH`, `VOYAGE`, `ROUTE`, `CONVOY`, `TRANSIT_PERMIT`, `PERMIT_PILOT`, `PERMIT_TUG`,
`CARGO`, `CUSTOMER`, `CUSTOMER_PHONE`.

Candidate keys were identified for the three entities that have a natural one — `IMO_Number` for
`SHIP`, `LicenseNumber` for `CREW`, `Email` for `OWNER_COMPANY` — and kept as `UNIQUE` constraints
while the surrogate keys `ShipID`, `CrewID` and `OwnerID` serve as primary keys.

Two relationship choices are worth calling out:

- **One permit per voyage.** A voyage needs exactly one transit permit, so the foreign key lives in
  `TRANSIT_PERMIT` as `VoyageID FK UNIQUE NOT NULL`. The `UNIQUE` is what makes it one-to-one; without
  it the schema would silently allow two permits for the same voyage.
- **Pilot and tugboat assignments hang off the permit, not the voyage**, because the boarding time,
  sector and bow/stern position are facts about a specific transit authorisation.

### Referential integrity: RESTRICT or CASCADE, and why

All 17 foreign keys propagate on update (`ON UPDATE CASCADE`), since identifiers can change and the
change should follow. Deletion is decided per relationship:

**`ON DELETE RESTRICT`** where the child row is an operational record that must not disappear with
its parent — a company that still owns ships, a ship that still has voyages or crew, a route still in
use, a convoy that still has permits, a customer that still has cargo, a pilot already assigned, a
tugboat on an active permit. Deleting the parent is refused until the dependent records are dealt
with deliberately.

**`ON DELETE CASCADE`** where the child has no meaning without the parent — a permit when its voyage
is cancelled, the berths of a port that is removed, the cargo records of a cancelled voyage, pilot
and tug assignments of a deleted permit, and every phone number row when its owner is deleted.

## Slides

The full deck, one image per slide.

| | |
| --- | --- |
| ![Title](images/01-title.png) | ![System overview](images/03-system-overview.png) |
| **01 — Title** | **03 — System overview: challenges and solution** |
| ![Entities: fleet and crew](images/05-entities-fleet-and-crew.png) | ![Master ERD](images/11-master-erd-diagram.png) |
| **05 — Entities and attributes: fleet and crew** | **11 — Master ERD** |
| ![Business rules](images/09-business-rules.png) | ![Full relational schema](images/19-full-relational-schema.png) |
| **09 — Business rules** | **19 — Full relational schema and integrity map** |

All 21 slides:

1. [Title](images/01-title.png)
2. [Introduction](images/02-introduction.png)
3. [System overview: challenges and solution](images/03-system-overview.png)
4. [Entities and attributes](images/04-entities-and-attributes.png)
5. [Entities: fleet and crew](images/05-entities-fleet-and-crew.png)
6. [Entities: navigation and ports](images/06-entities-navigation-and-ports.png)
7. [Entities: commercial](images/07-entities-commercial.png)
8. [System relationships and business rules](images/08-relationships-and-business-rules.png)
9. [Business rules](images/09-business-rules.png)
10. [Master ERD design](images/10-master-erd.png)
11. [Master ERD diagram](images/11-master-erd-diagram.png)
12. [Relational schema mapping and integrity constraints](images/12-relational-schema-mapping.png)
13. [Mapping and integrity rules framework](images/13-mapping-rules-framework.png)
14. [Strong entities: fleet and crew](images/14-strong-entities-fleet-and-crew.png)
15. [Strong entities: navigation, ports and commercial](images/15-strong-entities-navigation-ports-commercial.png)
16. [Weak entity and multivalued attributes](images/16-weak-entity-and-multivalued-attributes.png)
17. [Mapping 1:1 and 1:N relationships](images/17-mapping-one-to-one-and-one-to-many.png)
18. [Mapping M:N relationships](images/18-mapping-many-to-many.png)
19. [Full relational schema and referential integrity map](images/19-full-relational-schema.png)
20. [Referential integrity actions (1/2)](images/20-referential-integrity-actions-1.png)
21. [Referential integrity actions (2/2)](images/21-referential-integrity-actions-2.png)

## About the SQL

There is no `schema.sql` in this repository, and that is deliberate: the deck presents the design in
ER and relational-diagram form only. It contains no `CREATE TABLE` statements, so nothing was
extracted or reconstructed. The constraint decisions are recorded in the tables above and on slides
13 and 17–21.

## Repository layout

```
.
├── README.md
└── images/          21 slide images, numbered in deck order
```
