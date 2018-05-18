```
import { Entity } from '../entity/entity';
import { Gender} from './Gender';

export class Child extends Entity {
  name: String;
  gender: Gender;
  currentStatus: {
    projectStatus: String;
    socialworker: String;
  };

  age(): number {
     return 11;
  }
}
```