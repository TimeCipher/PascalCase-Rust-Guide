#Rust #Tutor/PascalCase

```rust
type Temperature = f32;

fn do_something(curr_temp: Temperature) -> Result<Temperature, String> {
	if curr_temp > 20.0 {
		Ok(30.0)
	} else {
		Err("".into())
	}
}

fn try_it() {
	if let Ok(nw_temp) = do_something(40.0) {
	}
}
```
This code uses `Result<>` to show from the function signature that it is possible for this code to throw an error.
By specifying `Result<Temperature, String>` we show that should this code throw an error it will be a string, otherwise it will be a `Temperature` which we have declared is `f32`.

We can then use `Ok()` in an if statement in the `try_it` function to ensure that the `do_something` function has not thrown an error before continuing our program.