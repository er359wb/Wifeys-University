# Homework of polymorphic (shapes)

Source: one photo of the teacher's screen, sent 2026-12-03 (a Word window, file name
`Homework+of+polymorphic.doc`, "page 2 of 2"). Page 1 was not shown. The photo is not committed.

## Text on the screen (spelling as shown)

Pleas use polymorphic mechanism to calculate the area of a rectangle and a circle.

Requirements:
- Define a base class shape
- Derived a circle class with data members: center and radius
- Derived a rectangle class with data members: two points that do not coincide
- Define virtual function display to output information of different objects.
- Define pure virtual function to calculate the area of shapes.
- Add member functions if necessary
- Write main function to test the definitions.

## Points the sheet leaves open

1. Page 1 of the document was not photographed; whatever it says is not recorded here.
2. The type of "center" and of the "two points" is not given, so a small `Point` class (or two coordinates
   per point) has to be chosen. Using a `Point` class makes `circle` and `rectangle` hold **object members**,
   the same idea as `Date` in the bank assignment.
3. "Two points that do not coincide" does not say whether the rectangle's sides are parallel to the axes, nor
   what to do when the two points are equal. The usual reading is two opposite corners of an axis-aligned
   rectangle, area = |x2 - x1| * |y2 - y1|.
4. The names of the virtual functions other than `display` are not given (`area` is the natural one).
5. "Pure virtual" is the `= 0` form: it makes `shape` an abstract class, so `shape` objects cannot be created.
