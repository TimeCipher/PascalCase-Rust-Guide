#Rust #Tutor/PascalCase

# Option
`Null` and `NullPointers` do not exist in rust and instead we have an `Option<>` which returns either `None` or `Some`

In order to be more expressive in the function signature we can use an `Option<>` to show the possibility of `None` being returned, or the type declared between the `<>` being returned.

```rust
type Temperature = f32; 

fn will_rain() -> Option<Temperature> {
	Some(200.0)
}
```

# Match Cases
In rust `match case` is exhaustive, meaning it wants an outcome for every eventuality of that statement.

```rust
match will_rain() {
	Some(30.0) => {
	
	},
	Some(25.0) => {
	
	},
}
```
This will throw an error as `will_rain()` has the potential to return something that is not checked for in this statement. To correct this we can either define every possible outcome regardless of if we need it, or every outcome we need to define and include a catch all statement for the rest.

```rust
match will_rain() {
	Some(30.0) => {
	
	},
	Some(25.0) => {
	
	},
	_ => panic!()
}
```
This code will instead only check against `30.0` or `25.0` and all other values will cause the program to `panic!` 