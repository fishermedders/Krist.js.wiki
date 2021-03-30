## Example 1, Get the amount of money in the address kqxhx5yn9v
```
let test = async function () {
  const bal = await krist.Address.getBalance("kqxhx5yn9v") // Get the amount of krist of the address kqxhx5yn9v and save it in the "bal" constant
  console.log(bal) // log the "bal" constant to the console to check the amount of the constant
}
test() // Call the function
```