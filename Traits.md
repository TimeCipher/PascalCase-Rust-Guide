#Rust #Tutor/PascalCase

*This will not mention visibility*

```rust
trait Employed {}
trait Person {
	//what does a person have?
	fn name(&self) -> String; //fn variable(&self) -> type
	fn age(&self) -> u8;
}

struct Joe; //meet Joe, he is a nice guy
impl Employed for Joe {} // lets make Joe employed

impl Person for Joe { //Lets actually make Joe a person!
	// we should also give Joe all the information a Person needs!
	fn name(&self) -> String {
		"Joe".into()
	}
	fn age($self) -> u8 {
		100
	}
}
```
We can create traits and apply them to structs as needed, allowing the struct to be easily expanded and added to.

# Using Traits Within Modules
We can effectively package out traits and structs into a module that will keep all the relevant code for those traits and structs together.
```rust
// Joe moves to a new workplace! We should pack him up into a module so he can go to that new building (a new file)
mod joe {
	trait Employed {}
	trait Person {
		//what does a person have?
		fn name(&self) -> String; //fn variable(&self) -> type
		fn age(&self) -> u8;
	}
	
	struct Joe; //meet Joe, he is a nice guy
	impl Employed for Joe {} // lets make Joe employed
	
	impl Person for Joe { //Lets actually make Joe a person!
		// we should also give Joe all the information a Person needs!
		fn name(&self) -> String {
			"Joe".into()
		}
		fn age($self) -> u8 {
			100
		}
	}
}

// Lets give Joe a promotion, not only is he Employed, but he should also be a Boss

trait Boss {}
impl Boss for joe::Joe{}

```
Its extremely easy to move these modules and continue to expand them.
All the code that is used to make `Joe` should be kept within the `joe module`.