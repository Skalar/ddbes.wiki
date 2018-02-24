```javascript
import {Aggregate} from 'ddbes'
import * as commands from './commands'

class MyAggregate extends Aggregate {
  // ...
}

Object.assign(MyAggregate.prototype, commands)

module.exports = MyAggregate
```