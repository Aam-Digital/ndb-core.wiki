"Entities" are the objects around which our whole system is built. There may for example be User, Child or School classes representing the types of objects the users can view interact with. To extend the system with types, you can create a new module and extend the existing base of the Entity system.

The `EntityModule` specifies the base class and generic functionalities and specific entity types can extend upon it. For an example, have a look at the [UserModule](https://github.com/NGO-DB/ndb-core/tree/master/src/app/user) defining the `User` class that extends `Entity`.



## The `Entity` class
`Entity` and any class extending it are only plain TypeScript classes defining the attributes (and possibly some "business logic" methods). 

The classes should never contain code for saving/deleting or other database related code because we are keeping this separate in an EntityMapper class (see [Data Mapper Pattern](https://en.wikipedia.org/wiki/Data_mapper_pattern)).

To keep them easy to understand and extend the Entity (sub-)classes also shouldn't depend on other components or services - Entity classes are not by themselves part of the Angular system and do not have dependency injection!



## Other components to be implemented for a new sub-type
The following components are related to display an Entity sub-type and currently implemented for each new sub-type as Angular components:
* `EntityService`: (optional?) provides methods to get the Entity's objects from the database
* `EntityDetailsComponent`: displays all attributes of one of the Entity's objects to the user
* `EntityListComponent`: displays a list of all the Entity's objects
* `EntityBlockComponent`: displays a small, inline representation of one of the Entity's objects for use in other components



## Example: Creating a new Entity sub-type

```
import { Entity } from '../entity/entity';
import { Gender} from './Gender';

export class Child extends Entity {
  ENTITY_TYPE = 'Child'; // required to preserve type names after minification of code

  name: String;
  gender: Gender;
  currentStatus: {
    projectStatus: String;
    socialworker: String;
  };

  age(): number {
     return 11;
  }

  // Override this to define a human-readable, textual summary of the instance
  toString(): string {
    return this.name + ' (' + this.age() + ')';
  }
}
```