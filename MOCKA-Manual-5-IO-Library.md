# MOCKA IO Library Definitions

## Modules

- [IOStatus](#iostatus)
- [BasicFileIO](#basicfileio)

- [StdIO](#stdio)

- [Tabulator](#tabulator)
- [Newline](#newline)
- [RadixPoint](#radixpoint)

- [ConsoleIO](#consoleio)

- [PervasiveIO](#pervasiveio)

- [CtrlIO](#ctrlio)
- [BoolIO](#boolio)
- [CharIO](#chario)
- [UnicharIO](#unichario)
- [CardinalIO](#cardinalio)
- [LongCardIO](#longcardio)
- [IntegerIO](#integerio)
- [LongIntIO](#longintio)
- [RealIO](#realio)
- [LongRealIO](#longrealio)

- [CharArrIO](#chararrio)
- [UniCharArrIO](#unichararrio)
- [StringIO](#stringio)
- [UniStringIO](#unistringio)
- [DictIO](#dictio)

- [MD5IO](#md5io)

- [SysTypeIO](#systypeio)

- [ByteIO](#byteio)
- [WordIO](#wordio)
- [AddressIO](#addressio)

### Legacy API

- [BasicIO](#basicio)
- [Byte_IO](#byte_io)
- [TextIO](#textio)
- [InOut](#inout)

---

## IOStatus

```modula-2
DEFINITION MODULE IOStatus;

TYPE IOStatusT =
  ( Success,          (* operation completed successfully *)
    Unknown,          (* subsystem does not support status *)
    InvalidFileRef,   (* invalid File reference passed *)
    FileNotFound,     (* requested file not found at path *)
    AccessDenied,     (* access to requested file denied *)
    InsertBufferFull, (* file's insert buffer is full *)
    IllegalOperation, (* operation not permitted *)
    AllocationFailed, (* memory allocation failed *)
    ReadBeyondEOF,    (* attempt to read past EOF *)
    IOError,          (* read or write error *)
    Failure );        (* any other failure *)


END IOStatus.
```

## StdIO

```modula-2
DEFINITION MODULE StdIO;

FROM IOStatus IMPORT IOStatusT;

TYPE IOChan; (* OPAQUE *)

PROCEDURE stdIn () : IOChan;
PROCEDURE SetStdIn ( chan : IOChan; VAR status : IOStatusT );

PROCEDURE stdOut () : IOChan;
PROCEDURE SetStdOut ( chan : IOChan; VAR status : IOStatusT );

PROCEDURE stdErr () : IOChan;
PROCEDURE SetStdErr ( chan : IOChan; VAR status : IOStatusT );

END StdIO.
```

## BasicFileIO

```modula-2
DEFINITION MODULE BasicFileIO;

(* Basic File IO library *)

FROM IOStatus IMPORT IOStatusT;

TYPE File; (* OPAQUE *)

TYPE Mode = ( Read, Write, Append );

TYPE Octet = CARDINAL [0..255];

(* Operations *)

(* -----------------------------------------------------------------------
 * Support for an operation depends on the mode in which the file has
 * been opened. For details, see the table below.
 *
 * operation         | supported in file mode | sets
 *                   | Read    Write   Append | status
 * ------------------+------------------------+-------
 * Open              | yes     yes     yes    | yes
 * Close             | yes     yes     yes    | n/a
 * ------------------+------------------------+-------
 * GetMode           | yes     yes     yes    | no
 * status            | yes     yes     yes    | no
 * insertBufferFull  | yes     no*     no*    | no
 * eof               | yes     no*     no*    | no
 * ------------------+------------------------+-------
 * ReadChar          | yes     no      no     | yes
 * InsertChar        | yes     no      no     | yes
 * ReadChars         | yes     no      no     | yes
 * ReadOctet         | yes     no      no     | yes
 * InsertOctet       | yes     no      no     | yes
 * ReadOctets        | yes     no      no     | yes
 * ------------------+------------------------+-------
 * WriteChar         | no      yes     yes    | yes
 * WriteChars        | no      yes     yes    | yes
 * WriteOctet        | no      yes     yes    | yes
 * WriteOctets       | no      yes     yes    | yes
 * ------------------+------------------------+-------
 * key: trailing * = always returns FALSE, result is meaningless.
 * ----------------------------------------------------------------------- *)

(* Open and close *)

(* ---------------------------------------------------------------------------
 * procedure Open(file, path, mode, status)
 * ---------------------------------------------------------------------------
 * Opens the file at path in the given mode. Passes a new file object in file
 * and the status in status.  If the file does not exist, it will be created
 * when opened in write mode, otherwise FileNotFound is passed back in status.
 * When opening an already existing file in write mode, all of its current
 * contents will be overwritten.
 * ------------------------------------------------------------------------ *)

PROCEDURE Open
  ( VAR file : File; path : ARRAY OF CHAR; mode : Mode; VAR status : IOStatusT );

(* ---------------------------------------------------------------------------
 * procedure Close(file, status)
 * ---------------------------------------------------------------------------
 * Closes file. Passes status in status.
 * ------------------------------------------------------------------------ *)

PROCEDURE Close ( VAR file : File; VAR status : IOStatusT );

(* Introspection *)

(* ---------------------------------------------------------------------------
 * procedure GetMode(file, mode)
 * ---------------------------------------------------------------------------
 * Passes the mode of file in mode.
 * ------------------------------------------------------------------------ *)

PROCEDURE GetMode ( file : File; VAR mode : Mode );

(* ---------------------------------------------------------------------------
 * function status(file)
 * ---------------------------------------------------------------------------
 * Returns the status of the last operation on file in status.
 * ------------------------------------------------------------------------ *)

PROCEDURE status ( file : File ) : IOStatusT;

(* ---------------------------------------------------------------------------
 * function insertBufferFull(file)
 * ---------------------------------------------------------------------------
 * Returns TRUE if the internal insert buffer of file is full, else FALSE.
 * ------------------------------------------------------------------------ *)

PROCEDURE insertBufferFull ( file : File ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * function eof(file)
 * ---------------------------------------------------------------------------
 * Returns TRUE if the end of file has been reached, otherwise FALSE.
 * ------------------------------------------------------------------------ *)

PROCEDURE eof ( file : File ) : BOOLEAN;

(* Read and unread operations *)

(* ---------------------------------------------------------------------------
 * procedure ReadChar(file, ch)
 * ---------------------------------------------------------------------------
 * If the internal insert buffer of file is not empty, removes the first
 * character from the buffer and returns it in out-parameter ch. Otherwise,
 * if the internal insert buffer of file is empty, reads one character at
 * the current reading position of file and passes it in ch, or ASCII EOT
 * if the end of file had already been reached upon entry into ReadChar.
 * ------------------------------------------------------------------------ *)

PROCEDURE ReadChar ( file : File; VAR ch : CHAR );

(* ---------------------------------------------------------------------------
 * procedure InsertChar(file, ch)
 * ---------------------------------------------------------------------------
 * Inserts character ch into the internal insert buffer of file unless
 * the insert buffer is full. Sets file's status to InsertBufferFull if full.
 * ------------------------------------------------------------------------ *)

PROCEDURE InsertChar ( file : File; ch : CHAR ); (* Unread *)

(* ---------------------------------------------------------------------------
 * procedure ReadChars(file, buffer, charsRead)
 * ---------------------------------------------------------------------------
 * If the internal insert buffer of file is not empty, removes as many
 * characters from the insert buffer as will fit into out-parameter buffer
 * and copies them to out-parameter buffer.  If and once the internal insert
 * buffer is empty, reads contents starting at the current reading position
 * of file into out-parameter buffer until either the pen-ultimate index of
 * buffer is written or eof is reached. Out-parameter buffer is then termi-
 * nated with ASCII NUL. The number of chars copied is passed in charsRead.
 * ------------------------------------------------------------------------ *)

PROCEDURE ReadChars
  ( file : File; VAR buffer : ARRAY OF CHAR; VAR charsRead : CARDINAL );

(* ---------------------------------------------------------------------------
 * procedure ReadOctet(file, octet)
 * ---------------------------------------------------------------------------
 * If the internal insert buffer of file is not empty, removes the first
 * octet from the buffer and returns it in out-parameter octet. Otherwise,
 * if the internal insert buffer of file is empty, reads one octet at the
 * current reading position of file and passes it in octet unless the end
 * of file has been reached upon entry into ReadOctet.
 * ------------------------------------------------------------------------ *)

PROCEDURE ReadOctet ( file : File; VAR octet : Octet );

(* ---------------------------------------------------------------------------
 * procedure InsertOctet(file, octet)
 * ---------------------------------------------------------------------------
 * Inserts octet into the internal insert buffer of file unless
 * the insert buffer is full. Sets file's status to InsertBufferFull if full.
 * ------------------------------------------------------------------------ *)

PROCEDURE InsertOctet ( file : File; octet : Octet ); (* Unread *)

(* ---------------------------------------------------------------------------
 * procedure ReadOctets(file, buffer, octetsRead)
 * ---------------------------------------------------------------------------
 * If the internal insert buffer of file is not empty, removes as many octets
 * from the insert buffer as will fit into out-parameter buffer and copies
 * them to out-parameter buffer.  If and once the internal insert buffer is
 * empty, reads contents starting at the current reading position of file into
 * out-parameter buffer until either the ultimate index of buffer is written
 * or eof is reached. The number of octets copied is passed in octetsRead.
 * ------------------------------------------------------------------------ *)

PROCEDURE ReadOctets
  ( file : File; VAR buffer : ARRAY OF Octet; VAR octetsRead : CARDINAL );

(* Write operations *)

(* ---------------------------------------------------------------------------
 * procedure WriteChar(file, ch)
 * ---------------------------------------------------------------------------
 * Writes character ch to file at the current writing position.
 * ------------------------------------------------------------------------ *)

PROCEDURE WriteChar ( file : File; ch : CHAR );

(* ---------------------------------------------------------------------------
 * procedure WriteChars(file, buffer, charsWritten)
 * ---------------------------------------------------------------------------
 * Writes the contents of buffer up to and excluding the first ASCII NUL
 * character code to file at the current writing position. The number of
 * characters actually written is passed in charsWritten.
 * ------------------------------------------------------------------------ *)

PROCEDURE WriteChars
  ( file : File; buffer : ARRAY OF CHAR; VAR charsWritten : CARDINAL );

(* ---------------------------------------------------------------------------
 * procedure WriteOctet(file, octet)
 * ---------------------------------------------------------------------------
 * Writes one octet to file at the current writing position.
 * ------------------------------------------------------------------------ *)

PROCEDURE WriteOctet ( file : File; octet : Octet );

(* ---------------------------------------------------------------------------
 * procedure WriteOctets(file, buffer, octetsWritten)
 * ---------------------------------------------------------------------------
 * Writes the contents of buffer to file at the current writing position. The
 * number of octets actually written is passed in octetsWritten.
 * ------------------------------------------------------------------------ *)

PROCEDURE WriteOctets
  ( file : File; buffer : ARRAY OF BYTE; VAR octetsWritten : CARDINAL );

END BasicFileIO.
```

## Tabulator

```modula-2
DEFINITION MODULE Tabulator;

(* Tabulator width management *)

CONST
  Default = 0;
  MaxWidth = 8;

TYPE Width = CARDINAL [0..MaxWidth];


PROCEDURE width ( ) : Width;
PROCEDURE SetWidth ( value : Width );

END Tabulator.
```

## Newline

```modula-2
DEFINITION MODULE Newline;

(* Newline mode management *)

TYPE Mode = ( LF, CR, CRLF );

CONST Fallback = LF;

PROCEDURE mode ( ) : Mode;
PROCEDURE SetMode ( mode : Mode );

END Newline.
```

## RadixPoint

```modula-2
DEFINITION MODULE RadixPoint;

(* Radix point mode management *)

TYPE Mode = ( Comma, Period );

CONST Fallback = Period;

PROCEDURE mode ( ) : Mode;
PROCEDURE SetMode ( mode : Mode );

END RadixPoint.
```

## ConsoleIO

```
DEFINITION MODULE ConsoleIO;

FROM IOStatus IMPORT IOStatusT;

PROCEDURE WriteLn;
PROCEDURE WriteTab;

PROCEDURE Read ( VAR ch : CHAR );
PROCEDURE Write ( ch : CHAR );

PROCEDURE ReadString ( VAR str : ARRAY OF CHAR );
PROCEDURE WriteString ( str : ARRAY OF CHAR );

PROCEDURE lastStatus ( ) : IOStatusT;

END ConsoleIO.
```

## PervasiveIO

```modula-2
DEFINITION MODULE PervasiveIO;

IMPORT IOStatus+,
  StdIO+, CtrlIO,
  BoolIO+,
  CharIO+; UniCharIO+,
  CardinalIO+, LongCardIO+,
  IntegerIO+, LongIntIO+,
  RealIO+, LongRealIO+,
  CharArrIO+, UniCharArrIO+;

END PervasiveIO.
```

## CtrlIO

```
DEFINITION MODULE CtrlIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE WriteLn ( chan : IOChan );
PROCEDURE WriteTab ( chan : IOChan );

PROCEDURE StdWriteLn;
PROCEDURE StdWriteTab;

PROCEDURE lastStatus ( ) : IOStatusT;

END CtrlIO.
```

## BoolIO

```
DEFINITION MODULE BoolIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR bool : BOOLEAN; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; bool : BOOLEAN; VAR stat : IOStatusT );
PROCEDURE WriteF ( chan : IOChan; fmt : ARRAY OF CHAR; bool : BOOLEAN; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR bool : BOOLEAN; VAR stat : IOStatusT );
PROCEDURE StdWrite ( bool : BOOLEAN; VAR stat : IOStatusT );
PROCEDURE StdWriteF ( fmt : ARRAY OF CHAR; bool : BOOLEAN; VAR stat : IOStatusT );

END BoolIO.
```

## CharIO

```
DEFINITION MODULE CharIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR ch : CHAR; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; ch : CHAR; VAR stat : IOStatusT );
PROCEDURE WriteF ( chan : IOChan; fmt : ARRAY OF CHAR; ch : CHAR; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR ch : CHAR; VAR stat : IOStatusT );
PROCEDURE StdWrite ( ch : CHAR; VAR stat : IOStatusT );
PROCEDURE StdWriteF ( fmt : ARRAY OF CHAR; ch : CHAR; VAR stat : IOStatusT );

END CharIO.
```

## UniCharIO

## CharIO

```
DEFINITION MODULE UniCharIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR ch : UNICHAR; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; ch : UNICHAR; VAR stat : IOStatusT );
PROCEDURE WriteF ( chan : IOChan; fmt : ARRAY OF CHAR; ch : UNICHAR; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR ch : UNICHAR; VAR stat : IOStatusT );
PROCEDURE StdWrite ( ch : UNICHAR; VAR stat : IOStatusT );
PROCEDURE StdWriteF ( fmt : ARRAY OF CHAR; ch : UNICHAR; VAR stat : IOStatusT );

END UniCharIO.
```

## CardinalIO

```
DEFINITION MODULE CardinalIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR n : CARDINAL; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; n : CARDINAL; VAR stat : IOStatusT );
PROCEDURE WriteF ( chan : IOChan; fmt : ARRAY OF CHAR; n : CARDINAL; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR n : CARDINAL; VAR stat : IOStatusT );
PROCEDURE StdWrite ( n : CARDINAL; VAR stat : IOStatusT );
PROCEDURE StdWriteF ( fmt : ARRAY OF CHAR; n : CARDINAL; VAR stat : IOStatusT );

END CardinalIO.
```

## LongCardIO

```
DEFINITION MODULE LongCardIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR n : LONGCARD; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; n : LONGCARD; VAR stat : IOStatusT );
PROCEDURE WriteF ( chan : IOChan; fmt : ARRAY OF CHAR; n : LONGCARD; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR n : LONGCARD; VAR stat : IOStatusT );
PROCEDURE StdWrite ( n : LONGCARD; VAR stat : IOStatusT );
PROCEDURE StdWriteF ( fmt : ARRAY OF CHAR; n : LONGCARD; VAR stat : IOStatusT );

END LongCardIO.
```

## IntegerIO

```
DEFINITION MODULE IntegerIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR i : INTEGER; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; i : INTEGER; VAR stat : IOStatusT );
PROCEDURE WriteF ( chan : IOChan; fmt : ARRAY OF CHAR; i : INTEGER; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR i : INTEGER; VAR stat : IOStatusT );
PROCEDURE StdWrite ( i : INTEGER; VAR stat : IOStatusT );
PROCEDURE StdWriteF ( fmt : ARRAY OF CHAR; i : INTEGER; VAR stat : IOStatusT );

END IntegerIO.
```

## LongIntIO

```
DEFINITION MODULE LongIntIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR i : LONGINT; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; i : LONGINT; VAR stat : IOStatusT );
PROCEDURE WriteF ( chan : IOChan; fmt : ARRAY OF CHAR; i : LONGINT; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR i : LONGINT; VAR stat : IOStatusT );
PROCEDURE StdWrite ( i : LONGINT; VAR stat : IOStatusT );
PROCEDURE StdWriteF ( fmt : ARRAY OF CHAR; i : LONGINT; VAR stat : IOStatusT );

END LongIntIO.
```

## RealIO

```
DEFINITION MODULE RealIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR r : REAL; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; r : REAL; VAR stat : IOStatusT );
PROCEDURE WriteF ( chan : IOChan; fmt : ARRAY OF CHAR; r : REAL; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR r : REAL; VAR stat : IOStatusT );
PROCEDURE StdWrite ( r : REAL; VAR stat : IOStatusT );
PROCEDURE StdWriteF ( fmt : ARRAY OF CHAR; r : REAL; VAR stat : IOStatusT );

END RealIO.
```

## LongRealIO

```
DEFINITION MODULE LongRealIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR r : LONGREAL; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; r : LONGREAL; VAR stat : IOStatusT );
PROCEDURE WriteF ( chan : IOChan; fmt : ARRAY OF CHAR; r : LONGREAL; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR r : LONGREAL; VAR stat : IOStatusT );
PROCEDURE StdWrite ( r : LONGREAL; VAR stat : IOStatusT );
PROCEDURE StdWriteF ( fmt : ARRAY OF CHAR; r : LONGREAL; VAR stat : IOStatusT );

END LongRealIO.
```

## CharArrIO

```
DEFINITION MODULE CharArrIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR str : ARRAY OF CHAR; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; str : ARRAY OF CHAR; VAR stat : IOStatusT );
PROCEDURE WriteF
  ( chan : IOChan; fmt : ARRAY OF CHAR; str : ARRAY OF CHAR; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR str : ARRAY OF CHAR; VAR stat : IOStatusT );
PROCEDURE StdWrite ( str : ARRAY OF CHAR; VAR stat : IOStatusT );
PROCEDURE StdWriteF
  ( fmt : ARRAY OF CHAR; str : ARRAY OF CHAR; VAR stat : IOStatusT );

END CharArrIO.
```

## UniCharArrIO

```
DEFINITION MODULE UniCharArrIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR str : ARRAY OF UNICHAR; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; str : ARRAY OF UNICHAR; VAR stat : IOStatusT );
PROCEDURE WriteF
  ( chan : IOChan; fmt : ARRAY OF CHAR; str : ARRAY OF UNICHAR; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR str : ARRAY OF UNICHAR; VAR stat : IOStatusT );
PROCEDURE StdWrite ( str : ARRAY OF UNICHAR; VAR stat : IOStatusT );
PROCEDURE StdWriteF
  ( fmt : ARRAY OF CHAR; str : ARRAY OF UNICHAR; VAR stat : IOStatusT );

END UniCharArrIO.
```

## DictIO

```modula-2
DEFINITION MODULE DictIO;

(* Property List Reader/Writer *)

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;
FROM Dict IMPORT DictT;

PROCEDURE ReadNew ( chan : IOChan; VAR dict : DictT; VAR status : IOStatusT );

PROCEDURE Write ( chan : IOChan; dict : DictT; VAR status : IOStatusT );

PROCEDURE StdWrite ( dict : DictT; VAR status : IOStatusT );

END DictIO.
```

## MD5IO

```modula-2
DEFINITION MODULE MD5IO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;
FROM MD5 IMPORT Digest;

PROCEDURE Read ( chan : IOChan; VAR md5 : Digest; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; md5 : Digest; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR md5 : Digest; VAR stat : IOStatusT );
PROCEDURE StdWrite ( md5 : Digest; VAR stat : IOStatusT );

END MD5IO.
```

## SysTypeIO

```modula-2
DEFINITION MODULE SysTypeIO;

IMPORT IOStatus+, StdIO+;
IMPORT ByteIO+, WordIO+, AddressIO+;

END SysTypeIO.
```

## ByteIO

```
DEFINITION MODULE ByteIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR byte : BYTE; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; byte : BYTE; VAR stat : IOStatusT );
PROCEDURE WriteF ( chan : IOChan; fmt : ARRAY OF CHAR; byte : BYTE; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR byte : BYTE; VAR stat : IOStatusT );
PROCEDURE StdWrite ( byte : BYTE; VAR stat : IOStatusT );
PROCEDURE StdWriteF ( fmt : ARRAY OF CHAR; byte : BYTE; VAR stat : IOStatusT );

END ByteIO.
```

## WordIO

```
DEFINITION MODULE WordIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR word : WORD; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; word : WORD; VAR stat : IOStatusT );
PROCEDURE WriteF ( chan : IOChan; fmt : ARRAY OF CHAR; word : WORD; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR word : WORD; VAR stat : IOStatusT );
PROCEDURE StdWrite ( word : WORD; VAR stat : IOStatusT );
PROCEDURE StdWriteF ( fmt : ARRAY OF CHAR; word : WORD; VAR stat : IOStatusT );

END WordIO.
```

## AddressIO

```
DEFINITION MODULE AddressIO;

FROM StdIO IMPORT IOChan;
FROM IOStatus IMPORT IOStatusT;

PROCEDURE Read ( chan : IOChan; VAR adr : ADDRESS; VAR stat : IOStatusT );
PROCEDURE Write ( chan : IOChan; adr : ADDRESS; VAR stat : IOStatusT );
PROCEDURE WriteF ( chan : IOChan; fmt : ARRAY OF CHAR; adr : ADDRESS; VAR stat : IOStatusT );

PROCEDURE StdRead ( VAR adr : ADDRESS; VAR stat : IOStatusT );
PROCEDURE StdWrite ( adr : ADDRESS; VAR stat : IOStatusT );
PROCEDURE StdWriteF ( fmt : ARRAY OF CHAR; adr : ADDRESS; VAR stat : IOStatusT );

END AddressIO.
```

# Legacy API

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

## Byte_IO

```modula-2
DEFINITION MODULE Byte_IO;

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

END Byte_IO.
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

---

[« Chapter 4 : Library](/trijezdci/MOCKA/wiki/MOCKA-Manual-4-Library) | [Table of Contents](/trijezdci/MOCKA/wiki) | [Chapter 6 : Math Library »](/trijezdci/MOCKA/wiki/MOCKA-Manual-6-Math-Library)