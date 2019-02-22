## Entity Types
 
The **entity types** around which the data is organized in Gro are:

* items --  _what_ the data is about  (e.g. Rice, Sugar, Rainfall, etc.)
* metrics  -- _how_ the data is measured  (e.g. Production, Precipitation, etc.)
* regions -- _where_ the data is from/about (e.g. a country, a weather station, a city etc.)
* frequencies -- e.g. daily, weekly etc. 
* sources -- the organization or sub-organization that generates the data
* units -- the units in which the data is presented.

## Entities

Each specific entity will have an id, a name, and various properties.   For example, "Soybeans" is a specific item with `id = 270` and `name = Soybeans`. Names and ids and names are unique within a particular entity type, i.e. there's only one item called Soybeans, and there's no other item with id = 270.

[See FAQs for help on finding entities by name or by id.](https://github.com/gro-intelligence/api-client/wiki/FAQ#q-how-do-i-figure-out-what-an-id-refers-to)

## Entity Relationships

Items, metrics and regions have a property called `contains`, which is an array of the other entities that it contains, or that belong to it. For example, the item "Cereals" _contains_ the entities "Wheat", "Corn", etc.

[See FAQs for navigation of relationships between entities.](https://github.com/gro-intelligence/api-client/wiki/FAQ#q-is-it-possible-to-find-out-how-entities-are-related-to-each-other-like-missouri-is-a-province-of-the-us-buenos-aires-belongs-to-argentina-corn-is-a-cereal-etc)