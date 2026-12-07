# Function template task (arrays and C-strings)

Source: one photo of the teacher's screen in Dev-C++ 5.11, sent 2026-12-07 (in class, about 14:50). The
photo is not committed. It is an unsaved editor tab, six lines long.

## Text on the screen (spelling and line breaks as shown)

```
Design a function template to calculate the sum of all the elements
in two arrays;
and overload the template so as to concatenate two
c-string using character array, then write main function to test it.
 (int array,double array, complex array)
```

## Reading of it, and the points it leaves open

1. **"Two arrays"** is not exact. The natural reading is one function that takes two arrays (each with its
   size) and returns one total over all the elements of both. The other reading is a total for each array
   separately.
2. **"Overload the template ... to concatenate two c-string using character array"**: a second function with the
   same name that takes two `char` arrays and joins them. Whether it returns a new array, writes into a
   third array, or modifies the first is not said, and neither is the signature. A non-template function is
   preferred over a template when both fit equally well.
3. **"complex array"** means the `Complex` class from `Complex_Class_.md`. A template that adds elements needs
   `+` (or `+=`) for that type and a way to start the total at zero; the tests the sheet lists are an `int`
   array, a `double` array and a `Complex` array.
4. The sheet does not say how the results are to be printed, so a `Complex` array also needs `<<` or `display()`.
