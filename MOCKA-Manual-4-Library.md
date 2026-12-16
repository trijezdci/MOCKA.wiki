# MOCKA Standard Library Definitions

## Modules

- [Arguments](#arguments)
- [BasicIO](#basicio)
- [ByteIO](#byteio)
- [CardinalMath](#cardinalmath)
- [Clock](#clock)
- [Curses](#curses)
- [ErrNumbers](#errnumbers)
- [InOut](#inout)
- [IntegerMath](#integermath)
- [LongCardMath](#longcardmath)
- [LongIntMath](#longintmath)
- [MathLib](#mathlib)
- [MemPools](#mempools)
- [NumConv](#numconv)
- [Process](#process)
- [RealConv](#realconv)
- [Signals](#signals)
- [Sockets](#sockets)
- [Storage](#storage)
- [Strings](#strings)
- [SysLib.bsd](#syslib.bsd)
- [SysLib.darwin](#syslib.darwin)
- [SysLib.linux](#syslib.linux)
- [TclTk](#tcltk)
- [TextIO](#textio)
- [Threads](#threads)
- [libc](#libc)

---

## Arguments

```modula-2
FOREIGN DEFINITION MODULE Arguments;

   TYPE ArgTable =
      POINTER TO ARRAY [0..999] OF
      POINTER TO ARRAY [0..999] OF CHAR;

   PROCEDURE GetArgs (VAR argc: SHORTCARD; VAR argv: ArgTable);
      (* GetArgs provides access to arguments of the shell command that *)
      (* invoked the current program. After a call GetArgs (argc, argv) *)
      (* argc is the number of arguments and argv^[i] is a pointer to *)
      (* the i-th argument *)
      (* (i in [0 .. argc-1]; argv^[0] is the command name). *)

   PROCEDURE GetEnv (VAR env: ArgTable);
      (* GetEnv provides access to Unix environment variables. *)
      (* After a call GetEnv(env) env^[i] is a pointer to the i-th *)
      (* variable definition (which is a string of the form name=val) *)
      (* (i in [0 .. n] , where env^[n] is the first entry = NIL *)

END Arguments.

```

## BasicIO

```modula-2
DEFINITION MODULE BasicIO;

   FROM SYSTEM IMPORT ADDRESS;

   TYPE File = INTEGER;

   PROCEDURE OpenInput (VAR file : File; VAR name : ARRAY OF CHAR);
   (* Open file 'file' for input. Use External name 'name' *)

   PROCEDURE OpenOutput (VAR file : File; VAR name : ARRAY OF CHAR);
   (* Open file 'file' for input. Use External name 'name' *)

   PROCEDURE Close (file: File);
   (* Close file 'file' *)
   
   PROCEDURE Erase (VAR name : ARRAY OF CHAR;
                    VAR ok   : BOOLEAN);
   (* erase file with external name 'name' *)

   PROCEDURE Read (file : File; x : ADDRESS; n : INTEGER; VAR read : INTEGER);
   (* Read n bytes from file 'file' into area starting at address 'x' *)
   (* On exit 'read' denotes the number of bytes actually read *)

   PROCEDURE Write (file : File; x : ADDRESS; n : INTEGER);
   (* Write 'n' bytes of area starting at address 'x' to file 'file' *)

   PROCEDURE Accessible (VAR name       : ARRAY OF CHAR;
                             ForWriting : BOOLEAN) : BOOLEAN;
   (* Return true if the file with external name 'name' is accessible for
      reading (ForWriting = FALSE) resp. for writing (ForWriting = TRUE).
    *)

   VAR DONE : BOOLEAN;  (* READ ONLY variable *)

END BasicIO.


```

## ByteIO

```modula-2
DEFINITION MODULE ByteIO;

FROM SYSTEM IMPORT 
     (* TYPE *) BYTE;

IMPORT BasicIO;
TYPE File = BasicIO.File;

(* for all variants of the mocka system *)

PROCEDURE OpenInput (VAR file : File; VAR name : ARRAY OF CHAR);
(********************************************************************)
(* Open file 'file' for input. Use External name 'name'             *)
(* Any sequential file any record format may be opened.             *)
(********************************************************************)

PROCEDURE OpenOutput (VAR file : File; VAR name : ARRAY OF CHAR);
(********************************************************************)
(* Open file 'file' for input. Use External name 'name'             *)
(* A sequential file with undefined record format is opend.         *)
(********************************************************************)

PROCEDURE Close (file: File);
(* Close file 'file' *)

(*=== Byte IO ===*)

PROCEDURE GetByte (file : File; VAR x : BYTE);
(* Read the next byte of file 'file' into 'x' *)

PROCEDURE GetBytes (file : File; VAR x : ARRAY OF BYTE; n : CARDINAL);
(* Read the next 'n' bytes of file 'file' into 'x' *)

PROCEDURE GetItem (file : File; VAR x : ARRAY OF BYTE);
(* Read the next n bytes of file 'file' into 'x' *)
(* where n = HIGH(x)+1                            *)

PROCEDURE PutByte (file : File; x : BYTE);
(* Write the byte 'x' to file 'file' *)

PROCEDURE PutBytes (file : File; VAR x : ARRAY OF BYTE; n : CARDINAL);
(* Write the first 'n' bytes of 'x' to file 'file' *)

PROCEDURE PutItem (file : File; VAR x : ARRAY OF BYTE);
(* Write the first n bytes of 'x' to file 'file' *)
(* where n = HIGH(x)+1 *)

(*=== Misc. ===*)

PROCEDURE UndoGetByte (file: File);
(******************************************************************************)
(* The last 'GetByte' is undone, i.e The same byte is returned with the next  *)
(* 'GetByte'.                                                                 *)
(* NOTICE: no other 'Get...' procedure is allowed to be called between        *)
(*         'GetByte' and 'UndoGetByte'!!!                                     *)
(* 'Done ()' signals success.                                                 *)
(******************************************************************************)

PROCEDURE Done () : BOOLEAN;
(******************************************************************************)
(* last operation successfully                                                *)
(* (notice: if during reading a file the end-of-file is reached, then 'Done'  *)
(*          returns FALSE).                                                   *)
(******************************************************************************)

PROCEDURE PutBf (file : File);
(* Emit buffer contents immediately *)

PROCEDURE EOF (file : File) : BOOLEAN;
(* TRUE iff next read will read beyond end of file *)

PROCEDURE Accessible
 (VAR name : ARRAY OF CHAR; ForWriting : BOOLEAN) : BOOLEAN;
(* returns true if the file with external name 'name' is *)
(* accessible for writing ('ForWriting' is true)         *)
(* or for readig ('ForWriting' is false).                *)

PROCEDURE Erase (VAR name : ARRAY OF CHAR; VAR ok : BOOLEAN);
(* Erase the file wirh external name 'name'. *)
(* On exit 'ok' indicates success.           *)

END ByteIO.
```

## CardinalMath

```modula-2
(*!m2pim+mocka*)

(* ---------------------------------------------------------------------------
 * MOCKA Modula-2 CardinalMath, Version 1.1
 *
 * Copyright (c) 2026 Benjamin Kowarsch
 *
 * Licensed under the GNU Lesser General Public License Version 2 (LGPL2)
 * ------------------------------------------------------------------------ *)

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

## Clock

```modula-2
DEFINITION MODULE Clock;

   PROCEDURE ResetClock;

   PROCEDURE UserTime() : INTEGER;
      (* Return user time since last 'ResetClock' *)

   PROCEDURE SystemTime() : INTEGER;
      (* Return system time since last 'ResetClock' *)

END Clock.
```

## Curses

```modula-2
DEFINITION MODULE Curses;

(* Modula-2 Interface to the Curses Library *)

(* ---------------------------------------------------------------------------
 * Curses Status
 * ------------------------------------------------------------------------ *)

TYPE Status =
  ( Success,            (* Operation completed successfully *)
    Failure,            (* General or underlying ncurses error *)
    NotInitialised,     (* Use before Init or after End *)
    AlreadyInitialised, (* Init called when already active *)
    OutOfBounds,        (* Cursor row/col >= maxRows/maxCols *)
    NoInput );          (* Non-blocking read returned no key *)


(* ---------------------------------------------------------------------------
 * Curses Modes, Attributes & Keys
 * ------------------------------------------------------------------------ *)

TYPE Mode = ( Cooked, CBreak, Raw );

TYPE Attribute = ( Normal, Bold, Underline, Reverse );

TYPE Key =
  ( KeyChar, KeyUp, KeyDown, KeyLeft, KeyRight, KeyHome, KeyEnd,
    KeyPageUp, KeyPageDown, KeyBackspace, KeyDelete, KeyEnter, KeyEscape,
    KeyF1, KeyF2, KeyF3, KeyF4, KeyF5, KeyF6, KeyF7, KeyF8, KeyF9, KeyF10,
    KeyF11, KeyF12, KeyNone ); (* KeyNone when non-blocking and no input *)
    
(* ---------------------------------------------------------------------------
 * procedure:  Curses.Init( status )
 * ---------------------------------------------------------------------------
 *
 * Initialises the curses system and returns the status in <status>. *)

PROCEDURE Init ( VAR status : Status );

(* ---------------------------------------------------------------------------
 * Input Control
 * ------------------------------------------------------------------------ *)

PROCEDURE SetMode ( mode : Mode; VAR status : Status );
PROCEDURE mode () : Mode;

PROCEDURE SetEcho     ( enable : BOOLEAN; VAR status : Status );
PROCEDURE SetKeypad   ( enable : BOOLEAN; VAR status : Status );
PROCEDURE SetBlocking ( enable : BOOLEAN; VAR status : Status );

(* ---------------------------------------------------------------------------
 * Cursor Appearance
 * ------------------------------------------------------------------------ *)

PROCEDURE SetCursorVisible ( visible : BOOLEAN; VAR status : Status );
PROCEDURE SetAttribute     ( attr : Attribute; VAR status : Status );

(* ---------------------------------------------------------------------------
 * Extended Key Input 
 * ------------------------------------------------------------------------ *)

PROCEDURE GetKey ( VAR key : Key; VAR ch : CHAR; VAR status : Status );

(* ---------------------------------------------------------------------------
 * Positioning 
 * ------------------------------------------------------------------------ *)

PROCEDURE maxRows () : CARDINAL;
PROCEDURE maxCols () : CARDINAL;

PROCEDURE SetCursor ( row, col : CARDINAL; VAR status : Status );
PROCEDURE row () : CARDINAL;
PROCEDURE col () : CARDINAL;

(* ---------------------------------------------------------------------------
 * Buffered I/O
 * ------------------------------------------------------------------------ *)

PROCEDURE PutChar ( ch : CHAR; VAR status : Status );
PROCEDURE GetChar ( VAR ch : CHAR; VAR status : Status );
PROCEDURE PutString ( str : ARRAY OF CHAR; VAR status : Status );
PROCEDURE GetString ( VAR str : ARRAY OF CHAR; VAR status : Status );
PROCEDURE Refresh ( VAR status : Status );

(* ---------------------------------------------------------------------------
 * Unbuffered I/O
 * ------------------------------------------------------------------------ *)

PROCEDURE WriteChar ( ch : CHAR; VAR status : Status );
PROCEDURE WriteString ( str : ARRAY OF CHAR; VAR status : Status );

(* ---------------------------------------------------------------------------
 * Clearance
 * ------------------------------------------------------------------------ *)

PROCEDURE Erase ( VAR status : Status );

PROCEDURE Clear         ( VAR status : Status );
PROCEDURE ClearToEOL    ( VAR status : Status );
PROCEDURE ClearToBottom ( VAR status : Status );

(* ---------------------------------------------------------------------------
 * End Session
 * ------------------------------------------------------------------------ *)

PROCEDURE End ( VAR status : Status );

END Curses.
```

## ErrNumbers

```modula-2
FOREIGN DEFINITION MODULE ErrNumbers;

   PROCEDURE ErrNo () : SHORTCARD;
      (* Returnes the error number set by system calls *)

   CONST
      ePERM    = 1;         (* Not super-user *)
      eNOENT   = 2;         (* No such file or directory *)
      eSRCH    = 3;         (* No such process *)
      eINTR    = 4;         (* interrupted system call *)
      eIO      = 5;         (* I/O error *)
      eNXIO    = 6;         (* No such device or address *)
      e2BIG    = 7;         (* Arg list too long *)
      eNOEXEC  = 8;         (* Exec format error *)
      eBADF    = 9;         (* Bad file number *)
      eCHILD   = 10;        (* No children *)
      eAGAIN   = 11;        (* No more processes *)
      eNOMEM   = 12;        (* Not enough core *)
      eACCES   = 13;        (* Permission denied *)
      eFAULT   = 14;        (* Bad address *)
      eNOTBLK  = 15;        (* Block device required *)
      eBUSY    = 16;        (* Mount device busy *)
      eEXIST   = 17;        (* File exists *)
      eXDEV    = 18;        (* Cross-device link *)
      eNODEV   = 19;        (* No such device *)
      eNOTDIR  = 20;        (* Not a directory *)
      eISDIR   = 21;        (* Is a directory *)
      eINVAL   = 22;        (* Invalid argument *)
      eNFILE   = 23;        (* File table overflow *)
      eMFILE   = 24;        (* Too many open files *)
      eNOTTY   = 25;        (* Not a typewriter *)
      eTXTBSY  = 26;        (* Text file busy *)
      eFBIG    = 27;        (* File too large *)
      eNOSPC   = 28;        (* No space left on device *)
      eSPIPE   = 29;        (* Illegal seek *)
      eROFS    = 30;        (* Read only file system *)
      eMLINK   = 31;        (* Too many links *)
      ePIPE    = 32;        (* Broken pipe *)
      eDOM     = 33;        (* Math arg out of domain of func *)
      eRANGE   = 34;        (* Math result not representable *)
      eNOMSG   = 35;        (* No message of desired type *)
      eIDRM    = 36;        (* Identifier removed *)
      eCHRNG   = 37;        (* Channel number out of range *)
      eL2NSYNC = 38;        (* Level 2 not synchronized *)
      eL3HLT   = 39;        (* Level 3 halted *)
      eL3RST   = 40;        (* Level 3 reset *)
      eLNRNG   = 41;        (* Link number out of range *)
      eUNATCH  = 42;        (* Protocol driver not attached *)
      eNOCSI   = 43;        (* No CSI structure available *)
      eL2HLT   = 44;        (* Level 2 halted *)
      eNOSWP   = 45;        (* Out of swap space *)
      eXPATH   = 46;        (* Path continues onto another machine *)
      eXREDO   = 47;        (* Unison request for a retry *)
      eDEADLK  = 48;        (* Record locking deadlock *)
      eNOUARP  = 49;        (* Could not resolve IP addr, host down *)
      eNOUGW   = 50;        (* No available gateway in route table *)
      eLOOP    = 51;        (* symbolic links form endless loop *)

END ErrNumbers.
```

## InOut

```modula-2
DEFINITION MODULE InOut;
  
   PROCEDURE Read (VAR x : CHAR);
   (* Read the next character from std input into 'x' *)


   PROCEDURE ReadString (VAR x : ARRAY OF CHAR);
   (* Read the next string from std input into 'x'. *)
   (* Leading blanks are ignored.                   *)
   (* Input is terminated by any character <= ' '   *)

   PROCEDURE ReadCard (VAR x : CARDINAL);
   (* Read the next string from std input and *)
   (* convert it to cardinal 'x'.             *)
   (* Syntax : digit {digit}                  *)

   PROCEDURE ReadInt (VAR x : INTEGER);
   (* Read the next string from std input and *)
   (* convert it to integer 'x'.              *)
   (* Syntax : ['+'|'-'] digit {digit}        *)

   PROCEDURE ReadReal (VAR x : REAL);
   (* Read the next string from std input and convert it   *)
   (* to real 'x'.                                         *)
   (* Syntax : ['+'|'-'] digit {digit} ['.' digit {digit}] *)
   (*          ['E'['+'|'-'] digit {digit}]                *)

   PROCEDURE ReadLongReal (VAR x : LONGREAL);
   (* Read the next string from std input and convert it   *)
   (* to long real 'x'.                                    *)
   (* Syntax : ['+'|'-'] digit {digit} ['.' digit {digit}] *)
   (*          ['E'['+'|'-'] digit {digit}]                *)

   PROCEDURE Write (x : CHAR);
   (* Write character 'x' onto std output *)

   PROCEDURE WriteString (VAR x : ARRAY OF CHAR);
   (* Write the string 'x' onto std output *)

   PROCEDURE WriteCard (x : CARDINAL; n : CARDINAL);
   (* Convert the cardinal 'x' into decimal representation and *)
   (* write it onto std output. Field width is at least 'n'.   *)

   PROCEDURE WriteOct (x : CARDINAL; n : CARDINAL);
   (* Convert the cardinal 'x' into octal representation and *)
   (* write it onto std output. Field width is at least 'n'. *)

   PROCEDURE WriteHex (x : CARDINAL; n : CARDINAL);
   (* Convert the cardinal 'x' into hexadecimal representation   *)
   (* and write it onto std output. Field width is at least 'n'. *)

   PROCEDURE WriteInt (x : INTEGER; n : CARDINAL);
   (* Convert the integer 'x' into decimal representation and *)
   (* write it onto std output. Field width is at least 'n'.  *)

   PROCEDURE WriteReal (x : REAL; n : CARDINAL; k : INTEGER);
   (* Convert the real 'x' into external representation and  *)
   (* write it onto std output. Field width is at least 'n'. *)
   (* If k > 0 use k decimal places.                         *)
   (* If k = 0 write x as integer.                           *)
   (* If k < 0 use scientific notation.                      *)

   PROCEDURE WriteLongReal (x : LONGREAL; n : CARDINAL; k : INTEGER);
   (* Convert long real 'x' into external representation and  *)
   (* write it onto std output. Field width is at least 'n'.  *)
   (* If k > 0 use k decimal places.                          *)
   (* If k = 0 write x as integer.                            *)
   (* If k < 0 use scientific notation.                       *)
 
   PROCEDURE WriteLn;
   (* Write the end of line character onto std output *)
   (* Emit buffer contents immediately                *)
 
   PROCEDURE WriteBf;
   (* Emit buffer contents immediately *)

   PROCEDURE Done () : BOOLEAN;
   (* last operation ok *)

   PROCEDURE EOF () : BOOLEAN;
   (* EOF at standard input *)

END InOut.
```

## IntegerMath

```modula-2
DEFINITION MODULE IntMath;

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

## MemPools

```modula-2
DEFINITION MODULE MemPools;
(* $Log: MemPools.md,v $
 * Revision 1.2  1993/10/28  10:26:35  hopp
 * added Copyright
 *
 * Revision 1.1  1993/10/09  16:42:01  roques
 * Initial revision
 *
 *)

  FROM SYSTEM IMPORT ADDRESS;

  TYPE
    MemPool;

  PROCEDURE NewPool(VAR pool: MemPool);
  (* Create a new, empty MemPool.	*)

  PROCEDURE PoolAllocate(VAR pool: MemPool; VAR ptr: ADDRESS; want: CARDINAL);
  (* Allocate want bytes of memory from MemPool.	*)
  (* ptr's alignment will be suitable for all types.	*)

  PROCEDURE KillPool(VAR pool: MemPool);
  (* Destroy the pool. *)

END MemPools.
```

## NumConv

```modula-2
DEFINITION MODULE NumConv;

  CONST
    MaxBase = 16;

  TYPE
    tBase = [2..MaxBase];


  PROCEDURE Str2Num(VAR num: LONGCARD; base: tBase;
		    str: ARRAY OF CHAR;
		    VAR done: BOOLEAN);
    (* Convert 'str' to 'num' using 'base' *)

  PROCEDURE Num2Str(num: LONGCARD; base: tBase;
	            VAR str: ARRAY OF CHAR;
		    VAR done: BOOLEAN);
    (* Convert 'num' to 'str' using 'base' *)

  PROCEDURE AdjustWidth(VAR str: ARRAY OF CHAR; width: INTEGER; filler: CHAR);
    (* make str at least abs(width) chars long
       width >= 0: insert filler chars to the left if necessary
       width < 0 : append filler chars if necessary 
     *)

END NumConv.
```

## Process

```modula-2
DEFINITION MODULE Process;

(* Modula-2 Interface to POSIX Processes *)

(* ---------------------------------------------------------------------------
 * Status & Types
 * ------------------------------------------------------------------------ *)

TYPE Status =
  ( Success,          (* Operation completed successfully *)
    Failure,          (* General or underlying OS error *)
    NotFound,         (* Executable or environment variable not found *)
    PermissionDenied, (* Insufficient permissions to execute *)
    InvalidHandle,    (* Operation on closed or uninitialised pipe *)
    WouldBlock );     (* Non-blocking wait: child is still running *)

TYPE
  ProcessID = INTEGER32;
  Pipe;      (* OPAQUE - stream connected to child stdin or stdout *)
  PipeMode  = ( ReadPipe, WritePipe );

(* ---------------------------------------------------------------------------
 * Synchronous & Asynchronous Process Execution
 * ------------------------------------------------------------------------ *)

(* Runs command via system shell (/bin/sh -c) and returns exit status *)
PROCEDURE Shell   ( command      : ARRAY OF CHAR;
                    VAR exitCode : INTEGER32;
                    VAR status   : Status );

(* Spawns executable directly without shell interpolation *)
PROCEDURE Spawn   ( path         : ARRAY OF CHAR;
                    args         : ARRAY OF CHAR; (* space-separated or NUL-delimited *)
                    VAR pid      : ProcessID;
                    VAR status   : Status );

(* Waits for child process to exit; if block = FALSE returns WouldBlock if running *)
PROCEDURE Wait    ( pid          : ProcessID;
                    block        : BOOLEAN;
                    VAR exitCode : INTEGER32;
                    VAR status   : Status );

(* ---------------------------------------------------------------------------
 * Command Pipes (popen / pclose wrapper)
 * ------------------------------------------------------------------------ *)

PROCEDURE OpenPipe  ( command  : ARRAY OF CHAR;
                      mode     : PipeMode;
                      VAR pipe : Pipe;
                      VAR status : Status );

PROCEDURE ReadPipe  ( pipe       : Pipe;
                      VAR buf    : ARRAY OF CHAR;
                      VAR got    : CARDINAL;
                      VAR status : Status );

PROCEDURE WritePipe ( pipe       : Pipe;
                      str        : ARRAY OF CHAR;
                      VAR status : Status );

PROCEDURE ClosePipe ( VAR pipe     : Pipe;
                      VAR exitCode : INTEGER32;
                      VAR status   : Status );

(* ---------------------------------------------------------------------------
 * Process Identity & Environment Variables
 * ------------------------------------------------------------------------ *)

PROCEDURE CurrentID () : ProcessID;
PROCEDURE ParentID  () : ProcessID;

PROCEDURE GetEnv    ( name       : ARRAY OF CHAR;
                      VAR value  : ARRAY OF CHAR;
                      VAR status : Status );

PROCEDURE SetEnv    ( name       : ARRAY OF CHAR;
                      value      : ARRAY OF CHAR;
                      overwrite  : BOOLEAN;
                      VAR status : Status );

PROCEDURE UnsetEnv  ( name       : ARRAY OF CHAR;
                      VAR status : Status );

PROCEDURE Exit      ( exitCode   : INTEGER32 );

END Process.
```

## RealConv

```modula-2
DEFINITION MODULE RealConv;
 
  PROCEDURE IsLongRealInfinityOrNaN (x: LONGREAL) : BOOLEAN;
  PROCEDURE IsRealInfinityOrNaN     (x: REAL)	  : BOOLEAN;
  PROCEDURE IsLongRealInfinity	    (x: LONGREAL) : BOOLEAN;
  PROCEDURE IsRealInfinity	    (x: REAL)	  : BOOLEAN;


  PROCEDURE Str2Real(s: ARRAY OF CHAR; VAR done: BOOLEAN): REAL;
  (* Converts the string 's' to real 'x'.			*)
  (* s has to be of the form:					*)
  (* real   = num ['.' {digit}] ['E' num].			*)
  (* num    = ['+'|'-'] digit {digit}.				*)

  PROCEDURE Str2LongReal(s: ARRAY OF CHAR; VAR done: BOOLEAN): LONGREAL;
  (* Converts the string 's' to real 'x'.			*)
  (* s has to be of the form:					*)
  (* real   = num ['.' {digit}] ['E' num].			*)
  (* num    = ['+'|'-'] digit {digit}.				*)

  PROCEDURE Real2Str(x : REAL; n : CARDINAL; k : INTEGER; VAR s: ARRAY OF CHAR; VAR done: BOOLEAN);
  (* Convert real 'x' into external representation.	*)
  (* IF k > 0 use k decimal places.			*)
  (* IF k = 0 write 'x' as integer.			*)
  (* IF k < 0 use scientific notation.			*)

  PROCEDURE LongReal2Str(x : LONGREAL; n : CARDINAL; k : INTEGER; VAR s: ARRAY OF CHAR; VAR done: BOOLEAN);
  (* Convert long real 'x' into external representation.*)
  (* IF k > 0 use k decimal places.			*)
  (* IF k = 0 write 'x' as integer.			*)
  (* IF k < 0 use scientific notation.			*)
END RealConv.
```

## Signals

```modula-2
FOREIGN DEFINITION MODULE Signals;

  FROM SysLib IMPORT
     SIGNED;
  
  CONST
     SIGHUP    = 1;      (* hangup *)
     SIGINT    = 2;      (* interrupt *)
     SIGQUIT   = 3;      (* quit *)
     SIGILL    = 4;      (* illegal instruction *)
     SIGTRAP   = 5;      (* trace or breakpoint *)
     SIGIOT    = 6;      (* IOT instruction *)
     SIGABRT   = 6;      (* abort *)
     SIGBUS    = 7;      (* linux: bus error *)
     SIGFPE    = 8;      (* floating exception *)
     SIGKILL   = 9;      (* kill, uncatchable termination *)
     SIGUSR1   = 10;     (* linux: user defined signal 1 *)
     SIGSEGV   = 11;     (* segmentation violation *)
     SIGUSR2   = 12;     (* linux: user defined signal 2 *)
     SIGPIPE   = 13;     (* end of pipe *)
     SIGALRM   = 14;     (* alarm clock *)
     SIGTERM   = 15;     (* software termination signal *)
     SIGSTKFLT = 16;	 (* linux: stack fault *)
     SIGCHLD   = 17;     (* linux: to parent on child stop or exit *)
     SIGCONT   = 18;     (* linux: continue a stopped process *)
     SIGSTOP   = 19;     (* linux: sendable stop signal not from tty *)
     SIGTSTP   = 20;     (* linux: stop signal from tty *)
     SIGTTIN   = 21;     (* to readers pgrp upon background tty read *)
     SIGTTOU   = 22;     (* like TTIN for output *)
     SIGURG    = 23;     (* linux: urgent condition on IO channel *)
     SIGXCPU   = 24;     (* exceeded CPU time limit *)
     SIGXFSZ   = 25;     (* exceeded file size limit *)
     SIGVTALRM = 26;	 (* virtual time alarm *)
     SIGPROF   = 27;     (* profiling time alarm *)
     SIGWINCH  = 28;	 (* window changed *)
     SIGIO     = 29;     (* linux: input/output possible signal *)
     SIGPOLL   = 29;     (* linux: System V name for SIGIO *)
     SIGLOST   = 29;     (* resource lost (eg, record-lock lost) *)
     SIGPWR    = 30;     (* linux: ? *)
     SIGUNUSED = 31;	 (* linux: unused *)

  TYPE
     SigNum     = SIGNED [1 .. 31];
     SigHandler = PROCEDURE (SigNum);

  PROCEDURE signal (sig  : SigNum; func : SigHandler) : SigHandler;
     (* Defines the handler procedure for the specified signal 'sig' *)
     (* as 'func'. Returns the previous (or initial) handler procedure *)
     (* of the particular signal. Upon recept of the signal 'sig' the *)
     (* handler procedure 'func' is executed. Before entering 'func', *)
     (* the handler procedure of 'sig' is reset to it's initial value. *)
     (* Upon return from 'func', execution continues at the interrupted *)
     (* point. *)

END Signals.
```

## Sockets

```modula-2
DEFINITION MODULE Sockets;

(* Modula-2 Interface to BSD Sockets (TCP, UDP, SCTP) *)

FROM SYSTEM IMPORT BYTE;

(* ---------------------------------------------------------------------------
 * Status & Types
 * ------------------------------------------------------------------------ *)

TYPE Status =
  ( Success,            (* Operation completed successfully *)
    Failure,            (* General or underlying libc socket error *)
    InvalidSocket,      (* Operation on closed or uninitialised socket *)
    NotSupported,       (* Protocol or feature unsupported on this OS *)
    ResolveFailed,      (* Hostname or address resolution failed *)
    ConnectionRefused,  (* Remote peer refused connection *)
    TimedOut,           (* Operation timed out *)
    WouldBlock,         (* Non-blocking operation would block *)
    Closed );           (* Peer closed the connection (EOF) *)

TYPE Protocol = ( TCP, UDP, SCTP );

TYPE Family = ( IPv4, IPv6, AnyFamily );

TYPE Socket; (* OPAQUE *)

(* ---------------------------------------------------------------------------
 * Client & Server Lifecycle
 * ------------------------------------------------------------------------ *)

PROCEDURE Connect ( host       : ARRAY OF CHAR;
                    port       : CARDINAL;
                    protocol   : Protocol;
                    VAR sock   : Socket;
                    VAR status : Status );

PROCEDURE Listen  ( bindAddr   : ARRAY OF CHAR; (* "" for all interfaces *)
                    port       : CARDINAL;
                    protocol   : Protocol;      (* TCP or SCTP *)
                    backlog    : CARDINAL;
                    VAR sock   : Socket;
                    VAR status : Status );

PROCEDURE BindAdd ( sock       : Socket;
                    bindAddr   : ARRAY OF CHAR;
                    port       : CARDINAL;
                    VAR status : Status );

PROCEDURE Accept  ( listener   : Socket;
                    VAR client : Socket;
                    VAR status : Status );

PROCEDURE Close   ( VAR sock   : Socket;
                    VAR status : Status );

(* ---------------------------------------------------------------------------
 * Socket Options & Inspection
 * ------------------------------------------------------------------------ *)

PROCEDURE SetBlocking  ( sock : Socket; enable : BOOLEAN; VAR status : Status );
PROCEDURE SetReuseAddr ( sock : Socket; enable : BOOLEAN; VAR status : Status );
PROCEDURE SetNoDelay   ( sock : Socket; enable : BOOLEAN; VAR status : Status );
PROCEDURE SetTimeout   ( sock : Socket; recvMs, sendMs : CARDINAL; VAR status : Status );

PROCEDURE PeerAddress  ( sock       : Socket;
                         VAR host   : ARRAY OF CHAR;
                         VAR port   : CARDINAL;
                         VAR status : Status );

(* ---------------------------------------------------------------------------
 * Stream & Connected I/O (TCP, SCTP, connected UDP)
 * ------------------------------------------------------------------------ *)

PROCEDURE Send    ( sock       : Socket;
                    buf        : ARRAY OF BYTE;
                    len        : CARDINAL;
                    VAR sent   : CARDINAL;
                    VAR status : Status );

PROCEDURE Receive ( sock       : Socket;
                    VAR buf    : ARRAY OF BYTE;
                    maxLen     : CARDINAL;
                    VAR got    : CARDINAL;
                    VAR status : Status );

PROCEDURE SendString  ( sock : Socket; str : ARRAY OF CHAR; VAR status : Status );
PROCEDURE ReceiveLine ( sock : Socket; VAR line : ARRAY OF CHAR; VAR status : Status );

(* ---------------------------------------------------------------------------
 * Connectionless Datagram I/O (UDP)
 * ------------------------------------------------------------------------ *)

PROCEDURE OpenUDP  ( family : Family; VAR sock : Socket; VAR status : Status );

PROCEDURE SendTo   ( sock       : Socket;
                     host       : ARRAY OF CHAR;
                     port       : CARDINAL;
                     buf        : ARRAY OF BYTE;
                     len        : CARDINAL;
                     VAR sent   : CARDINAL;
                     VAR status : Status );

PROCEDURE RecvFrom ( sock       : Socket;
                     VAR buf     : ARRAY OF BYTE;
                     maxLen     : CARDINAL;
                     VAR got    : CARDINAL;
                     VAR peer   : ARRAY OF CHAR;
                     VAR port   : CARDINAL;
                     VAR status : Status );

END Sockets.
```
## Storage

```modula-2
DEFINITION MODULE Storage;

   FROM SYSTEM IMPORT ADDRESS;

   PROCEDURE ALLOCATE (VAR a : ADDRESS; size : CARDINAL);
      (* Allocates an area of the given size 'size' and returns it's *) 
      (* address in 'a'. If no space is available, 'a' becomes 'NIL'. *)

   PROCEDURE DEALLOCATE (VAR a : ADDRESS; size : CARDINAL);
      (* Frees the area of size 'size' starting at address 'a'. *)
      (* Upon return 'a' is set 'NIL' *)

END Storage.
```

## Strings

```modula-2
DEFINITION MODULE Strings;

   TYPE String = ARRAY [0..255] OF CHAR;

   PROCEDURE EmptyString (VAR str: ARRAY OF CHAR);
      (* str := "" *)

   PROCEDURE Assign (VAR dst, src: ARRAY OF CHAR);
      (* assign string 'src' to string 'dst'. 'src' must be terminated by 0C *)

   PROCEDURE Append (VAR dest, suffix: ARRAY OF CHAR);
      (* append 'suffix' to 'dest', only significant characters. *)

   PROCEDURE StrEq (VAR x, y: ARRAY OF CHAR): BOOLEAN;
      (* x = y , only significant characters. *)

   PROCEDURE Length (VAR str : ARRAY OF CHAR) : CARDINAL;
      (* returns the number of significant characters. *)

   PROCEDURE Insert
      (substr: ARRAY OF CHAR; VAR str: ARRAY OF CHAR; inx: CARDINAL);
      (* Inserts 'substr' into 'str', starting at str[inx] *)

   PROCEDURE Delete (VAR str: ARRAY OF CHAR; inx, len: CARDINAL);
      (* Deletes 'len' characters from 'str', starting at str[inx] *)

   PROCEDURE pos (substr: ARRAY OF CHAR; str: ARRAY OF CHAR): CARDINAL;
      (* Returns the index of the first occurrence of 'substr' in 'str' or *)
      (* HIGH (str) + 1 if 'substr' not found. *)

   PROCEDURE Copy
      (str: ARRAY OF CHAR; inx, len: CARDINAL; VAR result: ARRAY OF CHAR);
      (* Copies 'len' characters from 'str' into 'result', *)
      (* starting at str[inx] *)

   PROCEDURE Concat
      (s1, s2: ARRAY OF CHAR; VAR result: ARRAY OF CHAR);
      (* Returns in 'result' the concatenation of 's1' and 's2' *)

   PROCEDURE compare (s1, s2: ARRAY OF CHAR): INTEGER;
      (* Compares 's1' with 's2' and returns -1 if s1 < s2, 0 if s1 = s2, *)
      (* or 1 if s1 > s2 *)

   PROCEDURE CAPS (VAR str: ARRAY OF CHAR);
      (* CAP for the entire 'str' *)

END Strings.
```

## SysLib (BSD)

```modula-2
FOREIGN DEFINITION MODULE SysLib;

(* for FreeBSD x86-64 (ino64_t ABI) *)

   FROM SYSTEM IMPORT ADDRESS;

   TYPE
      SIGNED   = INTEGER;
      UNSIGNED = CARDINAL;

      inoT     = CARDINAL64;
      offT     = INTEGER64;
      devT     = CARDINAL64;
      timeT    = INTEGER64;
      modeT    = SHORTCARD;
      uidT     = CARDINAL;
      gidT     = CARDINAL;
      nlinkT   = CARDINAL64;
      clockT   = INTEGER64;
      umodeT   = SHORTCARD;

      Stat =
         RECORD
            stDev      : devT;       (* offset 0   *)
            stIno      : inoT;       (* offset 8   *)
            stNlink    : nlinkT;     (* offset 16  *)
            stMode     : modeT;      (* offset 24  *)
            stPad0     : SHORTINT;   (* offset 26  *)
            stUid      : uidT;       (* offset 28  *)
            stGid      : gidT;       (* offset 32  *)
            stPad1     : INTEGER;    (* offset 36  *)
            stRdev     : devT;       (* offset 40  *)
            stAtime    : timeT;      (* offset 48  *)
            stAtimeNs  : INTEGER64;  (* offset 56  *)
            stMtime    : timeT;      (* offset 64  *)
            stMtimeNs  : INTEGER64;  (* offset 72  *)
            stCtime    : timeT;      (* offset 80  *)
            stCtimeNs  : INTEGER64;  (* offset 88  *)
            stBirthtime: timeT;      (* offset 96  *)
            stBirthNs  : INTEGER64;  (* offset 104 *)
            stSize     : offT;       (* offset 112 *)
            stBlocks   : INTEGER64;  (* offset 120 *)
            stBlksize  : INTEGER;    (* offset 128 *)
            stFlags    : CARDINAL;   (* offset 132 *)
            stGen      : CARDINAL64; (* offset 136 *)
            stSpare0   : INTEGER64;  (* offset 144 *)
            stSpare1   : INTEGER64;  (* offset 152 *)
            stSpare2   : INTEGER64;  (* offset 160 *)
            stSpare3   : INTEGER64;  (* offset 168 *)
            stSpare4   : INTEGER64;  (* offset 176 *)
            stSpare5   : INTEGER64;  (* offset 184 *)
            stSpare6   : INTEGER64;  (* offset 192 *)
            stSpare7   : INTEGER64;  (* offset 200 *)
            stSpare8   : INTEGER64;  (* offset 208 *)
            stSpare9   : INTEGER64;  (* offset 216 *)
         END;

      tms =
         RECORD
            utime  : clockT;
            stime  : clockT;
            cutime : clockT;
            cstime : clockT;
         END;

   CONST
      (* flags for open (FreeBSD) *)
      oTRUNC  = 0400H; (* open with truncation *)
      oAPPEND = 0008H; (* append, i.e writes at the end *)
      oRDWR   = 0002H; (* open for reading and writing *)
      oWRONLY = 0001H; (* open for writing only *)
      oRDONLY = 0000H; (* open for reading only *)

      (* file access permisson flags (for create and umask) *)
      pXUSID   = 0800H; (* set user ID on execution *)
      pXGRID   = 0400H; (* set group ID on execution *)
      pSTEXT   = 0200H; (* save text image after execution *)
      pROWNER  = 0100H; (* read by owner *)
      pWOWNER  = 0080H; (* write by owner *)
      pXOWNER  = 0040H; (* execute by owner *)
      pRGROUP  = 0020H; (* read by group *)
      pWGROUP  = 0010H; (* write by group *)
      pXGROUP  = 0008H; (* execute by group *)
      pROTHERS = 0004H; (* read by others *)
      pWOTHERS = 0002H; (* write by others *)
      pXOTHERS = 0001H; (* execute by others *)
      pEMPTY   = 0000H; (* no flag set *)

      (* file access check flags (for access) *)
      cREAD   = 04H; (* check if readable *)
      cWRITE  = 02H; (* check if writable *)
      cEXEC   = 01H; (* check if executable *)
      cEXISTS = 0H;  (* check existance *)

   PROCEDURE umask (cmask : modeT) : modeT;
   PROCEDURE access (path : ADDRESS; amode : SIGNED) : SIGNED;
   PROCEDURE creat (path : ADDRESS; cmode : SIGNED) : SIGNED;
   PROCEDURE open (path : ADDRESS; oflag : SIGNED) : SIGNED;
   PROCEDURE close (fildes : SIGNED) : SIGNED;
   PROCEDURE unlink (path : ADDRESS) : SIGNED;
   PROCEDURE read (fildes : SIGNED; buf : ADDRESS; nbyte : CARDINAL64) : INTEGER64;
   PROCEDURE write (fildes : SIGNED; buf : ADDRESS; nbyte : CARDINAL64) : INTEGER64;
   PROCEDURE sbrk (incr : INTEGER64): ADDRESS;
   PROCEDURE malloc (size : CARDINAL64) : ADDRESS;
   PROCEDURE free (ptr : ADDRESS);
   PROCEDURE stat (path: ADDRESS; VAR buf: Stat) : SIGNED;
   PROCEDURE fstat (fd: SIGNED; VAR buf: Stat) : SIGNED;
   PROCEDURE time (VAR t : timeT);
   PROCEDURE times (VAR buffer: tms);
   PROCEDURE system (string : ADDRESS) : SIGNED;
   PROCEDURE exit (n: SIGNED);
   PROCEDURE abort ();

END SysLib.
```

## SysLib (macOS)

```modula-2
FOREIGN DEFINITION MODULE SysLib;

(* for Darwin / macOS x86-64 *)

  FROM SYSTEM IMPORT ADDRESS;

  TYPE
    SIGNED   = INTEGER;
    UNSIGNED = CARDINAL;

    inoT     = CARDINAL64;
    offT     = INTEGER64;
    devT     = INTEGER;
    timeT    = INTEGER64;
    modeT    = SHORTCARD;
    uidT     = CARDINAL;
    gidT     = CARDINAL;
    nlinkT   = SHORTCARD;
    clockT   = INTEGER64;

    umodeT   = SHORTCARD;

    Stat =
      RECORD
        stDev      : devT;       (* offset 0   *)
        stMode     : umodeT;     (* offset 4   *)
        stNlink    : nlinkT;     (* offset 6   *)
        stIno      : inoT;       (* offset 8   *)
        stUid      : uidT;       (* offset 16  *)
        stGid      : gidT;       (* offset 20  *)
        stRdev     : devT;       (* offset 24  *)
        pad0       : INTEGER;    (* offset 28  *)
        stAtime    : timeT;      (* offset 32  *)
        stAtimeNs  : INTEGER64;  (* offset 40  *)
        stMtime    : timeT;      (* offset 48  *)
        stMtimeNs  : INTEGER64;  (* offset 56  *)
        stCtime    : timeT;      (* offset 64  *)
        stCtimeNs  : INTEGER64;  (* offset 72  *)
        stBirthtime: timeT;      (* offset 80  *)
        stBirthNs  : INTEGER64;  (* offset 88  *)
        stSize     : offT;       (* offset 96  *)
        stBlocks   : INTEGER64;  (* offset 104 *)
        stBlksize  : INTEGER;    (* offset 112 *)
        stFlags    : CARDINAL;   (* offset 116 *)
        stGen      : CARDINAL;   (* offset 120 *)
        stLspare   : INTEGER;    (* offset 124 *)
        stQspare0  : INTEGER64;  (* offset 128 *)
        stQspare1  : INTEGER64;  (* offset 136 *)
      END;

    tms =
      RECORD
        utime  : clockT;
        stime  : clockT;
        cutime : clockT;
        cstime : clockT;
      END;

  CONST
    (* flags for open (Darwin / macOS) *)
    oTRUNC   = 0400H; (* open with truncation *)
    oAPPEND  = 0008H; (* append, i.e writes at the end *)
    oRDWR    = 0002H; (* open for reading and writing *)
    oWRONLY  = 0001H; (* open for writing only *)
    oRDONLY  = 0000H; (* open for reading only *)

    (* file access permisson flags (for create and umask) *)
    pXUSID   = 0800H; (* set user ID on execution *)
    pXGRID   = 0400H; (* set group ID on execution *)
    pSTEXT   = 0200H; (* save text image after execution *)
    pROWNER  = 0100H; (* read by owner *)
    pWOWNER  = 0080H; (* write by owner *)
    pXOWNER  = 0040H; (* execute by owner *)
    pRGROUP  = 0020H; (* read by group *)
    pWGROUP  = 0010H; (* write by group *)
    pXGROUP  = 0008H; (* execute by group *)
    pROTHERS = 0004H; (* read by others *)
    pWOTHERS = 0002H; (* write by others *)
    pXOTHERS = 0001H; (* execute by others *)
    pEMPTY   = 0000H; (* no flag set *)

    (* file access check flags (for access) *)
    cREAD    = 04H;   (* check if readable *)
    cWRITE   = 02H;   (* check if writable *)
    cEXEC    = 01H;   (* check if executable *)
    cEXISTS  = 0H;    (* check existance *)

  PROCEDURE umask (cmask : modeT) : modeT;
  PROCEDURE access (path : ADDRESS; amode : SIGNED) : SIGNED;
  PROCEDURE creat (path : ADDRESS; cmode : SIGNED) : SIGNED;
  PROCEDURE open (path : ADDRESS; oflag : SIGNED) : SIGNED;
  PROCEDURE close (fildes : SIGNED) : SIGNED;
  PROCEDURE unlink (path : ADDRESS) : SIGNED;
  PROCEDURE read (fildes : SIGNED; buf : ADDRESS; nbyte : CARDINAL64) : INTEGER64;
  PROCEDURE write (fildes : SIGNED; buf : ADDRESS; nbyte : CARDINAL64) : INTEGER64;
  PROCEDURE sbrk (incr : INTEGER64): ADDRESS;
  PROCEDURE malloc (size : CARDINAL64) : ADDRESS;
  PROCEDURE free (ptr : ADDRESS);
  PROCEDURE stat (path: ADDRESS; VAR buf: Stat) : SIGNED;
  PROCEDURE fstat (fd: SIGNED; VAR buf: Stat) : SIGNED;
  PROCEDURE time (VAR t : timeT);
  PROCEDURE times (VAR buffer: tms);
  PROCEDURE system (string : ADDRESS) : SIGNED;
  PROCEDURE exit (n: SIGNED);
  PROCEDURE abort ();

END SysLib.
```

## SysLib (Linux)

```modula-2
FOREIGN DEFINITION MODULE SysLib;

(* for UNIX only *)

   FROM SYSTEM IMPORT ADDRESS;

   TYPE
      SIGNED    = INTEGER;
      UNSIGNED  = CARDINAL;

      inoT      = CARDINAL64;
      offT      = INTEGER64;
      devT      = CARDINAL64;
      timeT     = INTEGER64;
      modeT     = CARDINAL;
      uidT      = CARDINAL;
      gidT      = CARDINAL;
      nlinkT    = CARDINAL64;
      clockT    = INTEGER64;

      umodeT    = CARDINAL;

      Stat =
         RECORD
            stDev    : devT;
            stIno    : inoT;
            stNlink  : nlinkT;
            stMode   : umodeT;
            stUid    : uidT;
            stGid    : gidT;
            pad0     : CARDINAL;
            stRdev   : devT;
            stSize   : offT;
            stBlksize: INTEGER64;
            stBlocks : INTEGER64;
            stAtime  : timeT;
            stAtimeNs: CARDINAL64;
            stMtime  : timeT;
            stMtimeNs: CARDINAL64;
            stCtime  : timeT;
            stCtimeNs: CARDINAL64;
            unused1  : INTEGER64;
            unused2  : INTEGER64;
            unused3  : INTEGER64;
         END;

      tms =
         RECORD
            utime  : clockT;
            stime  : clockT;
            cutime : clockT;
            cstime : clockT;
         END;


   CONST

      (* flags for open *)

      oTRUNC   = 0200H;    (* open with truncation *)
      oAPPEND  = 0400H;    (* append, i.e writes at the end *)
      oRDWR    = 0002H;    (* open for reading and writing *)
      oWRONLY  = 0001H;    (* open for writing only *)
      oRDONLY  = 0000H;    (* open for reading only *)

      (* file access permisson flags (for create and umask) *)

      pXUSID   = 0800H;    (* set user ID on execution *)
      pXGRID   = 0400H;    (* set group ID on execution *)
      pSTEXT   = 0200H;    (* save text image after execution *)
      pROWNER  = 0100H;    (* read by owner *)
      pWOWNER  = 0080H;    (* write by owner *)
      pXOWNER  = 0040H;    (* execute by owner *)
      pRGROUP  = 0020H;    (* read by group *)
      pWGROUP  = 0010H;    (* write by group *)
      pXGROUP  = 0008H;    (* execute by group *)
      pROTHERS = 0004H;    (* read by others *)
      pWOTHERS = 0002H;    (* write by others *)
      pXOTHERS = 0001H;    (* execute by others *)
      pEMPTY   = 0000H;    (* no flag set *)

      (* file access check flags (for access) *)

      cREAD    = 04H;       (* check if readable *)
      cWRITE   = 02H;       (* check if writable *)
      cEXEC    = 01H;       (* check if executable *)
      cEXISTS  =  0H;       (* check existance *)


   PROCEDURE umask (cmask : modeT) : modeT;

   PROCEDURE access (path  : ADDRESS; amode : SIGNED) : SIGNED;

   PROCEDURE creat (path  : ADDRESS; cmode : SIGNED) : SIGNED;

   PROCEDURE open (path : ADDRESS; oflag : SIGNED) : SIGNED;

   PROCEDURE close (fildes : SIGNED) : SIGNED;

   PROCEDURE unlink (path : ADDRESS) : SIGNED;

   PROCEDURE read (fildes : SIGNED; buf : ADDRESS; nbyte : CARDINAL64) : INTEGER64;

   PROCEDURE write (fildes : SIGNED; buf : ADDRESS; nbyte : CARDINAL64) : INTEGER64;

   PROCEDURE sbrk (incr : INTEGER64): ADDRESS;

   PROCEDURE malloc (size : CARDINAL64) : ADDRESS;

   PROCEDURE free (ptr : ADDRESS);

   PROCEDURE stat (path: ADDRESS; VAR buf: Stat) : SIGNED;

   PROCEDURE fstat (fd: SIGNED; VAR buf: Stat) : SIGNED;

   PROCEDURE time (VAR t : timeT);

   PROCEDURE times (VAR buffer: tms);

   PROCEDURE system (string : ADDRESS) : SIGNED;

   PROCEDURE exit (n: SIGNED);

   PROCEDURE abort ();

END SysLib.
```

## TclTk

```modula-2
FOREIGN DEFINITION MODULE TclTk;

(* Interface to the Tcl/Tk C Library (libtcl, libtk) *)

FROM SYSTEM IMPORT ADDRESS ;
FROM Arguments IMPORT ArgTable ;

CONST
  TCL_OK       = 0;
  TCL_ERROR    = 1;
  TCL_RETURN   = 2;
  TCL_BREAK    = 3;
  TCL_CONTINUE = 4;

TYPE
  TclInterp     = ADDRESS;
  ClientData    = ADDRESS;
  TclArgv       = ArgTable;
  TclCmdProc    = PROCEDURE ( ClientData, TclInterp, INTEGER, TclArgv ) : INTEGER;
  TclDeleteProc = PROCEDURE ( ClientData );
  TclFreeProc   = PROCEDURE ( ADDRESS );

PROCEDURE Tcl_CreateInterp () : TclInterp;
PROCEDURE Tcl_DeleteInterp ( interp : TclInterp );
PROCEDURE Tcl_Init  (interp : TclInterp ) : INTEGER;
PROCEDURE Tk_Init ( interp : TclInterp ) : INTEGER;

PROCEDURE Tcl_Eval ( interp : TclInterp; script : ADDRESS ) : INTEGER;
PROCEDURE Tcl_EvalFile ( interp : TclInterp; fileName : ADDRESS ) : INTEGER;
PROCEDURE Tcl_GetStringResult ( interp : TclInterp ) : ADDRESS;
PROCEDURE Tcl_SetResult ( interp : TclInterp; result : ADDRESS; freeProc : TclFreeProc );

PROCEDURE Tcl_CreateCommand
  ( interp     : TclInterp ;
    cmdName    : ADDRESS ;
    proc       : TclCmdProc ;
    clientData : ClientData ;
    deleteProc : TclDeleteProc ) : ADDRESS;

PROCEDURE Tcl_DeleteCommand ( interp : TclInterp; cmdName : ADDRESS ) : INTEGER;

PROCEDURE Tk_MainLoop ();

END TclTk.
```

## TextIO

```modula-2
DEFINITION MODULE TextIO;

IMPORT BasicIO; 

   TYPE File = BasicIO.File;

   (*=== Open/Close ===*)

PROCEDURE OpenInput (VAR file : File; VAR name : ARRAY OF CHAR);
(* Open file 'file' for input. Use External name 'name' *)

PROCEDURE OpenOutput (VAR file : File; VAR name : ARRAY OF CHAR);
(* Open file 'file' for input. Use External name 'name' *)

PROCEDURE Close (file: File);
(* Close file 'file' *)

(*=== Formatted IO ===*)

PROCEDURE GetChar (file : File; VAR x : CHAR);
(* Read the next char of file 'file' into 'x' *)

PROCEDURE GetString (file : File; VAR x : ARRAY OF CHAR);
(* Read the next string of file 'file' into 'x'      *)
(* A string is a non empty sequence of characters    *)
(* not containing blanks nor control characters.     *)
(* Leading blanks and control characters are ignored *)
(* Input is terminated by any character <= ' '       *)

PROCEDURE GetCard (file : File; VAR x : CARDINAL);
(* Read the next string from file 'file' *)
(* and convert it to cardinal 'x'        *)

PROCEDURE GetInt (file : File; VAR x : INTEGER);
(* Read the next string from file 'file' *)
(* and convert it to integer 'x'         *)

PROCEDURE GetReal (file : File; VAR x : REAL);
(* Read the next string from file 'file' *)
(* and convert it to real 'x'            *)

PROCEDURE GetLongReal (file : File; VAR x : LONGREAL);
(* Read the next string from file 'file' *)
(* and convert it to long real 'x'       *)

PROCEDURE PutChar (file : File; x : CHAR);
(* Write the char 'x' to file 'file' *)

PROCEDURE PutString (file : File; VAR x : ARRAY OF CHAR);
(* Write the string 'x' to file 'file' *)

PROCEDURE PutCard (file : File; x : CARDINAL; n : CARDINAL);
(* Convert the cardinal 'x' into decimal representation     *)
(* and write it to file 'file'. Field width is at least 'n' *)

PROCEDURE PutOct (file : File; x : CARDINAL; n : CARDINAL);
(* Convert the cardinal 'x' into octal representation       *)
(* and write it to file 'file'. Field width is at least 'n' *)

PROCEDURE PutHex (file : File; x : CARDINAL; n : CARDINAL);
(* Convert the cardinal 'x' into hexadecimal representation *)
(* and write it to file 'file'. Field width is at least 'n' *)

PROCEDURE PutInt (file : File; x : INTEGER; n : CARDINAL);
(* Convert the integer 'x' into decimal representation      *)
(* and write it to file 'file'. Field width is at least 'n' *)

PROCEDURE PutReal (file : File; x : REAL; n : CARDINAL; k : INTEGER);
(* Convert the real 'x' into external representation         *)
(* and write it to file 'file'. Field width is at least 'n'. *)
(* If k > 0 use k decimal places.                            *)
(* If k = 0 write x as integer.                              *)
(* If k < 0 use scientific notation.                         *)

PROCEDURE PutLongReal (file : File; x : LONGREAL; n : CARDINAL; k : INTEGER);
(* Convert the long real 'x' into external representation   *)
(* and write it to file 'file'. Field width is at least 'n' *)
(* If k > 0 use k decimal places.                           *)
(* If k = 0 write x as integer.                             *)
(* If k < 0 use scientific notation.                        *)

PROCEDURE PutLn (file : File);
(* Write the end of line character to file 'file' *)

PROCEDURE PutBf (file : File);
(* Emit buffer contents immediately *)

(*=== Misc. ===*)

PROCEDURE UndoGetChar (file: File);
(******************************************************************************)
(* The last 'GetChar' is undone, i.e The same char is returned with the next  *)
(* 'GetChar'.                                                                 *)
(* NOTICE: no other 'Get...' procedure is allowed to be called between        *)
(*         'GetChar' and 'UndoGetChar'!!!                                     *)
(* 'Done ()' signals success.                                                 *)
(******************************************************************************)


PROCEDURE Done () : BOOLEAN;
(******************************************************************************)
(* TRUE if the last action on the file succeeds, FALSE else                   *)
(* (notice: if during reading a file the end-of-file is reached, then 'Done'  *)
(*          returns FALSE).                                                   *)
(******************************************************************************)

PROCEDURE EOF (file : File) : BOOLEAN;
(******************************************************************************)
(* TRUE  if it is tried to read beyond the last record in the file.           *)
(* FALSE else.                                                                *)
(******************************************************************************)

PROCEDURE Accessible
      (VAR name : ARRAY OF CHAR; ForWriting : BOOLEAN) : BOOLEAN;
(* returns true if the file with external name 'name' is *)
(* accessible for writing ('ForWriting' is true)         *)
(*  or for readig ('ForWriting' is false).               *)

PROCEDURE Erase (VAR name : ARRAY OF CHAR; VAR ok : BOOLEAN);
(* Erase the file wirh external name 'name'. *)
(* On exit 'ok' indicates success.           *)

END TextIO.
```

## Threads

```modula-2
DEFINITION MODULE Threads;

(* Modula-2 Interface to POSIX Threads (pthreads) *)

FROM SYSTEM IMPORT ADDRESS;

(* ---------------------------------------------------------------------------
 * Status & Opaque Handles
 * ------------------------------------------------------------------------ *)

TYPE Status =
  ( Success,        (* Operation completed successfully *)
    Failure,        (* General or underlying pthread error *)
    InvalidHandle,  (* Operation on uninitialised or destroyed handle *)
    TimedOut,       (* Condition wait timed out *)
    Busy );         (* TryLock failed because mutex is already locked *)

TYPE
  Thread;    (* OPAQUE *)
  Mutex;     (* OPAQUE *)
  CondVar;   (* OPAQUE *)

(* Entry point signature matching C ABI: void *(*start_routine)(void *) *)
TYPE ThreadProc = PROCEDURE ( ADDRESS ) : ADDRESS;

(* ---------------------------------------------------------------------------
 * Thread Lifecycle
 * ------------------------------------------------------------------------ *)

PROCEDURE Create ( proc       : ThreadProc;
                   arg        : ADDRESS;
                   VAR thread : Thread;
                   VAR status : Status );

PROCEDURE Join   ( VAR thread : Thread;
                   VAR result : ADDRESS;
                   VAR status : Status );

PROCEDURE Detach ( VAR thread : Thread;
                   VAR status : Status );

PROCEDURE Exit   ( result : ADDRESS );
PROCEDURE Yield  ();

(* ---------------------------------------------------------------------------
 * Mutexes
 * ------------------------------------------------------------------------ *)

PROCEDURE InitMutex    ( VAR mtx : Mutex; VAR status : Status );
PROCEDURE DestroyMutex ( VAR mtx : Mutex; VAR status : Status );

PROCEDURE Lock         ( mtx : Mutex; VAR status : Status );
PROCEDURE TryLock      ( mtx : Mutex; VAR status : Status );
PROCEDURE Unlock       ( mtx : Mutex; VAR status : Status );

(* ---------------------------------------------------------------------------
 * Condition Variables
 * ------------------------------------------------------------------------ *)

PROCEDURE InitCond     ( VAR cond : CondVar; VAR status : Status );
PROCEDURE DestroyCond  ( VAR cond : CondVar; VAR status : Status );

PROCEDURE Wait         ( cond : CondVar; mtx : Mutex; VAR status : Status );
PROCEDURE TimedWait    ( cond : CondVar; mtx : Mutex; timeoutMs : CARDINAL; VAR status : Status );
PROCEDURE Signal       ( cond : CondVar; VAR status : Status );
PROCEDURE Broadcast    ( cond : CondVar; VAR status : Status );

END Threads.
```

## libc

```modula-2
FOREIGN DEFINITION MODULE libc;

FROM SYSTEM IMPORT ADDRESS;

(* Various routines from libc. *)

PROCEDURE getcwd(buf: ADDRESS; size: CARDINAL): ADDRESS;

PROCEDURE rename(oldpath, newpath: ADDRESS): INTEGER;

END libc.
```

---

[« Chapter 3 : Implementation](/trijezdci/MOCKA/wiki/MOCKA-Manual-3-Implementation) | [Table of Contents](/trijezdci/MOCKA/wiki) | [Chapter 5 : Utilities »](/trijezdci/MOCKA/wiki/MOCKA-Manual-5-Utilities)
