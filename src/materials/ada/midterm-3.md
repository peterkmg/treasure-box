---
title: '[ADA] Midterm Test Sample 3'
---

# Generic Filter and Hash Map

Write a generic array filter, then a simple hash map that uses it. Every key has exactly one slot, with no collision handling, and a slot holding `Empty` is free.

The marks build on each other. Elegance and professional use of the language are graded with the same weight as correctness. The identifiers in this sheet are mandatory.

> `??` in the signatures means you have to decide the parameter mode. It may also be empty.

## Mark 2

### Procedure `Filter`

Create a generic procedure `Filter` with these generic parameters:

- `Element`: the type of the elements, any non-limited definite type
- `Index`: the type of the indexes, any discrete type
- `Element_Array`: an unconstrained array type indexed by `Index`, with elements of type `Element`
- `Condition`: a function that takes an `Element` and returns a `Boolean`

```ada
procedure Filter(source: ?? Element_Array; target: ?? Element_Array);
```

For every index of `source`, if `Condition` holds for the element there, the element is copied to the same index of `target`. Where `Condition` does not hold, the element of `target` stays as it was. You may assume that both arrays have the same range.

### Main unit

```ada
type Integer_Array is array (Integer range <>) of Integer;
```

Instantiate `Remove_Negatives` so that it filters out the negative numbers, and use the following arrays, print procedure and test code:

```ada
numbers: Integer_Array := (1, -2, 5, -3, 2);
non_negatives: Integer_Array(numbers'Range) := (others => 0);

procedure Print(a: Integer_Array) is
begin
   for i in a'Range loop
      Put(Integer'Image(a(i)));
      Put(" ");
   end loop;
   New_Line;
end Print;
```

```ada
Put_Line("-- Mark 2");
Print(numbers);
Remove_Negatives(numbers, non_negatives);
Print(non_negatives);
```

## Mark 3

### Package `Hash_Maps`

Create a generic package `Hash_Maps`. It knows neither the keys nor the values, so these are its generic parameters:

- `Key`: any non-limited definite type
- `Value`: any non-limited definite type
- `Hash`: a function that takes a `Key` and returns a `Positive`, the slot of the key in the map
- `Empty`: a `Value` that marks a free slot

Declare in the public part:

```ada
type Hash_Map(capacity: Positive) is limited private;
```

The discriminant `capacity` is the number of slots in the map, so it is also the maximum number of values the map can store.

In the private part, `Hash_Map` is a record with:

- `slots`: an array indexed by `Positive` with exactly `capacity` elements, the value stored at each slot. Initially all `Empty`: the map is empty.

### Operations

```ada
procedure Put(m: ?? Hash_Map; k: ?? Key; v: ?? Value);
```

Stores `v` at the slot `Hash(k)`. If the slot is already taken, that is, it holds anything other than `Empty`, nothing happens and the old value stays. You may assume that `Hash(k)` is between `1` and `capacity`.

```ada
function Size(m: ?? Hash_Map) return Natural;
```

The number of values currently stored in the map.

### Main unit

Instantiate the package with:

- `Key`: a subtype of `Character` limited to the capital letters `'A'..'Z'`
- `Value`: `Integer`
- `Empty`: `-1`
- `Hash`: the character code of the key (`Character'Pos`) minus 64, so `'A'` goes to slot `1` and `'Z'` to slot `26`

Declare a map `scores` with a capacity of `26` and add the following tests:

```ada
Put_Line("-- Mark 3");
Put_Line(Natural'Image(Size(scores)));
Put(scores, 'A', 10); Put_Line(Natural'Image(Size(scores)));
Put(scores, 'M', 6); Put_Line(Natural'Image(Size(scores)));
Put(scores, 'Z', 9); Put_Line(Natural'Image(Size(scores)));
```

## Mark 4

### New generic parameter

- `Reverse_Hash`: a function that takes a `Positive` and returns a `Key`, the inverse of `Hash`: the key that belongs to a slot

### New operations

```ada
function Contains(m: ?? Hash_Map; k: ?? Key) return Boolean;
```

`True` if the slot `Hash(k)` is taken, `False` if it holds `Empty`. Change `Put` so that it uses `Contains`.

```ada
function Find_Key(m: ?? Hash_Map; v: ?? Value) return Key;
```

The key of the first slot, that is, the one with the lowest index, that holds `v`. Use `Reverse_Hash` to turn the slot into a key. If no slot holds `v`, the key of the first slot, `Reverse_Hash(1)`.

`Find_Key` must use `Filter` from mark 2. Without it, this mark is not accepted.

### Main unit

Write `Reverse_Hash` as the inverse of `Hash`: the character with the code of the slot plus 64 (`Character'Val`). Add the following tests:

```ada
Put_Line("-- Mark 4");
Put_Line(Boolean'Image(Contains(scores, 'A')));
Put_Line(Boolean'Image(Contains(scores, 'B')));
Put_Line(Character'Image(Find_Key(scores, 5)));
Put_Line(Character'Image(Find_Key(scores, 9)));
```

## Mark 5

### Iterator

Inside the package, create a generic procedure `For_Each` with this generic parameter:

- `Action`: a procedure with one parameter of type `Value`, which it may change

```ada
procedure For_Each(m: ?? Hash_Map);
```

Calls `Action` on every value stored in the map, so `Action` can change it. Empty slots are not touched: they must stay empty.

### Removing

```ada
procedure Remove(m: ?? Hash_Map; k: ?? Key);
```

Removes the value with the key `k`: the slot `Hash(k)` becomes empty.

### Main unit

Instantiate `Add_Ten_To_All` with an `Action` that adds 10 to the value, and add the following tests:

```ada
Put_Line("-- Mark 5");
Add_Ten_To_All(scores);
Put_Line(Character'Image(Find_Key(scores, 16)));
Put_Line(Character'Image(Find_Key(scores, 19)));
Remove(scores, 'M');
Put_Line(Boolean'Image(Contains(scores, 'M')));
```

## Expected output

Everything up to the mark you are aiming for must match the following.

```
-- Mark 2
 1 -2  5 -3  2
 1  0  5  0  2
-- Mark 3
 0
 1
 2
 3
-- Mark 4
TRUE
FALSE
'A'
'Z'
-- Mark 5
'M'
'Z'
FALSE
```

## Requirements to pass

- The project builds with its `.gpr` file without errors.
- The tests print the expected output up to and including the mark you are aiming for.
- Nothing but the `Hash_Map` type and the listed operations is visible outside the package.
- You can only use the [Ada 2022 Standard](http://ada-auth.org/standards/ada22.html).

## Declaration

Copy the following declaration as a comment to the top of your main unit and fill in your name and Neptun code. A submission without it is not accepted.

```ada
-- Name:
-- Neptun code:
--
-- I declare that this solution is my own work. I did not copy it or any part
-- of it from others, I did not have it written by another person or by a
-- tool, and I did not pass it on to other students or make it public.
-- I understand every line of it and can explain it when asked.
--
-- According to the ELTE Student Regulations (Vol. II, 74/C), presenting the
-- work of another student, or a significant part of it, as one's own is a
-- disciplinary offence. Its most serious consequence can be dismissal from
-- the university.
```

## Submission

Submit a zip archive with all source files (`.ads`, `.adb`) and the project file (`.gpr`).
