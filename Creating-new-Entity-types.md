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