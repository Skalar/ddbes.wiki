You can decorate your command functions by using **aggregateCommand()**

```javascript
import {aggregateCommand} from 'ddbes'

async function addItem(name) {
  // ...
  await this.commit({type: 'ItemAdded', name})
}

export default aggregateCommand(myCommand, {retry: true})
```
