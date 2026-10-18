---
title: '[ADA] Midterm Test Sample 1'
---

# Elections

Collect the votes of an election by region, count the final result, rank the candidates and correct the votes of a region. The final votes are only recounted on request.

The grades build on each other. For each grade, test the operations extensively and keep the tests of the previous grades.

> `??` in the signatures means you have to decide the parameter mode. It may also be empty.

## Package `Election_Package`

Create a generic package `Election_Package`. It knows neither the candidates nor the regions, so these are its generic parameters:

- `Candidates`: a discrete type, the candidates of the election
- `Regions`: a discrete type, the regions of the country (for example Budapest, Debrecen and so on)

Declare in the public part:

```ada
type Election(count: Integer) is limited private;
```

The discriminant `count` is the number of candidates.

In the private part, `Election` is a record with:

- `Regional_Votes`: a matrix indexed by `Regions` and `Candidates`, the votes of each candidate in each region
- `Final_Votes`: an array indexed by `Candidates`, the votes of each candidate in the whole country. Initially all zero.

For example, the regional votes may look like this:

:::details
| Regions \ Candidates | Rasul | Bill | Jill | Will | Nill |
| -------------------- | ----- | ---- | ---- | ---- | ---- |
| Budapest             | 10    | 20   | 30   | 40   | 50   |
| Pecs                 | 15    | 25   | 35   | 45   | 55   |
| Gyor                 | 20    | 30   | 40   | 50   | 60   |
| Debrecen             | 25    | 35   | 45   | 55   | 65   |
| Szeged               | 30    | 40   | 50   | 60   | 70   |
:::

## Grade 2

```ada
procedure Initialize_Regional_Votes(e: ?? Election);
```

Every element of the regional votes becomes a random number between `0` and `50`.

```ada
procedure Finalize_Votes(e: ?? Election);
```

Counts the final votes: the final votes of every candidate become the sum of the candidate's votes in all regions. For example, if Rasul got 10 votes in each of 5 regions, he has 50 final votes. The count always starts from scratch, so calling it twice gives the same result.

```ada
function Final_Vote_Of_Candidate(e: ?? Election; c: ?? Candidates) return Integer;
```

The final votes of candidate `c`.

```ada
function Regional_Vote_Of_Candidate(e: ?? Election; r: ?? Regions; c: ?? Candidates) return Integer;
```

The votes of candidate `c` in region `r`.

## Grade 3

The operations of this grade work on the final votes.

```ada
function Find_First_Place(e: ?? Election) return Candidates;
```

The candidate with the most final votes. If there are several, the one declared first.

```ada
function Find_Last_Place(e: ?? Election) return Candidates;
```

The candidate with the fewest final votes. If there are several, the one declared first.

```ada
function Find_N_th_Place(e: ?? Election; n: ?? Positive) return Candidates;
```

The candidate in place `n` of the ranking, where place `1` is the first place. A candidate ranks before another one with more final votes, or with the same final votes if declared first. You may assume that `n` is not greater than the number of candidates.

```ada
function Compare_Candidates(e: ?? Election; c1: ?? Candidates; c2: ?? Candidates) return Boolean;
```

`True` if `c1` has more final votes than `c2`, `False` otherwise.

## Grade 4

```ada
function Calculate_Percentage_Of_Candidate(e: ?? Election; c: ?? Candidates) return Float;
```

The percentage of all final votes that candidate `c` got: the final votes of `c` divided by the sum of all final votes, times `100.0`. You may assume that there is at least one vote.

```ada
function Calculate_Regional_Percentage_Of_Candidate(e: ?? Election; r: ?? Regions; c: ?? Candidates) return Float;
```

The same for region `r`: the votes of `c` in `r` divided by all votes in `r`, times `100.0`. You may assume that there is at least one vote in `r`.

```ada
procedure Print(e: ?? Election; regional: ?? Boolean := True);
```

With `regional`, writes one line per region, in the order of declaration, with the votes of every candidate in that region:

```
BUDAPEST: RASUL 10 BILL 20 JILL 30 WILL 40 NILL 50
```

Without `regional`, writes one line per candidate with the final votes:

```
RASUL: 100
```

## Grade 5

Inside the package, create a generic procedure `For_Each` with this generic parameter:

- `Action`: a function that takes an `Integer` and returns an `Integer`

```ada
procedure For_Each(e: ?? Election; r: ?? Regions);
```

Replaces the votes of every candidate in region `r` with the result of `Action` on them. The final votes are not changed: they are out of date until the next `Finalize_Votes`.

## Main unit

```ada
type Candidates is (Rasul, Bill, Jill, Will, Nill);
type Regions is (Budapest, Pecs, Gyor, Debrecen, Szeged);
```

Instantiate the package and play through the following story.

**Grade 2.** Create an election for 5 candidates. Fill in the regional votes and count the final votes. Print the regional and the final votes. Print the final votes of Bill and the votes of Will in Budapest.

**Grade 3.** Print the first place, the last place and the third place, and whether Rasul is ahead of Bill.

**Grade 4.** Print the percentage of Will in the whole country and in Budapest with one decimal.

**Grade 5.** Something went wrong in Budapest, and every candidate there loses 10 votes, but nobody can have fewer than 0. Write the function `My_Action` for this, instantiate `My_For_Each` with it, and apply it to Budapest. Count the final votes again, and print the regional and the final votes.

## Example output

The votes are random, so your numbers will differ. Check your results by hand against the votes you print. A run may look like this:

```
-- Grade 2
BUDAPEST: RASUL 10 BILL 5 JILL 9 WILL 18 NILL 18
PECS: RASUL 20 BILL 38 JILL 1 WILL 42 NILL 5
GYOR: RASUL 16 BILL 9 JILL 15 WILL 1 NILL 49
DEBRECEN: RASUL 12 BILL 6 JILL 44 WILL 30 NILL 38
SZEGED: RASUL 3 BILL 34 JILL 8 WILL 6 NILL 21
RASUL: 61
BILL: 92
JILL: 77
WILL: 97
NILL: 131
Bill: 92
Will in Budapest: 18
-- Grade 3
First place: NILL
Last place: RASUL
Third place: BILL
Rasul ahead of Bill: FALSE
-- Grade 4
Will: 21.2%
Will in Budapest: 30.0%
-- Grade 5
BUDAPEST: RASUL 0 BILL 0 JILL 0 WILL 8 NILL 8
PECS: RASUL 20 BILL 38 JILL 1 WILL 42 NILL 5
GYOR: RASUL 16 BILL 9 JILL 15 WILL 1 NILL 49
DEBRECEN: RASUL 12 BILL 6 JILL 44 WILL 30 NILL 38
SZEGED: RASUL 3 BILL 34 JILL 8 WILL 6 NILL 21
RASUL: 51
BILL: 87
JILL: 68
WILL: 87
NILL: 121
```

## Hints

- `Ada.Numerics.Discrete_Random` can be instantiated with any discrete type, for example a subtype of `Integer`. Declare the generator in the package body and reset it once, in the statement part of the package body:

  ```ada
  package body Election_Package is
     subtype Votes is Integer range 0..50;
     package Votes_Random is new Ada.Numerics.Discrete_Random(Votes);
     seed: Votes_Random.Generator;
     ...
     -- v := Votes_Random.Random(seed);
     ...
  begin
     Votes_Random.Reset(seed);
  end Election_Package;
  ```

- `Ada.Float_Text_IO.Put(x, 0, 1, 0)` prints a `Float` with one decimal.

## Requirements to pass

- The project builds with its `.gpr` file without errors.
- The story prints output in the form of the example, and the numbers are correct for the votes it prints.
- Nothing but the `Election` type and the listed operations is visible outside the package.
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

## Solution

::: code-group

```ada [main.adb]
with Election_Package, Ada.Text_IO, Ada.Float_Text_IO;
use Ada.Text_IO, Ada.Float_Text_IO;

procedure Main is

   type Candidates is (Rasul, Bill, Jill, Will, Nill);
   type Regions is (Budapest, Pecs, Gyor, Debrecen, Szeged);

   package Hungary_Election is new Election_Package(Candidates => Candidates,
                                                    Regions => Regions);
   use Hungary_Election;

   function My_Action(n: Integer) return Integer
   is (Integer'Max(n - 10, 0));

   procedure My_For_Each is new For_Each(Action => My_Action);

   e: Election(5);

begin

   Put_Line("-- Grade 2");
   Initialize_Regional_Votes(e);
   Finalize_Votes(e);
   Print(e);
   Print(e, regional => False);
   Put_Line("Bill:" & Final_Vote_Of_Candidate(e, Bill)'Image);
   Put_Line("Will in Budapest:" & Regional_Vote_Of_Candidate(e, Budapest, Will)'Image);

   Put_Line("-- Grade 3");
   Put_Line("First place: " & Find_First_Place(e)'Image);
   Put_Line("Last place: " & Find_Last_Place(e)'Image);
   Put_Line("Third place: " & Find_N_th_Place(e, 3)'Image);
   Put_Line("Rasul ahead of Bill: " & Compare_Candidates(e, Rasul, Bill)'Image);

   Put_Line("-- Grade 4");
   Put("Will: ");
   Put(Calculate_Percentage_Of_Candidate(e, Will), 0, 1, 0);
   Put_Line("%");
   Put("Will in Budapest: ");
   Put(Calculate_Regional_Percentage_Of_Candidate(e, Budapest, Will), 0, 1, 0);
   Put_Line("%");

   Put_Line("-- Grade 5");
   My_For_Each(e, Budapest);
   Finalize_Votes(e);
   Print(e);
   Print(e, regional => False);

end Main;
```

```ada [election_package.ads]
generic
   type Candidates is (<>);
   type Regions is (<>);
package Election_Package is

   type Election(count: Integer) is limited private;

   -- grade 2
   procedure Initialize_Regional_Votes(e: in out Election);
   procedure Finalize_Votes(e: in out Election);

   function Final_Vote_Of_Candidate(e: Election; c: Candidates) return Integer;
   function Regional_Vote_Of_Candidate(e: Election; r: Regions; c: Candidates) return Integer;

   -- grade 3
   function Find_First_Place(e: Election) return Candidates;
   function Find_Last_Place(e: Election) return Candidates;
   function Find_N_th_Place(e: Election; n: Positive) return Candidates;
   function Compare_Candidates(e: Election; c1, c2: Candidates) return Boolean;

   -- grade 4
   function Calculate_Percentage_Of_Candidate(e: Election; c: Candidates) return Float;
   function Calculate_Regional_Percentage_Of_Candidate(e: Election; r: Regions; c: Candidates) return Float;

   procedure Print(e: Election; regional: Boolean := True);

   -- grade 5
   generic
      with function Action(n: Integer) return Integer;
   procedure For_Each(e: in out Election; r: Regions);

private

   type Regional_Votes is array (Regions, Candidates) of Integer;
   type Final_Votes is array (Candidates) of Integer;

   type Election(count: Integer) is record
      rv: Regional_Votes := (others => (others => 0));
      fv: Final_Votes := (others => 0);
   end record;

end Election_Package;
```

```ada [election_package.adb]
with Ada.Numerics.Discrete_Random, Ada.Text_IO;
use Ada.Text_IO;

package body Election_Package is

   subtype Votes is Integer range 0..50;
   package Votes_Random is new Ada.Numerics.Discrete_Random(Votes);
   seed: Votes_Random.Generator;

   -- grade 2

   procedure Initialize_Regional_Votes(e: in out Election) is
   begin
      for r in Regions loop
         for c in Candidates loop
            e.rv(r, c) := Votes_Random.Random(seed);
         end loop;
      end loop;
   end Initialize_Regional_Votes;

   procedure Finalize_Votes(e: in out Election) is
   begin
      e.fv := (others => 0);
      for r in Regions loop
         for c in Candidates loop
            e.fv(c) := e.fv(c) + e.rv(r, c);
         end loop;
      end loop;
   end Finalize_Votes;

   function Final_Vote_Of_Candidate(e: Election; c: Candidates) return Integer
   is (e.fv(c));

   function Regional_Vote_Of_Candidate(e: Election; r: Regions; c: Candidates) return Integer
   is (e.rv(r, c));

   -- grade 3

   function Find_First_Place(e: Election) return Candidates is
      best: Candidates := Candidates'First;
   begin
      for c in Candidates loop
         if e.fv(c) > e.fv(best) then
            best := c;
         end if;
      end loop;
      return best;
   end Find_First_Place;

   function Find_Last_Place(e: Election) return Candidates is
      worst: Candidates := Candidates'First;
   begin
      for c in Candidates loop
         if e.fv(c) < e.fv(worst) then
            worst := c;
         end if;
      end loop;
      return worst;
   end Find_Last_Place;

   -- c1 ranks before c2: more votes, or the same votes and declared earlier
   function Ranks_Before(e: Election; c1, c2: Candidates) return Boolean
   is (e.fv(c1) > e.fv(c2) or else (e.fv(c1) = e.fv(c2) and then c1 < c2));

   function Find_N_th_Place(e: Election; n: Positive) return Candidates is
   begin
      for c in Candidates loop
         declare
            ahead: Natural := 0;
         begin
            for other in Candidates loop
               if Ranks_Before(e, other, c) then
                  ahead := ahead + 1;
               end if;
            end loop;
            if ahead = n - 1 then
               return c;
            end if;
         end;
      end loop;
      raise Constraint_Error with "no such place";
   end Find_N_th_Place;

   function Compare_Candidates(e: Election; c1, c2: Candidates) return Boolean
   is (e.fv(c1) > e.fv(c2));

   -- grade 4

   function Calculate_Percentage_Of_Candidate(e: Election; c: Candidates) return Float is
      total: Natural := 0;
   begin
      for v of e.fv loop
         total := total + v;
      end loop;
      return Float(e.fv(c)) / Float(total) * 100.0;
   end Calculate_Percentage_Of_Candidate;

   function Calculate_Regional_Percentage_Of_Candidate(e: Election; r: Regions; c: Candidates) return Float is
      total: Natural := 0;
   begin
      for other in Candidates loop
         total := total + e.rv(r, other);
      end loop;
      return Float(e.rv(r, c)) / Float(total) * 100.0;
   end Calculate_Regional_Percentage_Of_Candidate;

   procedure Print(e: Election; regional: Boolean := True) is
   begin
      if regional then
         for r in Regions loop
            Put(r'Image & ":");
            for c in Candidates loop
               Put(" " & c'Image & e.rv(r, c)'Image);
            end loop;
            New_Line;
         end loop;
      else
         for c in Candidates loop
            Put_Line(c'Image & ":" & e.fv(c)'Image);
         end loop;
      end if;
   end Print;

   -- grade 5

   procedure For_Each(e: in out Election; r: Regions) is
   begin
      for c in Candidates loop
         e.rv(r, c) := Action(e.rv(r, c));
      end loop;
   end For_Each;

begin
   Votes_Random.Reset(seed);
end Election_Package;
```

:::
