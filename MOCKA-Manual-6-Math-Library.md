# MOCKA Math Library Definitions

## Modules

- [CardinalMath](#cardinalmath)
- [LongCardMath](#longcardmath)
- [IntegerMath](#integermath)
- [LongIntMath](#longintmath)
- [RealMath](#realmath)
- [LongRealMath](#longrealmath)

### Legacy API

- [MathLib](#mathlib)

---

## CardinalMath

```modula-2
DEFINITION MODULE CardinalMath;

(* Math Library for Type CARDINAL *)

FROM SYSTEM IMPORT TSIZE;

(* --------------------------------------------------------------------------
 * Bit width of type CARDINAL
 * ----------------------------------------------------------------------- *)

CONST Bitwidth = TSIZE(CARDINAL) * 8;

(* --------------------------------------------------------------------------
 * Bit index type
 * ----------------------------------------------------------------------- *)

TYPE BitIndex = CARDINAL [0..Bitwidth-1];

(* --------------------------------------------------------------------------
 * Maximum decimal digit count for CARDINAL values
 * ----------------------------------------------------------------------- *)

CONST MaxDecimalDigits = ((Bitwidth * 77) DIV 256) + 1;

(* --------------------------------------------------------------------------
 * Decimal digit range type
 * ----------------------------------------------------------------------- *)

TYPE DigitRange = CARDINAL [0..MaxDecimalDigits];

(* --------------------------------------------------------------------------
 * Functions
 * ----------------------------------------------------------------------- *)

PROCEDURE pow2 ( n : BitIndex ) : CARDINAL;
PROCEDURE log2 ( n : CARDINAL ) : CARDINAL;

PROCEDURE pow10 ( n : DigitRange ) : CARDINAL;
PROCEDURE log10 ( n : CARDINAL ) : CARDINAL;

END CardinalMath.
```

## LongCardMath

```modula-2
DEFINITION MODULE LongCardMath;

(* Math Library for Type LONGCARD *)

FROM SYSTEM IMPORT TSIZE;

(* --------------------------------------------------------------------------
 * Bit width of type LONGCARD
 * ----------------------------------------------------------------------- *)

CONST Bitwidth = TSIZE(LONGCARD) * 8;

(* --------------------------------------------------------------------------
 * Bit index type
 * ----------------------------------------------------------------------- *)

TYPE BitIndex = LONGCARD [0..Bitwidth-1];

(* --------------------------------------------------------------------------
 * Maximum decimal digit count for LONGCARD values
 * ----------------------------------------------------------------------- *)

CONST MaxDecimalDigits = ((Bitwidth * 77) DIV 256) + 1;

(* --------------------------------------------------------------------------
 * Decimal digit range type
 * ----------------------------------------------------------------------- *)

TYPE DigitRange = LONGCARD [0..MaxDecimalDigits];

(* --------------------------------------------------------------------------
 * Functions
 * ----------------------------------------------------------------------- *)

PROCEDURE pow2 ( n : BitIndex ) : LONGCARD;
PROCEDURE log2 ( n : LONGCARD ) : LONGCARD;

PROCEDURE pow10 ( n : DigitRange ) : LONGCARD;
PROCEDURE log10 ( n : LONGCARD ) : LONGCARD;

END LongCardMath.
```

## IntegerMath

```modula-2
DEFINITION MODULE IntegerMath;

(* Integer Math library *)

(* --------------------------------------------------------------------------
 * Euclidean Division
 * ----------------------------------------------------------------------- *)

PROCEDURE ediv ( i, j : INTEGER ) : INTEGER;
PROCEDURE emod ( i, j : INTEGER ) : INTEGER;

(* --------------------------------------------------------------------------
 * Floored Division
 * ----------------------------------------------------------------------- *)

PROCEDURE fdiv ( i, j : INTEGER ) : INTEGER;
PROCEDURE fmod ( i, j : INTEGER ) : INTEGER;

(* --------------------------------------------------------------------------
 * Truncated Division
 * ----------------------------------------------------------------------- *)

PROCEDURE tdiv ( i, j : INTEGER ) : INTEGER;
PROCEDURE tmod ( i, j : INTEGER ) : INTEGER;

END IntegerMath.
```

## LongIntMath

```modula-2
DEFINITION MODULE LongIntMath;

(* Math library for type LONGINT *)

(* --------------------------------------------------------------------------
 * Euclidean Division
 * ----------------------------------------------------------------------- *)

PROCEDURE ediv ( i, j : LONGINT ) : LONGINT;
PROCEDURE emod ( i, j : LONGINT ) : LONGINT;

(* --------------------------------------------------------------------------
 * Floored Division
 * ----------------------------------------------------------------------- *)

PROCEDURE fdiv ( i, j : LONGINT ) : LONGINT;
PROCEDURE fmod ( i, j : LONGINT ) : LONGINT;

(* --------------------------------------------------------------------------
 * Truncated Division
 * ----------------------------------------------------------------------- *)

PROCEDURE tdiv ( i, j : LONGINT ) : LONGINT;
PROCEDURE tmod ( i, j : LONGINT ) : LONGINT;

END LongIntMath.
```

## RealMath

```modula-2
DEFINITION MODULE RealMath;
  
CONST
  e   = 2.7182818284;
  pi  = 3.1415926535;
  tau = 6.2831853071;
  phi = 1.6180339887;

PROCEDURE sqrt ( x : REAL ) : REAL;
(* calculates the square root of 'x' *)
   
PROCEDURE exp ( x : REAL ) : REAL;
(* calculates 'e' to the power of 'x', 'e' Euler's number *)

PROCEDURE ln ( x : REAL ) : REAL;
(* calculates natural logarithm of 'x' *)

PROCEDURE pow10 ( x : REAL ) : REAL;
(* calculates 10 to the power of 'x' *)

PROCEDURE log10 ( x : REAL ) : REAL;
(* calculates base-10 logarithm of 'x' *)

PROCEDURE sin ( x : REAL ) : REAL;
(* calculates sine of 'x' *)

PROCEDURE cos ( x : REAL ) : REAL;
(* calculates cosine of 'x' *)

PROCEDURE tan ( x : REAL ) : REAL;
(* calculates tangent of 'x' *)

PROCEDURE cot ( x : REAL ) : REAL;
(* calculates cotangent of 'x' *)

PROCEDURE arcsin ( x : REAL ) : REAL;
(* calculates arc sine of 'x' *)

PROCEDURE arccos ( x : REAL ) : REAL;
(* calculates arc cosine of 'x' *)

PROCEDURE arctan ( x : REAL ) : REAL;
(* calculates arc tangent of 'x' *)

PROCEDURE arctan2 ( y, x : REAL ) : REAL;
(* calculates 4-quadrant arc tangent of 'y/x' *)
  
END RealMath.
```

## LongRealMath

```modula-2
DEFINITION MODULE LongRealMath;
  
CONST
  e   = 2.7182818284590452353;
  pi  = 3.1415926535897932384;
  tau = 6.2831853071795864769;
  phi = 1.6180339887498948482;

PROCEDURE sqrt ( x : LONGREAL ) : LONGREAL;
(* calculates the square root of 'x' *)
   
PROCEDURE exp ( x : LONGREAL ) : LONGREAL;
(* calculates 'e' to the power of 'x', 'e' Euler's number *)

PROCEDURE ln ( x : LONGREAL ) : LONGREAL;
(* calculates natural logarithm of 'x' *)

PROCEDURE pow10 ( x : LONGREAL ) : LONGREAL;
(* calculates 10 to the power of 'x' *)

PROCEDURE log10 ( x : LONGREAL ) : LONGREAL;
(* calculates base-10 logarithm of 'x' *)

PROCEDURE sin ( x : LONGREAL ) : LONGREAL;
(* calculates sine of 'x' *)

PROCEDURE cos ( x : LONGREAL ) : LONGREAL;
(* calculates cosine of 'x' *)

PROCEDURE tan ( x : LONGREAL ) : LONGREAL;
(* calculates tangent of 'x' *)

PROCEDURE cot ( x : LONGREAL ) : LONGREAL;
(* calculates cotangent of 'x' *)

PROCEDURE arcsin ( x : LONGREAL ) : LONGREAL;
(* calculates arc sine of 'x' *)

PROCEDURE arccos ( x : LONGREAL ) : LONGREAL;
(* calculates arc cosine of 'x' *)

PROCEDURE arctan ( x : LONGREAL ) : LONGREAL;
(* calculates arc tangent of 'x' *)

PROCEDURE arctan2 ( y, x : LONGREAL ) : LONGREAL;
(* calculates 4-quadrant arc tangent of 'y/x' *)
  
END LongRealMath.
```

# Legacy API

## MathLib

```modula-2
DEFINITION MODULE MathLib;
  
   PROCEDURE sqrt (x : REAL) : REAL;
      (* calculates the square root of 'x' *)
   
   PROCEDURE sqrtL (x : LONGREAL) : LONGREAL;
      (* calculates the square root of 'x' *)
   
   PROCEDURE exp (x : REAL) : REAL;
      (* calculates 'e' to the power of 'x', 'e' Euler's number *)
  
   PROCEDURE expL (x : LONGREAL) : LONGREAL;
      (* calculates 'e' to the power of 'x', 'e' Euler's number *)

   PROCEDURE ln (x : REAL) : REAL;
      (* calculates natural logarithm of 'x' *)

   PROCEDURE lnL (x : LONGREAL) : LONGREAL;
      (* calculates natural logarithm of 'x' *)

   PROCEDURE sin (x : REAL) : REAL;
      (* calculates sine of 'x' *)

   PROCEDURE sinL (x : LONGREAL) : LONGREAL;
      (* calculates sine of 'x' *)

   PROCEDURE cos (x : REAL) : REAL;
      (* calculates cosine of 'x' *)

   PROCEDURE cosL (x : LONGREAL) : LONGREAL;
      (* calculates cosine of 'x' *)
  
   PROCEDURE arctan (x : REAL) : REAL;
      (* calculates arc tangent of 'x' *)
  
   PROCEDURE arctanL (x : LONGREAL) : LONGREAL;
      (* calculates arc tangent of 'x' *)

   PROCEDURE real (x : INTEGER) : REAL;
      (* converts 'x' to type 'REAL' *)

   PROCEDURE realL (x : INTEGER) : LONGREAL;
      (* converts 'x' to type 'LONGREAL' *)

   PROCEDURE entier (x : REAL) : INTEGER;
      (* calculates the largest integer <= 'x' *)

   PROCEDURE entierL (x : LONGREAL) : INTEGER;
      (* calculates the largest long integer <= 'x' *)
  
END MathLib.
```


---

[« Chapter 5 : IO Library](/trijezdci/MOCKA/wiki/MOCKA-Manual-5-IO-Library) | [Table of Contents](/trijezdci/MOCKA/wiki) | [Chapter 7 : Utilities »](/trijezdci/MOCKA/wiki/MOCKA-Manual-7-Utilities)
