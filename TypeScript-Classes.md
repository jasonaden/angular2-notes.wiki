TypeScript classes seem to be pretty straight-forward. Very similar to ES6 classes. But there are a few key points:

* Same as ES6, class members are marked `static`.
* All members are public by default.
* Members can be marked as `private`. This is enforced at the compiler level, not in the output JavaScript source.
* Constructor arguments can be put straight onto the instance by explicitly marking them as `public`.

Some examples:

```TypeScript
class Car {
	constructor (public make: string, public model: string, topSpeed: number) {
		this.topSpeed = topSpeed;
	}
	private topSpeed: number;
	public currentSpeed: number = 0;
	
	accelerate (mph: number): void {
		var targetSpeed: number = this.currentSpeed + mph;
		if (targetSpeed > this.topSpeed) {
			targetSpeed = this.topSpeed;
		}
		this.currentSpeed = targetSpeed;
	}
}

var car = new Car("Toyota", "Camry", 135);

car.currentSpeed; // 0
car.accelerate(20);
car.currentSpeed; // 20

car.accelerate(150);
car.currentSpeed; // 135

// Compiler errors:
car.topSpeed = 150; // Cannot set private
car.topSpeed; // Cannot read private
```