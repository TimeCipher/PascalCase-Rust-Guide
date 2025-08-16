#Rust #Tutor/PascalCase

# Immutable & Mutable References
You cannot have two mutable references for the same variable at once to prevent race conditions and unexpected behaviours. Allowing only 1 variable to change the value at a time until that variable ends.

You can have as many immutable references as you want as they are simply reading the data and cannot cause race conditions.

```rust
let mut car: Car = Car { // this variable, car, owns the Car object
	enginne: "".into()
}

let white_car: &mut Car = &mut car; //take a mutable reference to a Car object from the mutable reference of the car variable and assign it to white_car
white_car.mutate(); //change some value about the car

//as long as we don't mention the white_car variable further then it will end here and the reference no longer exists, allowing for a new variable to have a mutable refernce

//then do the same again for the red car
let red_car: &mut Car = &mut car;
red_car.mutate();

//if we then used the white_car variable down here then the compiler will throw an error that you have created red_car while white_car is still within use
```
# Function Signatures
From a glance you can understand what the function aims to do with the arguments you give it.

`&mut` declares that the passed argument will be changed, and this can cause an error at compilation if the passed argument is not allowed to be mutated.

`&` declares the passed argument is simply borrowed and returned to its original owner after the function finishes.

The lack of a `&` shows that ownership of that variable will move to that function.

## Typescript Example

```typescript
public do_something(person: Person) {}
```
This code shows that the function is public and requires a `Person` object to be passed to the function.

## Rust Example
```rust
fn do_something(&mut person: Person) {}
```
This code shows the function is private, requires a *reference* to a `Person` object and that it will *change* this value or something within this object before returning it.