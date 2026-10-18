---
title: '[ADA] Midterm Test Sample 2'
---

# Store Management System

A store keeps the prices and stock of its food and sells it to customers. How a customer pays is up to the user of the package, and a failed purchase changes nothing.

> `??` in the signatures means you have to decide the parameter mode. It may also be empty.

## Package `Shopping`

Create a generic package `Shopping`. It knows neither the food nor the customers, so these are its generic parameters:

- `TFood`: a discrete type
- `TCustomer`: any non-limited definite type

Declare in the public part:

```ada
type Store is private;
type TStockArray is array (TFood range <>) of Natural;
```

`TStockArray` is unconstrained, so a delivery may cover only some of the food.

In the private part, `Store` is a record with:

- `prices`: an array indexed by `TFood` (type `TPriceArray`), the price of one piece of each food. Initially all `0.0`.
- `instock`: a `TStockArray` that covers every value of `TFood`, the number of pieces in stock of each food. Initially all zero.

### The store

```ada
procedure Set_Price(s: ?? Store; food: ?? TFood; price: ?? Float);
```

The price of one piece of `food` becomes `price`.

```ada
procedure Set_In_Stocks(s: ?? Store; stocks: ?? TStockArray);
```

For every food in the range of `stocks`, its stock becomes the number given in `stocks`. Food outside the range of `stocks` keeps its stock.

```ada
procedure Print(s: ?? Store);
```

Writes one line per food, in the order of declaration, with its stock and its price with two decimals, in this form:

```
APPLE: 40 in stock, 10.15 each
```

### Buying

Inside the package, create a generic procedure `Buy_Food` with these generic parameters:

- `Has_Enough_Money`: a function that takes a `TCustomer` and a `Float` payment and returns whether the customer can pay it
- `Deduct_Money`: a procedure that takes a `TCustomer` and a `Float` payment and takes the payment from the customer

```ada
procedure Buy_Food(s: ?? Store; customer: ?? TCustomer; food: ?? TFood; amount: ?? Positive);
```

The customer wants to buy `amount` pieces of `food`. The payment is the price of one piece times `amount`. The checks are done in this order:

1. If the store has fewer than `amount` pieces of `food` in stock, it writes `We don't have enough BANANA` (with the name of the food) and nothing else happens.
2. Otherwise, if the customer does not have enough money for the payment (`Has_Enough_Money`), it writes `Payment declined` and nothing else happens.
3. Otherwise `amount` pieces are taken from the stock, the payment is taken from the customer (`Deduct_Money`), and it writes `Sold 5 CHERRY` (with the amount and the name of the food).

## Main unit

```ada
type TFood is (Apple, Banana, Cherry, Durian, Epicorn);

type TCustomer is record
   money: Float;
end record;
```

Write `Has_Enough_Money` and `Deduct_Money` for this customer, instantiate the package and `Buy_Food`, and play through the following story.

**The store.** Create a store. A delivery brings 40 pieces of every food, then a second delivery sets the stock of Banana to 10, of Cherry to 20 and of Durian to 30, without touching the others. Set the prices: Apple `10.15`, Banana `5.21`, Cherry `1.12`, Durian `0.69` and Epicorn `15.3`. Print the store.

**Shopping.** A customer comes in with `420.0` money. They buy 5 Cherries, then try to buy 11 Bananas and 40 Epicorns. Print the store and the money the customer has left with two decimals.

## Expected output

```
-- The store
APPLE: 40 in stock, 10.15 each
BANANA: 10 in stock, 5.21 each
CHERRY: 20 in stock, 1.12 each
DURIAN: 30 in stock, 0.69 each
EPICORN: 40 in stock, 15.30 each
-- Shopping
Sold 5 CHERRY
We don't have enough BANANA
Payment declined
APPLE: 40 in stock, 10.15 each
BANANA: 10 in stock, 5.21 each
CHERRY: 15 in stock, 1.12 each
DURIAN: 30 in stock, 0.69 each
EPICORN: 40 in stock, 15.30 each
Money left: 414.40
```

## Hints

- `Ada.Float_Text_IO.Put(x, 0, 2, 0)` prints a `Float` with two decimals.
- `n'Image` of a `Natural` starts with a space where the sign would be.

## Requirements to pass

- The project builds with its `.gpr` file without errors.
- The story prints the expected output.
- Nothing but the `Store` and `TStockArray` types and the listed operations is visible outside the package.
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
with Shopping, Ada.Text_IO, Ada.Float_Text_IO;
use Ada.Text_IO, Ada.Float_Text_IO;

procedure Main is

   type TFood is (Apple, Banana, Cherry, Durian, Epicorn);

   type TCustomer is record
      money: Float;
   end record;

   function Has_Enough_Money(c: TCustomer; payment: Float) return Boolean
   is (c.money >= payment);

   procedure Deduct_Money(c: in out TCustomer; payment: Float) is
   begin
      c.money := c.money - payment;
   end Deduct_Money;

   package My_Shopping is new Shopping(TFood, TCustomer);
   use My_Shopping;

   procedure My_Buy_Food is new Buy_Food(Has_Enough_Money, Deduct_Money);

   my_store: Store;
   customer: TCustomer := (money => 420.0);

begin

   Put_Line("-- The store");
   Set_In_Stocks(my_store, (TFood => 40));
   Set_In_Stocks(my_store, TStockArray'(Banana => 10, Cherry => 20, Durian => 30));
   Set_Price(my_store, Apple, 10.15);
   Set_Price(my_store, Banana, 5.21);
   Set_Price(my_store, Cherry, 1.12);
   Set_Price(my_store, Durian, 0.69);
   Set_Price(my_store, Epicorn, 15.3);
   Print(my_store);

   Put_Line("-- Shopping");
   My_Buy_Food(my_store, customer, Cherry, 5);
   My_Buy_Food(my_store, customer, Banana, 11);
   My_Buy_Food(my_store, customer, Epicorn, 40);
   Print(my_store);
   Put("Money left: ");
   Put(customer.money, 0, 2, 0);
   New_Line;

end Main;
```

```ada [shopping.ads]
generic
   type TFood is (<>);
   type TCustomer is private;
package Shopping is

   type Store is private;

   type TStockArray is array (TFood range <>) of Natural;

   procedure Set_Price(s: in out Store; food: TFood; price: Float);
   procedure Set_In_Stocks(s: in out Store; stocks: TStockArray);

   procedure Print(s: Store);

   generic
      with function Has_Enough_Money(customer: TCustomer; payment: Float) return Boolean;
      with procedure Deduct_Money(customer: in out TCustomer; payment: Float);
   procedure Buy_Food(s: in out Store; customer: in out TCustomer; food: TFood; amount: Positive);

private

   type TPriceArray is array (TFood) of Float;

   type Store is record
      prices: TPriceArray := (others => 0.0);
      instock: TStockArray(TFood) := (others => 0);
   end record;

end Shopping;
```

```ada [shopping.adb]
with Ada.Text_IO, Ada.Float_Text_IO;
use Ada.Text_IO, Ada.Float_Text_IO;

package body Shopping is

   procedure Set_Price(s: in out Store; food: TFood; price: Float) is
   begin
      s.prices(food) := price;
   end Set_Price;

   procedure Set_In_Stocks(s: in out Store; stocks: TStockArray) is
   begin
      for i in stocks'Range loop
         s.instock(i) := stocks(i);
      end loop;
   end Set_In_Stocks;

   procedure Print(s: Store) is
   begin
      for i in TFood loop
         Put(i'Image & ":" & s.instock(i)'Image & " in stock, ");
         Put(s.prices(i), 0, 2, 0);
         Put_Line(" each");
      end loop;
   end Print;

   procedure Buy_Food(s: in out Store; customer: in out TCustomer; food: TFood; amount: Positive) is
      payment: constant Float := s.prices(food) * Float(amount);
   begin
      if s.instock(food) < amount then
         Put_Line("We don't have enough " & food'Image);
      elsif not Has_Enough_Money(customer, payment) then
         Put_Line("Payment declined");
      else
         s.instock(food) := s.instock(food) - amount;
         Deduct_Money(customer, payment);
         Put_Line("Sold" & amount'Image & " " & food'Image);
      end if;
   end Buy_Food;

end Shopping;
```

:::
