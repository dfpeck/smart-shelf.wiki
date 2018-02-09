# Database Structure
<img src="https://github.com/dfpeck/smart-shelf/blob/master/misc/db.svg" width="512px">

There are four tables in the database: [`Items`](./wiki/Database-Structure#Items), [`ItemTypes`](./wiki/Database-Structure#ItemTypes), [`Mats`](./wiki/Database-Structure#Mats), [`MatTypes`](./wiki/Database-Structure#MatTypes), [`History`](./wiki/Database-Structure#History), and [`EventTypes`](./wiki/Database-Structure#EventTypes).

## Items
A record of all the inventory items that are now or have ever been on some mat in the system. Having only two rows, `Items` is a fairly simple table, with actual details about the item stored in [`History`](.wiki/Database-Structure#History) to prevent data redundancy.

### Columns
- `itemid` (integer, primary key): Unique identifier
- `itemtype` (integer, foreign key -> [`ItemTypes(itemtypeid)`](./wiki/Database-Structure#ItemTypes)): Corresponding `ItemTypes` record

## ItemTypes
These are the types of items that have been placed on mats. For example, if a user places a particular brand of holy hand grenade on a mat, and later places that same brand of holy hand grenade on the same or another mat. The `ItemTypes` record for that brand of holy hand grenade would establish a link between the two items in the database and reduce user data entry for second holy hand grenade.

### Columns
- `itemtypeid` (integer, primary key): Unique identifier
- `itemtypename` (varchar): Human-readable name
- `iscontainer` (boolean): Whether or not this type of item is a container that can be `REDUCED` and `REFILLED`
- `itemtypecomment` (varchar): Optional additional information

## Mats
This table contains little information, and is mainly used to track which mat a [`History`](./wiki/Database-Structures#History) occurred on. Users may optionally supply a comment for the mat, such as "Main office, bottom shelf" or "Use for tools only"

### Columns
- `matid` (integer, primary key): Unique identifier
- `mattype` (varchar, foreign key -> [`MatTypes(mattypeid)`](./wiki/Database-Structure#MatTypes)): Corresponding MatTypes record
- `matcomment` (varchar): Optional additional information

## MatTypes
This table tracks the different types of mats provided.

### Columns
- `mattypeid` (varchar, primary key): Unique identifier; stored as a varchar to allow mat product IDs to be used as keys

## History
A history of the events that have occurred to a particular item, telling where it is, how much it weights, and so forth.

### Columns
- `item` (integer, primary key, foreign key -> [`Items(itemid)`](./wiki/Database-Structure#Items)): The `Items` record related to the event; that is, the item to which this event occurred
- `datetime` (timestamp, primary key): Exact time at which the event occurred
- `mat` (integer, foreign key -> [`Mats(matid)`](./wiki/Database-Structures#Mats)): The mat on which the event occurred
- `eventtype` (integer, foreign key -> [`EventTypes(eventid)`](./wiki/Database-Structure)): What type of event occurred
- `sensors` (array): The change in sensor readings produced by the event
- `x` (real): The x-coordinate of the item after the event
- `y` (real): The y-coordinate of the item after the event

A `mat` (integer, foreign key) column will likely be added to link `History` records to the mat on which they occur.

## EventTypes
The possible types of [`History`](./wiki/Database-Structure/History) events. Although actually used as an enumeration, for flexibility and simplicity `EventTypes` is stored as a table.

### Columns
- `eventtypeid` (integer, primary key): Integer for enumeration.
- `eventtypename` (varchar): Name of the event.

### Rows
The contents of EventTypes are created with the database, and are generally unchanging.

0) `ADDED`: A completely new item is added to the mat.
1) `REMOVED`: An item is removed from the mat.
2) `REPLACED`: An item that was previously `REMOVED` from *any* mat is placed on the mat.
3) `REDUCED`: The weight of a container on the mat reduced.
4) `REFILLED`: The weight of a container on the mat increased.
5) `SLID`: The location of an object on the mat changed without being lifted from the mat.

# SQL Code
The actual SQL code used to create the database can be found in [`db/create_tables.sql`](https://github.com/dfpeck/smart-shelf/blob/master/db/create_tables.sql).