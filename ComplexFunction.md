## ComplexFunction class methods: 
-----
1. toString – Return a string of the ComplexFunction
2. f – Compute the value of the polynom on a given x – f(x): f 
3. equals – Compare polynom to an object and return true if both equal else false 
4. initFromString - Creating an new object for ComplexFunction from string
5. copy - Creating deep copy of the ComplexFunction object
6. plus - Add to this complex_function a function
7. mul - Multiply to this complex_function a function
8. max - Computes the maximum over this complex_function and a function
9. min - Computes the minimum over this complex_function and a function
10. comp - Wrap this ComplexFunction(cf) with a function(f1) w: this.cf(f1(x))
11. div - Divides to this complex_function the f1 function
12. left - Returns the left side of the complex function - this side should always exists.
13. right - Returns the right side of the complex function - this side might not exists (aka equals null)
14. getOp - The complex_function oparation: plus, mul, div, max, min, comp