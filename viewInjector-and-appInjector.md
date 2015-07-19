The `@Component` annotation can define a `viewInjector[]` and an `appInjector[]`. At my current understanding, it seems that `viewInjector` is a list of things you want to inject into the constructor for the current component. Really it's like $inject property in a way. It allows you to specify the exact things you want to inject into this class.

Good general article on DI in A2: [Dependency Injection in Angular2](http://blog.thoughtram.io/angular/2015/05/18/dependency-injection-in-angular-2.html) by Pascal Precht

## View Injector

Something like this:

```TypeScript
// Get reference to the service you want to inject
import {TimeService} from '../services/TimeService';

@Component({
  viewInjector: [TimeService],
  selector: 'clock'
})
@View({
  templateUrl: './clock.html'
})
class Clock {
  // Define an argument of type TimeService. Angular Injector will create an instance.
  constructor (timeService: TimeService) {
    expect(timeService instanceof TimeService).toBe(true);
  }
}
```

Another way to write the above constructor (in ES6 rather than TypeScript) would be:

```JavaScript
constructor (@Inject(TimeService) timeService) {
  ...
}
```

Or in vanilla JavaScript:

```JavaScript
// Get access to TimeService somehow
var TimeService = require('../services/TimeService');

// Basic class definition
function Clock (timeService) {
  expect(timeService instanceof TimeService).toBe(true);
}

// Annotate the class
Clock.annotations = [
  new angular.ComponentAnnotation({
    selector: 'clock',
    viewInjector: [TimeService]
  }),
  new angular.ViewAnnotation({
    templateUrl: './clock.html'
  })
];

// Annotate saying that when instantiating, the TimeService needs to be handled by DI
Clock.parameters = [[TimeService]];
```

## App Injector

The `appInjector` property basically is the parent injector of the current component (current understanding). Many people seem to define it on the highest level App component, but may or may not need to define it otherwise. More details to come as I understand this more.