1. var
var is the old way of creating variables in JavaScript.
We can change its value later whenever we want.

Example:
var name = "Prashil";
console.log(name); // Prashil
name = "Rahul";
console.log(name); // Rahul
Here, I first stored "Prashil" in the variable. Later, I changed it to "Rahul".

2. let
let is used when we want to create a variable whose value can change later.
It is more commonly used than var in modern JavaScript.

Example:
let age = 18;
console.log(age); // 18
age = 19;
console.log(age); // 19
Here, I stored my age as 18 and then changed it to 19.
One important thing: We cannot declare the same let variable again in the same scope.

3. const
const is used when we don't want to change the variable's value later.
Once we give it a value, we cannot assign a new value to it.

Example:
const country = "India";
console.log(country); // India
If we try to change its value, JavaScript will show an error.
country = "USA"; // Error
