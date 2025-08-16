#Rust #Tutor/PascalCase 

In Rust, enums can hold data, have methods, implement traits (interfaces).
We can apply [[Pattern Matching]] to enums, we can also apply it to the contents of enums.

```rust
enum Amount {
	Q1,
	Q2
}

enum Snack {
	Cake(Amount),
	Pizza(u8),
	Jelly(u8),
	IceCream(u8)
}
```
Enums can also contain enums.

# Non-Rust Matching VS Rust Matching
Outside of rust a large amount of logic would be written in order to match each value and potential value of the enum.
```rust
if snack == Snack::Cake {
	let snack_content = Snack::Cake(amount) {
		if snack_content == AMount::Q1 {
			snack_content
		}
	}
}
```
However Rust allows us to more ergonomically match in a way that is more human readable.

```rust
fn enum_match(snack: Snack) {
	match snack {
		Snack::Cake(amount) => {
		
		},
		Snack::Jelly(20) => {
		
		},
		Snack::Jelly(amount) => {
		
		},
		Snack::Pizza(amount) => {
		
		}
	}
}
```
**Unfinished**
