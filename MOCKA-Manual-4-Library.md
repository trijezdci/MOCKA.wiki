# MOCKA Standard Library Definitions

## Modules

### Unix Interfaces

- [Arguments](#arguments)
- [Clock](#clock)
- [Curses](#curses)
- [Directory](#directory)
- [ErrNumbers](#errnumbers)
- [FileSystem](#filesystem)
- [OSEnv](#osenv)
- [Process](#process)
- [Signals](#signals)
- [Sockets](#sockets)
- [Threads](#threads)

### Low-Level Unix API
- [SysLib.bsd](#syslib.bsd)
- [SysLib.darwin](#syslib.darwin)
- [SysLib.linux](#syslib.linux)
- [libc](#libc)

### Internet & Web
- [DNS](#dns)
- [Curl](#curl)

### Databases
- [LMDB](#lmdb)
- [SQLite](#sqlite)

### Key/Value Store
- [Dict](#dict)
- [DictCodec](#dictcodec)
- [DictCodecType](#dictcodectype)
- [ASN1Codec](#asn1codec)
- [JSONCodec](#jsoncodec)
- [PlistCodec](#jsoncodec)
- [SExprCodec](#sexprcodec)
- [XMLPlistCodec](#xmlplistcodec)


### Memory Management
- [MemPools](#mempools)
- [Storage](#storage)

### Character Manipulation

- [Char](#char)
- [Unichar](#unichar)
- [Utf8](#utf8)
- [ISO646](#iso646)

### String Manipulation

- [CharArr](#chararr)
- [UniCharArr](#unichararr)
- [String](#string)
- [UniString](#unistring)
- [LocalizedString](#localizedstring)

### Number/String Conversion

- [NumConv](#numconv)
- [RealConv](#realconv)

### Miscellaneous
- [Exceptions](#exceptions)
- [Hash](#hash)
- [LongHash](#longhash)
- [MD5](#md5)
- [TclTk](#tcltk)

### Legacy API

- [Strings](#strings)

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

## Clock

```modula-2
DEFINITION MODULE Clock;

(* MOCKA Interface to Process CPU Time, Monotonic Timers & Wall Clock *)

(* ---------------------------------------------------------------------------
 * Status
 * ------------------------------------------------------------------------ *)

TYPE Status =
  ( Success,          (* Operation completed successfully *)
    Interrupted,      (* Sleep interrupted by a signal (EINTR) *)
    InvalidValue,     (* Out-of-range duration or unsupported clock *)
    Failure );        (* Underlying OS clock error *)

(* ---------------------------------------------------------------------------
 * Timespec
 * ------------------------------------------------------------------------ *)

TYPE Timespec = RECORD
  seconds     : INTEGER64;
  nanoseconds : CARDINAL32; (* 0 .. 999'999'999 *)
END; (* Timespec *)

(* ---------------------------------------------------------------------------
 * Legacy Process CPU Time (elapsed clock ticks since process start)
 * ------------------------------------------------------------------------ *)

PROCEDURE ResetClock;
PROCEDURE UserTime () : INTEGER32;
PROCEDURE SystemTime () : INTEGER32;
PROCEDURE ticksPerSecond () : CARDINAL32; (* sysconf(_SC_CLK_TCK) *)

(* ---------------------------------------------------------------------------
 * High-Resolution Monotonic Clock (CLOCK_MONOTONIC)
 * ------------------------------------------------------------------------ *)

PROCEDURE monotonicNanoseconds () : CARDINAL64;
PROCEDURE monotonicMilliseconds () : CARDINAL64;
PROCEDURE GetMonotonicTime ( VAR ts : Timespec; VAR status : Status );

(* ---------------------------------------------------------------------------
 * Wall-Clock Time (CLOCK_REALTIME, Unix Epoch 1970-01-01T00:00:00Z)
 * ------------------------------------------------------------------------ *)

PROCEDURE wallMilliseconds () : CARDINAL64;
PROCEDURE GetWallTime ( VAR ts : Timespec; VAR status : Status );

(* ---------------------------------------------------------------------------
 * High-Resolution Sleep (nanosleep wrapper)
 * ------------------------------------------------------------------------ *)

PROCEDURE SleepMilliseconds ( ms : CARDINAL32; VAR status : Status );
PROCEDURE SleepMicroseconds ( us : CARDINAL64; VAR status : Status );
PROCEDURE SleepNanoseconds ( ns : CARDINAL64; VAR status : Status );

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

## Directory

```modula-2
DEFINITION MODULE Directory;

(* POSIX Directory Enumeration & Traversal *)

(* ---------------------------------------------------------------------------
 * Status, Entry Kinds & Opaque Handle Types
 * ------------------------------------------------------------------------ *)

TYPE
  Status =
    ( Success,          (* Operation completed successfully *)
      FileNotFound,     (* Directory path does not exist *)
      NotADirectory,    (* Path exists but is not a directory *)
      PermissionDenied, (* Insufficient permissions to read directory *)
      BufferTooSmall,   (* Output buffer cannot hold entry name + NUL *)
      NoMoreEntries,    (* End of directory stream reached *)
      InvalidHandle,    (* NIL or closed DirStream handle *)
      InvalidHandler,   (* NIL callback procedure passed *)
      AllocationFailed, (* Memory allocation failed *)
      Failure );        (* Underlying OS error *)

  EntryKind =
    ( RegularFile,      (* Regular file (DT_REG) *)
      Directory,        (* Subdirectory (DT_DIR) *)
      SymLink,          (* Symbolic link (DT_LNK) *)
      Fifo,             (* Named pipe / FIFO (DT_FIFO) *)
      Socket,           (* Local domain socket (DT_SOCK) *)
      CharDevice,       (* Character special device (DT_CHR) *)
      BlockDevice,      (* Block special device (DT_BLK) *)
      Unknown );        (* Unknown or unsupported entry type *)

  DirStream; (* OPAQUE *) (* wraps POSIX DIR* pointer *)

  (* Callback invoked for each entry; return TRUE to continue, FALSE to stop *)
  EntryHandler = PROCEDURE ( (* name *) ARRAY OF CHAR,
                             (* kind *) EntryKind ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * Fetch-Entry Traversal (opendir, readdir, closedir)
 * ------------------------------------------------------------------------ *)

(* Opens directory at <path> for iteration, skips "." and ".." *)
PROCEDURE Open
  ( path       : ARRAY OF CHAR;
    VAR dir    : DirStream;
    VAR status : Status );

(* Reads the next NUL-terminated entry name and kind from <dir>.
   Sets <status> to NoMoreEntries when all entries have been read. *)
PROCEDURE ReadNext
  ( dir        : DirStream;
    VAR name   : ARRAY OF CHAR;
    VAR kind   : EntryKind;
    VAR status : Status );

(* Resets <dir> stream position back to the first entry (rewinddir) *)
PROCEDURE Rewind ( dir : DirStream; VAR status : Status );

(* Closes <dir> stream and passes NIL back in <dir> *)
PROCEDURE Close ( VAR dir : DirStream );

(* ---------------------------------------------------------------------------
 * Callback Traversal & Directory Count
 * ------------------------------------------------------------------------ *)

(* Invokes <action> for each entry in <path>, excluding "." and "..",
   until all entries have been visited or <action> returns FALSE. *)
PROCEDURE WithEntriesDo
  ( path        : ARRAY OF CHAR;
    action      : EntryHandler;
    VAR visited : CARDINAL32;
    VAR status  : Status );

(* Returns the number of entries in <path>, excluding "." and "..".
   Returns zero on failure. *)
PROCEDURE entryCount
  ( path       : ARRAY OF CHAR;
    VAR status : Status ) : CARDINAL32;

END Directory.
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

## FileSystem

```modula-2
DEFINITION MODULE FileSystem;

(* File System Access library *)

TYPE Status =
  ( Success,
    FileNotFound,
    PermissionDenied,
    BufferTooSmall,
    NotASymLink,
    AlreadyExists,
    NotEmpty,
    Failure );

TYPE Access = ( Read, Write, Execute );

TYPE AccessFlags = SET OF Access;

TYPE Permissions = RECORD
  owner, group, world : AccessFlags;
END;

TYPE Timestamp = RECORD
  year : CARDINAL [1970..9999];
  month : CARDINAL [1..12];
  day : CARDINAL [1..31];
  hour : CARDINAL [0..23];
  minute,
  second : CARDINAL [0..59];
  millisec : CARDINAL [0..999]
END;


(* Operations *)

PROCEDURE fileExists ( path : ARRAY OF CHAR ) : BOOLEAN;

PROCEDURE isRegularFile ( path : ARRAY OF CHAR ) : BOOLEAN;

PROCEDURE isDirectory ( path : ARRAY OF CHAR ) : BOOLEAN;

PROCEDURE isSymLink ( path : ARRAY OF CHAR ) : BOOLEAN;

PROCEDURE GetFileSize
  ( path : ARRAY OF CHAR; VAR size : LONGINT; VAR s : Status );

PROCEDURE GetPermissions
  ( path : ARRAY OF CHAR; VAR p : Permissions; VAR s : Status );

PROCEDURE GetCreationTimeStamp
  ( path : ARRAY OF CHAR; VAR ts : Timestamp; VAR s : Status );

PROCEDURE GetModificationTimeStamp
  ( path : ARRAY OF CHAR; VAR ts : Timestamp; VAR s : Status );

PROCEDURE CreateFile ( path : ARRAY OF CHAR; VAR s : Status );

PROCEDURE RemoveFile ( path : ARRAY OF CHAR; VAR s : Status );

PROCEDURE CreateDir ( path : ARRAY OF CHAR; VAR s : Status );

PROCEDURE RemoveDir ( path : ARRAY OF CHAR; VAR s : Status );

PROCEDURE CreateSymLink
  ( target, linkPath : ARRAY OF CHAR; VAR s : Status );

PROCEDURE RemoveSymLink
  ( path : ARRAY OF CHAR; VAR s : Status );

PROCEDURE ReadSymLink
  ( linkPath : ARRAY OF CHAR;
    VAR target : ARRAY OF CHAR; VAR s : Status );

PROCEDURE ResolvePath
  ( path : ARRAY OF CHAR;
    VAR resPath : ARRAY OF CHAR; VAR s : Status );

PROCEDURE CreateHardLink
  ( existingPath, newPath : ARRAY OF CHAR; VAR s : Status );

END FileSystem.
```

## OSEnv

```modula-2
DEFINITION MODULE OSEnv;

(* Host OS Environment & User Locale *)

CONST
  MaxOSNameLength    = 65;   (* POSIX.1-2001 utsname.sysname *)
  MaxPathnameLength  = 1024;
  CountryCodeLength  = 2;    (* ISO 3166-1 alpha-2 *)
  LanguageCodeLength = 2;    (* ISO 639-1 *)

TYPE Status =
  ( Success,
    BufferTooSmall,
    InvalidValue,
    NotFound,
    Failure );

  CountryCode  = ARRAY [0 .. CountryCodeLength] OF CHAR;
  LanguageCode = ARRAY [0 .. LanguageCodeLength] OF CHAR;

  Locale = RECORD
    language : LanguageCode; (* e.g. "de", "en", "ja"; "" if C/POSIX *)
    country  : CountryCode;  (* e.g. "CH", "US", "JP"; "" if C/POSIX *)
  END; (* Locale *)

(* Host OS & working directory *)
PROCEDURE GetOSName ( VAR uname : ARRAY OF CHAR; VAR status : Status );
PROCEDURE GetCWD ( VAR cwd : ARRAY OF CHAR; VAR status : Status );

(* User locale inspection & process environment export *)
PROCEDURE GetLocale ( VAR locale : Locale; VAR status : Status );
PROCEDURE SetLocale ( locale : Locale; VAR status : Status );

END OSEnv.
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

## DNS

```modula-2
DEFINITION MODULE DNS;

(* MOCKA Domain Name System Interface *)

FROM Sockets IMPORT Family;

(* ---------------------------------------------------------------------------
 * Constants & String Types
 * ------------------------------------------------------------------------ *)

CONST
  MaxDomainNameLength = 255; (* RFC 1035 maximum FQDN length *)
  MaxIPAddressLength  = 45;  (* INET6_ADDRSTRLEN - 1 (46 bytes with NUL) *)
  MaxTextRecordLength = 255; (* Single TXT character-string limit *)

TYPE
  DomainName = ARRAY [0 .. MaxDomainNameLength] OF CHAR;
  IPAddress  = ARRAY [0 .. MaxIPAddressLength] OF CHAR;
  TextRecord = ARRAY [0 .. MaxTextRecordLength] OF CHAR;

(* ---------------------------------------------------------------------------
 * Status & Resource Record Types
 * ------------------------------------------------------------------------ *)

TYPE
  Status =
    ( Success,          (* Resolution succeeded *)
      HostNotFound,     (* Domain name does not exist (NXDOMAIN / EAI_NONAME) *)
      NoData,           (* Valid domain name, but no records of requested type *)
      TryAgain,         (* Temporary name server failure (EAI_AGAIN / TRY_AGAIN) *)
      ServerFailure,    (* Non-recoverable name server failure (SERVFAIL) *)
      InvalidName,      (* Malformed hostname or IP address string *)
      NotSupported,     (* Address family or record type not supported *)
      BufferTooSmall,   (* Output buffer cannot hold resolved name or data *)
      AllocationFailed, (* Memory allocation failed *)
      Failure );        (* General underlying resolver error *)

  AddressRecord = RECORD
    family : Family;
    addr   : IPAddress;
  END;

  MXRecord = RECORD
    preference : CARDINAL16;
    exchange   : DomainName;
  END;

  SRVRecord = RECORD
    priority : CARDINAL16;
    weight   : CARDINAL16;
    port     : CARDINAL16;
    target   : DomainName;
  END;

(* ---------------------------------------------------------------------------
 * Forward & Reverse Host Resolution (getaddrinfo / getnameinfo)
 * ------------------------------------------------------------------------ *)

PROCEDURE ResolveHost
  ( hostname : ARRAY OF CHAR;
    family : Family;
    VAR addrs : ARRAY OF AddressRecord;
    VAR count : CARDINAL32;
    VAR status : Status );

PROCEDURE ResolveAddress
  ( ipAddr : ARRAY OF CHAR;
    VAR hostname : DomainName;
    VAR status : Status );

(* ---------------------------------------------------------------------------
 * Resource Record Queries (res_nquery / dn_expand)
 * ------------------------------------------------------------------------ *)

PROCEDURE QueryCanonicalName
  ( domain : ARRAY OF CHAR;
    VAR cname : DomainName;
    VAR status : Status );

PROCEDURE QueryNameServers
  ( domain : ARRAY OF CHAR;
    VAR servers : ARRAY OF DomainName;
    VAR count : CARDINAL32;
    VAR status : Status );

PROCEDURE QueryTextRecords
  ( domain : ARRAY OF CHAR;
    VAR records : ARRAY OF TextRecord;
    VAR count : CARDINAL32;
    VAR status : Status );

PROCEDURE QueryMX
  ( domain : ARRAY OF CHAR;
    VAR records : ARRAY OF MXRecord;
    VAR count : CARDINAL32;
    VAR status : Status );

PROCEDURE QuerySRV
  ( service : ARRAY OF CHAR; (* e.g. "_http._https://example.com" *)
    VAR records : ARRAY OF SRVRecord;
    VAR count : CARDINAL32;
    VAR status : Status );

END DNS.
```

## Curl

```modula-2
DEFINITION MODULE Curl;

(* MOCKA High-level Interface to libcurl *)

FROM SYSTEM IMPORT ADDRESS, BYTE;
FROM UniString IMPORT UniStringT;

(* ---------------------------------------------------------------------------
 * Status, HTTP Methods & Opaque Handle Types
 * ------------------------------------------------------------------------ *)

TYPE
  Status = (
    Success,             (* Operation completed successfully *)
    InvalidHandle,       (* NIL or uninitialized Session or HeaderList *)
    UnsupportedProtocol, (* URL scheme not supported by libcurl *)
    UrlMalformed,        (* Syntax error in URL *)
    ResolveFailed,       (* Could not resolve host or proxy *)
    ConnectionRefused,   (* Failed to connect to host or proxy *)
    TimedOut,            (* Operation timed out *)
    OutOfMemory,         (* Memory allocation failed *)
    EncodingError,       (* Invalid Unicode or UTF-8 sequence *)
    TransferFailed       (* General libcurl transfer or option error *)
  );

  Method = ( Get, Post, Put, Delete, Head, Patch );

  Session;     (* OPAQUE *)
  HeaderList;  (* OPAQUE *)

(* ---------------------------------------------------------------------------
 * Callback Function Signature for Streaming Write
 * ---------------------------------------------------------------------------
 * DataProc (chunkBytes, byteCount, userData) : bytesHandled
 * ------------------------------------------------------------------------ *)

  DataProc = PROCEDURE ( ARRAY OF BYTE, CARDINAL64, ADDRESS ) : CARDINAL64;

(* ---------------------------------------------------------------------------
 * Global & Session Lifecycle
 * ------------------------------------------------------------------------ *)

PROCEDURE Init ( VAR status : Status );
PROCEDURE Shutdown;

PROCEDURE Open ( VAR session : Session; VAR status : Status );
PROCEDURE Close ( VAR session : Session; VAR status : Status );
PROCEDURE Reset ( session : Session; VAR status : Status );

(* ---------------------------------------------------------------------------
 * Request Configuration (accepts both ARRAY OF CHAR and ARRAY OF UNICHAR)
 * ------------------------------------------------------------------------ *)

PROCEDURE SetUrl
  ( session : Session; url : ARRAY OF UNICHAR; VAR status : Status );
PROCEDURE SetMethod
  ( session : Session; method : Method; VAR status : Status );
PROCEDURE SetBodyText
  ( session : Session; body : ARRAY OF UNICHAR; VAR status : Status );
PROCEDURE SetBodyBytes
  ( session : Session;
    data : ARRAY OF BYTE; len : CARDINAL64; VAR status : Status );
PROCEDURE SetUserAgent
  ( session : Session; agent : ARRAY OF UNICHAR; VAR status : Status );
PROCEDURE SetTimeout
  ( session : Session; timeoutMs : CARDINAL; VAR status : Status );
PROCEDURE SetFollowRedirects
  ( session : Session;
    enable : BOOLEAN; maxRedirects : CARDINAL; VAR status : Status );
PROCEDURE SetVerifySSL
  ( session : Session; verifyPeer, verifyHost : BOOLEAN; VAR status : Status );

(* ---------------------------------------------------------------------------
 * HTTP Header List Management
 * ------------------------------------------------------------------------ *)

PROCEDURE NewHeaders ( VAR headers : HeaderList; VAR status : Status );
PROCEDURE AddHeader
  ( headers : HeaderList; line : ARRAY OF UNICHAR; VAR status : Status );
PROCEDURE SetHeaders
  ( session : Session; headers : HeaderList; VAR status : Status );
PROCEDURE FreeHeaders ( VAR headers : HeaderList );

(* ---------------------------------------------------------------------------
 * Execution & Response Capture
 * ------------------------------------------------------------------------ *)

PROCEDURE SetWriteCallback
  ( session : Session; cb : DataProc; userData : ADDRESS; VAR status : Status );
PROCEDURE Perform ( session : Session; VAR status : Status );

(* Convenience helpers: execute request and capture full response *)

PROCEDURE FetchString
  ( session : Session;
    VAR body : UniStringT; VAR httpCode : INTEGER; VAR status : Status );
PROCEDURE FetchBytes
  ( session : Session;
    VAR buf : ARRAY OF BYTE;
    VAR got : CARDINAL64; VAR httpCode : INTEGER; VAR status : Status );

(* ---------------------------------------------------------------------------
 * Transfer Inspection & Diagnostics
 * ------------------------------------------------------------------------ *)

PROCEDURE GetResponseCode
  ( session : Session; VAR httpCode : INTEGER; VAR status : Status );
PROCEDURE GetTotalTime
  ( session : Session; VAR seconds : LONGREAL; VAR status : Status );
PROCEDURE GetErrorMessage ( session : Session; VAR msg : ARRAY OF UNICHAR );

END Curl.
```

## LMDB

```modula-2
DEFINITION MODULE LMDB;

(* MOCKA Interface to liblmdb *)

FROM SYSTEM IMPORT ADDRESS, BYTE;

(* ---------------------------------------------------------------------------
 * Status, Flags & Cursor Operations
 * ------------------------------------------------------------------------ *)

TYPE
  Status =
    ( Success,          (* Operation completed successfully *)
      NotFound,         (* Key/data pair not found (MDB_NOTFOUND) *)
      KeyExists,        (* Key/data pair already exists (MDB_KEYEXIST) *)
      MapFull,          (* Environment mapsize limit reached (MDB_MAP_FULL) *)
      DbsFull,          (* Max named databases reached (MDB_DBS_FULL) *)
      ReadersFull,      (* Max concurrent readers reached (MDB_READERS_FULL) *)
      TxnFull,          (* Transaction has too many dirty pages (MDB_TXN_FULL) *)
      CursorFull,       (* Cursor stack limit reached (MDB_CURSOR_FULL) *)
      PageFull,         (* Page has not enough space (MDB_PAGE_FULL) *)
      MapResized,       (* Database contents grew beyond current mapsize *)
      Incompatible,     (* Operation and DB flags are incompatible *)
      BadTxn,           (* Transaction must abort, has child, or is invalid *)
      BadValSize,       (* Unsupported size of key/DB name/data *)
      PermissionDenied, (* Insufficient filesystem permissions *)
      InvalidHandle,    (* NIL or closed Env, Txn, Dbi, or Cursor *)
      BufferTooSmall,   (* Caller buffer cannot hold retrieved value *)
      AllocationFailed, (* Memory allocation failed *)
      Failure );        (* General or underlying OS/LMDB error *)

  EnvFlag =
    ( NoSubDir,         (* Path is a file rather than a directory *)
      ReadOnly,         (* Open environment in read-only mode *)
      NoMetaSync,       (* Flush system buffers to disk only once per txn *)
      NoSync,           (* Don't flush system buffers to disk when committing *)
      MapAsync,         (* Use asynchronous msync when WriteMap is used *)
      NoLock,           (* Don't use any locking (caller manages concurrency) *)
      NoReadAhead );    (* Turn off readahead *)
      
  EnvFlags = SET OF EnvFlag;

  DbFlag =
    ( ReverseKey,       (* Keys are strings to be compared in reverse order *)
      DupSort,          (* Duplicate keys may be used in the database *)
      IntegerKey,       (* Keys are binary integers in native byte order *)
      DupFixed,         (* Duplicate data items are fixed-size *)
      IntegerDup,       (* Duplicate data items are binary integers *)
      ReverseDup,       (* Duplicate data items compared in reverse order *)
      Create );         (* Create named database if it does not already exist *)
      
  DbFlags = SET OF DbFlag;

  PutFlag =
    ( NoOverwrite,      (* Enter new key/data pair only if key does not exist *)
      NoDupData,        (* Enter new key/data pair only if it doesn't exist *)
      Current,          (* Replace item at current cursor position *)
      Append,           (* Append key/data pair to end of database *)
      AppendDup );      (* Append duplicate data item to end of key's list *)
      
  PutFlags = SET OF PutFlag;

  CursorOp =
    ( First,            (* Position at first key/data item *)
      FirstDup,         (* Position at first data item of current key *)
      GetBoth,          (* Position at key/data pair *)
      GetBothRange,     (* Position at key, nearest data *)
      GetCurrent,       (* Return key/data at current cursor position *)
      GetMultiple,      (* Return up to a page of duplicate data items *)
      Last,             (* Position at last key/data item *)
      LastDup,          (* Position at last data item of current key *)
      Next,             (* Position at next data item *)
      NextDup,          (* Position at next data item of current key *)
      NextMultiple,     (* Return up to a page of duplicate data items *)
      NextNoDup,        (* Position at first data item of next key *)
      Prev,             (* Position at previous data item *)
      PrevDup,          (* Position at previous data item of current key *)
      PrevNoDup,        (* Position at last data item of previous key *)
      SetKey,           (* Position at specified key *)
      SetRange );       (* Position at first key >= specified key *)

  Env;    (* OPAQUE - MDB_env* *)
  Txn;    (* OPAQUE - MDB_txn* *)
  Dbi;    (* OPAQUE - MDB_dbi *)
  Cursor; (* OPAQUE - MDB_cursor* *)

  (* Zero-copy slice descriptor matching MDB_val *)
  Val = RECORD
    size : CARDINAL64;
    data : ADDRESS;
  END;

(* ---------------------------------------------------------------------------
 * Environment Management
 * ------------------------------------------------------------------------ *)

PROCEDURE OpenEnv
  ( path : ARRAY OF CHAR;
    flags : EnvFlags;
    mode : CARDINAL32;
    mapSize : CARDINAL64;
    maxDbs : CARDINAL32;
    VAR env : Env;
    VAR status : Status );

PROCEDURE SyncEnv ( env : Env; force : BOOLEAN; VAR status : Status );

PROCEDURE CloseEnv ( VAR env : Env );

(* ---------------------------------------------------------------------------
 * Transactions & Named Databases
 * ------------------------------------------------------------------------ *)

PROCEDURE BeginTxn
  ( env : Env;
    parent : Txn;
    readOnly : BOOLEAN;
    VAR txn : Txn;
    VAR status : Status );

PROCEDURE CommitTxn ( VAR txn : Txn; VAR status : Status );

PROCEDURE AbortTxn ( VAR txn : Txn );

PROCEDURE OpenDb
  ( txn : Txn;
    name : ARRAY OF CHAR; (* "" for default unnamed DB *)
    flags : DbFlags;
    VAR dbi : Dbi;
    VAR status : Status );

PROCEDURE DropDb
  ( txn : Txn;
    dbi : Dbi;
    deleteDb : BOOLEAN;
    VAR status : Status );

(* ---------------------------------------------------------------------------
 * Key/Value Operations (Byte Buffers & Zero-Copy Val Slices)
 * ------------------------------------------------------------------------ *)

PROCEDURE PutBytes
  ( txn : Txn;
    dbi : Dbi;
    key : ARRAY OF BYTE;
    keyLen : CARDINAL64;
    val : ARRAY OF BYTE;
    valLen : CARDINAL64;
    flags : PutFlags;
    VAR status : Status );

PROCEDURE GetBytes
  ( txn : Txn;
    dbi : Dbi;
    key : ARRAY OF BYTE;
    keyLen : CARDINAL64;
    VAR val : ARRAY OF BYTE;
    VAR actualLen : CARDINAL64;
    VAR status : Status );

(* Zero-copy lookup: returns pointer directly into memory-mapped page
   valid until transaction ends or next write operation *)
PROCEDURE GetVal
  ( txn : Txn;
    dbi : Dbi;
    key : Val;
    VAR val : Val;
    VAR status : Status );

PROCEDURE DeleteKey
  ( txn : Txn;
    dbi : Dbi;
    key : ARRAY OF BYTE;
    keyLen : CARDINAL64;
    VAR status : Status );

(* ---------------------------------------------------------------------------
 * Cursor Iteration
 * ------------------------------------------------------------------------ *)

PROCEDURE OpenCursor
  ( txn : Txn;
    dbi : Dbi;
    VAR cursor : Cursor;
    VAR status : Status );

PROCEDURE CursorGet
  ( cursor : Cursor;
    VAR key : Val;
    VAR val : Val;
    op : CursorOp;
    VAR status : Status );

PROCEDURE CursorPut
  ( cursor : Cursor;
    key : Val;
    val : Val;
    flags : PutFlags;
    VAR status : Status );

PROCEDURE CursorDelete
  ( cursor : Cursor;
    noDupData : BOOLEAN;
    VAR status : Status );

PROCEDURE CloseCursor ( VAR cursor : Cursor );

END LMDB.
```

## SQLite

```modula-2
DEFINITION MODULE SQLite; (* Embedded Relational SQL Database Engine *)

FROM SYSTEM IMPORT ADDRESS, BYTE;
FROM UniString IMPORT UniStringT;

(* ---------------------------------------------------------------------------
 * Status, Open Flags & Column Types
 * ------------------------------------------------------------------------ *)

TYPE
  Status =
    ( Success,          (* Operation completed successfully (SQLITE_OK) *)
      Row,              (* Step produced another result row (SQLITE_ROW) *)
      Done,             (* Step finished executing statement (SQLITE_DONE) *)
      Busy,             (* Database file is locked by another connection *)
      Locked,           (* Table in the database is locked *)
      ReadOnlyError,    (* Attempt to write a readonly database *)
      Constraint,       (* Abort due to constraint violation *)
      Mismatch,         (* Data type mismatch *)
      Misuse,           (* Library used incorrectly *)
      CantOpen,         (* Unable to open the database file *)
      Corrupt,          (* Database disk image is malformed *)
      NoMemory,         (* Memory allocation failed *)
      RangeError,       (* Parameter or column index out of range *)
      BufferTooSmall,   (* Caller buffer cannot hold retrieved text/blob *)
      InvalidHandle,    (* NIL or closed Database or Statement handle *)
      Failure );        (* General or underlying SQLite error *)

  OpenFlag =
    ( ReadOnly,         (* Open database in read-only mode *)
      ReadWrite,        (* Open database for reading and writing *)
      Create,           (* Create database file if it does not exist *)
      Memory,           (* Open an in-memory database *)
      NoMutex,          (* Multi-thread mode: no mutex on connection *)
      FullMutex );      (* Serialized mode: full mutex protection *)
  OpenFlags = SET OF OpenFlag;

  ColumnType =
    ( IntegerCol,       (* 64-bit signed integer (SQLITE_INTEGER) *)
      FloatCol,         (* 64-bit IEEE floating point (SQLITE_FLOAT) *)
      TextCol,          (* UTF-8 text string (SQLITE_TEXT) *)
      BlobCol,          (* Raw binary BLOB (SQLITE_BLOB) *)
      NullCol );        (* SQL NULL value (SQLITE_NULL) *)

  Database;  (* OPAQUE - sqlite3* *)
  Statement; (* OPAQUE - sqlite3_stmt* *)

(* ---------------------------------------------------------------------------
 * Database Connection Lifecycle & Direct Execution
 * ------------------------------------------------------------------------ *)

PROCEDURE Open
  ( path : ARRAY OF CHAR;
    flags : OpenFlags;
    VAR db : Database;
    VAR status : Status );

PROCEDURE Close ( VAR db : Database; VAR status : Status );

PROCEDURE SetBusyTimeout
  ( db : Database;
    timeoutMs : CARDINAL32;
    VAR status : Status );

(* Executes one or more SQL statements (DDL, BEGIN, COMMIT, PRAGMA) *)
PROCEDURE Execute
  ( db : Database;
    sql : ARRAY OF CHAR;
    VAR status : Status );

PROCEDURE GetLastError ( db : Database; VAR msg : ARRAY OF CHAR );

PROCEDURE lastInsertRowID ( db : Database ) : INTEGER64;

PROCEDURE rowsChanged ( db : Database ) : INTEGER32;

(* ---------------------------------------------------------------------------
 * Prepared Statements
 * ------------------------------------------------------------------------ *)

PROCEDURE Prepare
  ( db : Database;
    sql : ARRAY OF CHAR;
    VAR stmt : Statement;
    VAR status : Status );

PROCEDURE Step ( stmt : Statement; VAR status : Status );

PROCEDURE Reset ( stmt : Statement; VAR status : Status );

PROCEDURE ClearBindings ( stmt : Statement; VAR status : Status );

PROCEDURE Finalize ( VAR stmt : Statement; VAR status : Status );

PROCEDURE bindParameterCount ( stmt : Statement ) : CARDINAL32;

PROCEDURE bindParameterIndex
  ( stmt : Statement;
    name : ARRAY OF CHAR ) : CARDINAL32; (* 1-based; 0 if not found *)

(* ---------------------------------------------------------------------------
 * Parameter Binding (1-based parameter indices)
 * ------------------------------------------------------------------------ *)

PROCEDURE BindNull
  ( stmt : Statement;
    index : CARDINAL32;
    VAR status : Status );

PROCEDURE BindInt64
  ( stmt : Statement;
    index : CARDINAL32;
    val : INTEGER64;
    VAR status : Status );

PROCEDURE BindReal
  ( stmt : Statement;
    index : CARDINAL32;
    val : LONGREAL;
    VAR status : Status );

PROCEDURE BindText
  ( stmt : Statement;
    index : CARDINAL32;
    text : ARRAY OF CHAR;
    VAR status : Status );

PROCEDURE BindUniText
  ( stmt : Statement;
    index : CARDINAL32;
    text : UniStringT;
    VAR status : Status );

PROCEDURE BindBlob
  ( stmt : Statement;
    index : CARDINAL32;
    buf : ARRAY OF BYTE;
    len : CARDINAL32;
    VAR status : Status );

(* ---------------------------------------------------------------------------
 * Result Column Inspection & Extraction (0-based column indices)
 * ------------------------------------------------------------------------ *)

PROCEDURE columnCount ( stmt : Statement ) : CARDINAL32;

PROCEDURE columnType
  ( stmt : Statement;
    col : CARDINAL32 ) : ColumnType;

PROCEDURE columnBytes
  ( stmt : Statement;
    col : CARDINAL32 ) : CARDINAL32;

PROCEDURE GetColumnName
  ( stmt : Statement;
    col : CARDINAL32;
    VAR name : ARRAY OF CHAR;
    VAR status : Status );

PROCEDURE columnInt64
  ( stmt : Statement;
    col : CARDINAL32 ) : INTEGER64;

PROCEDURE columnReal
  ( stmt : Statement;
    col : CARDINAL32 ) : LONGREAL;

PROCEDURE GetColumnText
  ( stmt : Statement;
    col : CARDINAL32;
    VAR text : ARRAY OF CHAR;
    VAR status : Status );

PROCEDURE GetColumnUniText
  ( stmt : Statement;
    col : CARDINAL32;
    VAR text : UniStringT;
    VAR status : Status );

PROCEDURE GetColumnBlob
  ( stmt : Statement;
    col : CARDINAL32;
    VAR buf : ARRAY OF BYTE;
    VAR actualLen : CARDINAL32;
    VAR status : Status );

END SQLite.
```

## Dict

```modula-2
DEFINITION MODULE Dict;

(* Property Dictionary *)

FROM SYSTEM IMPORT BYTE;
FROM UniString IMPORT UniStringT;

TYPE Status =
  ( Success,
    FileNotFound,
    SyntaxError,
    TypeMismatch,
    KeyNotFound,
    IndexOutOfBounds,
    InvalidHandler,
    IOError,
    AllocationFailed );

TYPE NodeKind =
  ( DictNode,
    ArrayNode,
    StringNode,
    BoolNode,
    IntNode,
    RealNode,
    DataNode,
    NullNode );

TYPE Node; (* OPAQUE *)


TYPE EntryHandler = PROCEDURE
  ( (* key *) ARRAY OF CHAR, (* val *) Node ) : BOOLEAN;


(* Lifecycle & Reference Counting *)

PROCEDURE new ( VAR status : Status ) : Node;
PROCEDURE Retain ( VAR node : Node );
PROCEDURE Release ( VAR node : Node );

(* Introspection *)

PROCEDURE kind ( node : Node ) : NodeKind;
PROCEDURE count ( node : Node ) : CARDINAL;

(* Dictionary Operations *)

PROCEDURE valueForKey
  ( dict : Node; key : ARRAY OF CHAR; VAR status : Status ) : Node;
PROCEDURE SetValueForKey
  ( dict : Node; key : ARRAY OF CHAR; val : Node; VAR status : Status );
PROCEDURE RemoveValueForKey
  ( dict : Node; key : ARRAY OF CHAR; VAR status : Status );

(* Array Operations *)

PROCEDURE newArray ( VAR status : Status ) : Node;
PROCEDURE elementAtIndex
  ( array : Node; index : CARDINAL; VAR status : Status ) : Node;
PROCEDURE AppendElement ( array : Node; elem : Node; VAR status : Status );
PROCEDURE RemoveElementAtIndex
  ( array : Node; index : CARDINAL; VAR status : Status );

(* Other Node Constructors *)

PROCEDURE newString ( str : UniStringT; VAR status : Status ) : Node;
PROCEDURE newBool ( val : BOOLEAN; VAR status : Status ) : Node;
PROCEDURE newInt ( val : LONGINT; VAR status : Status ) : Node;
PROCEDURE newReal ( val : LONGREAL; VAR status : Status ) : Node;
PROCEDURE newData
  ( buf : ARRAY OF BYTE; len : CARDINAL; VAR status : Status ) : Node;
PROCEDURE newNull ( VAR status : Status ) : Node;

(* Scalar Retrievers *)

PROCEDURE boolValue ( node : Node; VAR status : Status ) : BOOLEAN;
PROCEDURE intValue ( node : Node; VAR status : Status ) : LONGINT;
PROCEDURE realValue ( node : Node; VAR status : Status ) : LONGREAL;
PROCEDURE stringValue ( node : Node; VAR status : Status ) : UniStringT;
PROCEDURE GetData
 ( node : Node;
   VAR buf : ARRAY OF BYTE; VAR len : CARDINAL; VAR status : Status );

(* Iterator *)

PROCEDURE WithEntriesDo
  ( dict : Node;
    action : EntryHandler;
    VAR status : Status );


END Dict.
```

## DictCodec

```modula-2
DEFINITION MODULE DictCodec;

(* Codec Registry and Dispatch Manager for Dict *)

FROM SYSTEM IMPORT BYTE;
FROM Dict IMPORT Node;
FROM DictCodecType IMPORT Status, Class, Retriever;
FROM UniString IMPORT UniStringT;

(* registry capacity *)

CONST MaxCodecs = 16;

(* codec iteration handler *)

TYPE ActionHandler = PROCEDURE
  ( (* name   *) ARRAY OF CHAR,
    (* suffix *) ARRAY OF CHAR,
    (* class  *) Class ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * Codec Registration
 * ------------------------------------------------------------------------ *)

(* codec registration *)

PROCEDURE Register
  ( name      : ARRAY OF CHAR;
    suffix    : ARRAY OF CHAR;
    class     : Class;
    retriever : Retriever;
    VAR status : Status );

(* codec removal *)

PROCEDURE Remove
  ( name : ARRAY OF CHAR;
    VAR status : Status );

(* registration count *)

PROCEDURE count () : CARDINAL;

(* registration status query for codec *)

PROCEDURE isRegistered ( name : ARRAY OF CHAR ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * Codec Activation
 * ------------------------------------------------------------------------ *)

(* codec activation *)

PROCEDURE SetCurrent
  ( name : ARRAY OF CHAR;
    VAR status : Status );

(* active codec query *)

PROCEDURE current ( VAR name : ARRAY OF CHAR ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * Codec Inspection
 * ------------------------------------------------------------------------ *)

(* class query for codec *)

PROCEDURE classFor
  ( name : ARRAY OF CHAR;
    VAR class : Class;
    VAR status : Status );

(* file suffix query for codec *)

PROCEDURE suffixFor
  ( name   : ARRAY OF CHAR;
    VAR suffix : ARRAY OF CHAR;
    VAR status : Status );

(* iteration over all registered codecs *)

PROCEDURE WithCodecsDo ( action : ActionHandler );

(* ---------------------------------------------------------------------------
 * Memory Based Encoding & Decoding
 * ---------------------------------------------------------------------------
 * When "" is passed for format, the currently active codec will be used.
 * ------------------------------------------------------------------------ *)

PROCEDURE requiredLength
  ( root : Node;
    format : ARRAY OF CHAR;
    VAR status : Status ) : CARDINAL64;

PROCEDURE DecodeBytes
  ( data : ARRAY OF BYTE;
    byteLen : CARDINAL64;
    format : ARRAY OF CHAR;
    VAR root : Node;
    VAR status : Status );

PROCEDURE EncodeBytes
  ( root : Node;
    format : ARRAY OF CHAR;
    VAR buf : ARRAY OF BYTE;
    VAR bytesWritten : CARDINAL64;
    VAR status : Status );

PROCEDURE DecodeString
  ( text : UniStringT;
    format : ARRAY OF CHAR;
    VAR root : Node;
    VAR status : Status );

PROCEDURE EncodeString
  ( root : Node;
    format : ARRAY OF CHAR;
    VAR text : UniStringT;
    VAR status : Status );

(* ---------------------------------------------------------------------------
 * File Based Encoding & Decoding
 * ---------------------------------------------------------------------------
 * When "" is passed for format, the currently active codec will be used.
 * ------------------------------------------------------------------------ *)

PROCEDURE ReadFile
  ( path : ARRAY OF CHAR;
    format : ARRAY OF CHAR;
    VAR root : Node;
    VAR status : Status );

PROCEDURE WriteFile
  ( path : ARRAY OF CHAR;
    root : Node;
    format : ARRAY OF CHAR;
    VAR status : Status );

END DictCodec.
```

## DictCodecType

```modula-2
DEFINITION MODULE DictCodecType;

(* Status, Class and Handler Types for Dict Codecs *)

FROM SYSTEM IMPORT BYTE;
FROM Dict IMPORT Node;

(* ---------------------------------------------------------------------------
 * Codec Status
 * ------------------------------------------------------------------------ *)

TYPE Status =
  ( Success,            (* Operation completed successfully *)
    UnknownFormat,      (* Format not found in catalog or not registered *)
    AlreadyRegistered,  (* Codec is already registered *)
    RegistryFull,       (* Maximum number of registered codecs reached *)
    InvalidFormat,      (* Empty or malformed format identifier *)
    InvalidHandler,     (* NIL handler returned by codec retriever *)
    SyntaxError,        (* Input data is malformed for target format *)
    TypeMismatch,       (* Dict node kind or codec class unsupported *)
    FileNotFound,       (* Input file does not exist *)
    IOError,            (* File read or write error *)
    InsufficientBuffer, (* Caller byte buffer cannot hold encoded output *)
    AllocationFailed,   (* Memory allocation failed *)
    Failure );          (* General codec or underlying OS error *)

(* ---------------------------------------------------------------------------
 * Codec Class
 * ------------------------------------------------------------------------ *)

TYPE Class =
  ( Text,               (* Codec emits UTF-8 text with indentation *)
    Binary );           (* Codec emits packed binary data *)

(* ---------------------------------------------------------------------------
 * Codec Decoding Handler
 * ---------------------------------------------------------------------------
 * Decoding handlers decode UTF-8 bytes or binary data into a newly allocated
 * and retained Dict.Node tree and pass status back.
 * ------------------------------------------------------------------------ *)

TYPE Decoder = PROCEDURE
  ( (* data      *) ARRAY OF BYTE,
    (* byteLen   *) CARDINAL64,
    VAR (* root  *) Node,
    VAR (* status*) Status );

(* ---------------------------------------------------------------------------
 * Codec Encoding Handler
 * ---------------------------------------------------------------------------
 * Encoding handlers encode a Dict.Node tree into a caller-supplied buffer.
 * Sets bytesWritten to the number of bytes written on Success.
 * If the buffer is too small, passes back InsufficientBuffer.
 * ------------------------------------------------------------------------ *)

TYPE Encoder = PROCEDURE
  ( (* root             *) Node,
    VAR (* buf          *) ARRAY OF BYTE,
    VAR (* bytesWritten *) CARDINAL64,
    VAR (* status       *) Status );

(* ---------------------------------------------------------------------------
 * Codec Encoding Result Length Query Handler
 * ---------------------------------------------------------------------------
 * Length query handlers compute the exact byte count required to encode
 * Dict.Node into a buffer and return it, passing status back in status.
 * ------------------------------------------------------------------------ *)

TYPE LenQuery = PROCEDURE
  ( (* root       *) Node,
    VAR (* status *) Status ) : CARDINAL64;

(* ---------------------------------------------------------------------------
 * Codec Handler Retriever
 * ------------------------------------------------------------------------ *)

TYPE Retriever = PROCEDURE
  ( VAR (* encoder  *) Encoder,
    VAR (* decoder  *) Decoder,
    VAR (* lenQuery *) LenQuery,
    VAR (* status   *) Status );

END DictCodecType.
```

## ASN1Codec

```modula-2
DEFINITION MODULE ASN1Codec;

(* ASN.1 DER Binary Codec for Dict *)

IMPORT DictCodecType;

CONST
  Name   = "ASN.1";
  Suffix = "der";
  Class  = DictCodecType.Binary;

PROCEDURE GetHandlers
  ( VAR encoder  : DictCodecType.Encoder;
    VAR decoder  : DictCodecType.Decoder;
    VAR lenQuery : DictCodecType.LenQuery;
    VAR status   : DictCodecType.Status );

END ASN1Codec.
```

## JSONCodec

```modula-2
DEFINITION MODULE JSONCodec;

(* RFC 8259 JSON Codec for Dict *)

IMPORT DictCodecType;

CONST
  Name   = "JSON";
  Suffix = "json";
  Class  = DictCodecType.Text;

PROCEDURE GetHandlers
  ( VAR encoder  : DictCodecType.Encoder;
    VAR decoder  : DictCodecType.Decoder;
    VAR lenQuery : DictCodecType.LenQuery;
    VAR status   : DictCodecType.Status );

END JSONCodec.
```

## PlistCodec

```modula-2
DEFINITION MODULE PlistCodec;

(* Modula-2 Property List Codec *)

IMPORT DictCodecType;

CONST
  Name   = "Plist";
  Suffix = "plist";
  Class  = DictCodecType.Text;

PROCEDURE GetHandlers
  ( VAR encoder  : DictCodecType.Encoder;
    VAR decoder  : DictCodecType.Decoder;
    VAR lenQuery : DictCodecType.LenQuery;
    VAR status   : DictCodecType.Status );

END PlistCodec.
```

## SExprCodec

```modula-2
DEFINITION MODULE SExprCodec;

(* S-Expression Codec for Dict *)

IMPORT DictCodecType;

CONST
  Name   = "S-Expr";
  Suffix = "sxpr";
  Class  = DictCodecType.Text;

PROCEDURE GetHandlers
  ( VAR encoder  : DictCodecType.Encoder;
    VAR decoder  : DictCodecType.Decoder;
    VAR lenQuery : DictCodecType.LenQuery;
    VAR status   : DictCodecType.Status );

END SExprCodec.
```

## XMLPlistCodec

```modula-2
DEFINITION MODULE XMLPlistCodec;

(* Apple PLIST 1.0 XML Codec for Dict *)

IMPORT DictCodecType;

CONST
  Name   = "XML-Plist";
  Suffix = "xml";
  Class  = DictCodecType.Text;

PROCEDURE GetHandlers
  ( VAR encoder  : DictCodecType.Encoder;
    VAR decoder  : DictCodecType.Decoder;
    VAR lenQuery : DictCodecType.LenQuery;
    VAR status   : DictCodecType.Status );

END XMLPlistCodec.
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

## Char

```modula-2
DEFINITION MODULE Char;

(* Character tests and conversions *)

(* Tests *)

PROCEDURE isControl ( ch : CHAR ) : BOOLEAN;
(* Returns TRUE if ch is a control code, otherwise FALSE. *)

PROCEDURE isDigit ( ch : CHAR ) : BOOLEAN;
(* Returns TRUE if ch is a digit, otherwise FALSE. *)

PROCEDURE isAtoF ( ch : CHAR ) : BOOLEAN;
(* Returns TRUE if ch is a base-16 digit, otherwise FALSE. *)

PROCEDURE isLetter ( ch : CHAR ) : BOOLEAN;
(* Returns TRUE if ch is a letter, otherwise FALSE. *)

PROCEDURE isUpper ( ch : CHAR ) : BOOLEAN;
(* Returns TRUE if ch is an uppercase letter, otherwise FALSE. *)

PROCEDURE isLower ( ch : CHAR ) : BOOLEAN;
(* Returns TRUE if ch is a lowercase letter, otherwise FALSE. *)

PROCEDURE isAlphaNum ( ch : CHAR ) : BOOLEAN;
(* Returns TRUE if ch is alpha-numeric, otherwise FALSE. *)

PROCEDURE isPrintable ( ch : CHAR ) : BOOLEAN;
(* Returns TRUE if ch is printable, otherwise FALSE. *)

PROCEDURE isQuotable ( ch : CHAR ) : BOOLEAN;
(* Returns TRUE if ch is quotable, otherwise FALSE. *)

PROCEDURE isEscapable ( ch : CHAR ) : BOOLEAN;
(* Returns TRUE if ch is escapable, otherwise FALSE. *)

(* Conversions *)

PROCEDURE toUpper ( ch : CHAR ) : CHAR;
(* Returns the uppercase equivalent of ch if ch is a lowercase letter.
   Otherwise returns ch. *)

PROCEDURE ToUpper ( VAR ch : CHAR );
(* Replaces ch with its uppercase equivalent if ch is a lowercase letter. *)

PROCEDURE toLower ( ch : CHAR ) : CHAR;
(* Returns the lowercase equivalent of ch if ch is an uppercase letter.
   Otherwise returns ch. *)

PROCEDURE ToLower ( VAR ch : CHAR );
(* Replaces ch with its lowercase equivalent if ch is a uppercase letter. *)

END Char.
```

## Unichar

```modula-2
DEFINITION MODULE Unichar;

(* Character tests and conversions *)

(* Tests *)

PROCEDURE isControl ( ch : UNICHAR ) : BOOLEAN;
(* Returns TRUE if ch is a control code, otherwise FALSE. *)

PROCEDURE isDigit ( ch : UNICHAR ) : BOOLEAN;
(* Returns TRUE if ch is a digit, otherwise FALSE. *)

PROCEDURE isAtoF ( ch : UNICHAR ) : BOOLEAN;
(* Returns TRUE if ch is a base-16 digit, otherwise FALSE. *)

PROCEDURE isLetter ( ch : UNICHAR ) : BOOLEAN;
(* Returns TRUE if ch is a letter, otherwise FALSE. *)

PROCEDURE isUpper ( ch : UNICHAR ) : BOOLEAN;
(* Returns TRUE if ch is an uppercase letter, otherwise FALSE. *)

PROCEDURE isLower ( ch : UNICHAR ) : BOOLEAN;
(* Returns TRUE if ch is a lowercase letter, otherwise FALSE. *)

PROCEDURE isAlphaNum ( ch : UNICHAR ) : BOOLEAN;
(* Returns TRUE if ch is alpha-numeric, otherwise FALSE. *)

PROCEDURE isPrintable ( ch : UNICHAR ) : BOOLEAN;
(* Returns TRUE if ch is printable, otherwise FALSE. *)

PROCEDURE isQuotable ( ch : UNICHAR ) : BOOLEAN;
(* Returns TRUE if ch is quotable, otherwise FALSE. *)

PROCEDURE isEscapable ( ch : UNICHAR ) : BOOLEAN;
(* Returns TRUE if ch is escapable, otherwise FALSE. *)

(* Conversions *)

PROCEDURE toUpper ( ch : UNICHAR ) : UNICHAR;
(* Returns the uppercase equivalent of ch if ch is a lowercase letter.
   Otherwise returns ch. *)

PROCEDURE ToUpper ( VAR ch : UNICHAR );
(* Replaces ch with its uppercase equivalent if ch is a lowercase letter. *)

PROCEDURE toLower ( ch : UNICHAR ) : UNICHAR;
(* Returns the lowercase equivalent of ch if ch is an uppercase letter.
   Otherwise returns ch. *)

PROCEDURE ToLower ( VAR ch : UNICHAR );
(* Replaces ch with its lowercase equivalent if ch is a uppercase letter. *)

END Unichar.
```

## Utf8

```modula-2
DEFINITION MODULE Utf8;

(* Maximum UTF8 Length *)

CONST MaxUTF8Length = 4; (* RFC 3629 *)

(* UTF8 Type *)

TYPE UTF8 = RECORD
  length : CARDINAL;
  octet : ARRAY [0 .. MaxUTF8Length-1] OF Octet
END; (* UTF8 *)

TYPE Octet = CARDINAL [0..255];

(* ---------------------------------------------------------------------------
 * function decode( utf8 )
 * ---------------------------------------------------------------------------
 * Decodes a UTF8 octet sequence and returns the corresponding UNICHAR value
 * ------------------------------------------------------------------------ *)

PROCEDURE decode ( VAR (* CONST *) utf8 : UTF8 ) : UNICHAR;

(* ---------------------------------------------------------------------------
 * procedure Encode( cp, utf8 )
 * ---------------------------------------------------------------------------
 * Encodes a UNICHAR value, passes back the corresponding UTF8 octet sequence
 * ------------------------------------------------------------------------ *)

PROCEDURE Encode ( cp : UNICHAR; VAR utf8 : UTF8 );

END Utf8.
```

## ISO646

```modula-2
DEFINITION MODULE ISO646;

(* Mnemonics for 7-bit ISO-646 code points *)

(* Control Codes *)

CONST
  NUL = CHR(0);   (* 0u0 *)
  SOH = CHR(1);   (* 0u01 *)
  STX = CHR(2);   (* 0u02 *)
  ETX = CHR(3);   (* 0u03 *)
  EOT = CHR(4);   (* 0u04 *)
  ENQ = CHR(5);   (* 0u05 *)
  ACK = CHR(6);   (* 0u06 *)
  BEL = CHR(7);   (* 0u07 *)
  BS  = CHR(8);   (* 0u08 *)
  HT  = CHR(9);   (* 0u09 *)
  LF  = CHR(10);  (* 0u0A *)
  VT  = CHR(11);  (* 0u0B *)
  FF  = CHR(12);  (* 0u0C *)
  CR  = CHR(13);  (* 0u0D *)
  SO  = CHR(14);  (* 0u0E *)
  SI  = CHR(15);  (* 0u0F *)
  DLE = CHR(16);  (* 0u10 *)
  DC1 = CHR(17);  (* 0u11 *)
  DC2 = CHR(18);  (* 0u12 *)
  DC3 = CHR(19);  (* 0u13 *)
  DC4 = CHR(20);  (* 0u14 *)
  NAK = CHR(21);  (* 0u15 *)
  SYN = CHR(22);  (* 0u16 *)
  ETB = CHR(23);  (* 0u17 *)
  CAN = CHR(24);  (* 0u18 *)
  EM  = CHR(25);  (* 0u19 *)
  SUB = CHR(26);  (* 0u1A *)
  ESC = CHR(27);  (* 0u1B *)
  FS  = CHR(28);  (* 0u1C *)
  GS  = CHR(29);  (* 0u1D *)
  RS  = CHR(30);  (* 0u1E *)
  US  = CHR(31);  (* 0u1F *)
  DEL = CHR(127); (* 0u7F *)

(* Whitespace *)

  SP = CHR(32);  (* 0u20 *)

(* Non-Alphanumeric *)
  
  EXCLAMATION  = CHR(33);  (* ! *)
  DOUBLEQUOTE  = CHR(34);  (* " *)
  OCTOTHORPE   = CHR(35);  (* # *)
  DOLLAR       = CHR(36);  (*_$_*)
  PERCENT      = CHR(37);  (* % *)
  AMPERSAND    = CHR(38);  (* & *)
  SINGLEQUOTE  = CHR(39);  (* ' *)
  LEFTPAREN    = CHR(40);  (* ( *)
  RIGHTPAREN   = CHR(41);  (* ) *)
  ASTERISK     = CHR(42);  (* * *)
  PLUS         = CHR(43);  (* + *)
  COMMA        = CHR(44);  (* , *)
  MINUS        = CHR(45);  (* - *)
  FULLSTOP     = CHR(46);  (* . *)
  SOLIDUS      = CHR(47);  (* / *)
  COLON        = CHR(58);  (* : *)
  SEMICOLON    = CHR(59);  (* ; *)
  LESS         = CHR(60);  (* < *)
  EQUAL        = CHR(61);  (* = *)
  GREATER      = CHR(62);  (* > *)
  QUESTIONMARK = CHR(63);  (* ? *)
  ATSIGN       = CHR(64);  (* @ *)
  LEFTBRACKET  = CHR(91);  (* [ *)
  BACKSLASH    = CHR(92);  (* \ *)
  RIGHTBRACKET = CHR(93);  (* ] *)
  CARET        = CHR(94);  (* ^ *)
  LOWLINE      = CHR(95);  (* _ *)
  BACKQUOTE    = CHR(96);  (* ` *)
  LEFTBRACE    = CHR(123); (* { *)
  VERTICALBAR  = CHR(124); (* | *)
  RIGHTBRACE   = CHR(125); (* } *)
  TILDE        = CHR(126); (* ~ *)

(* Aliases *)

  NEWLINE    = LF;
  TAB        = HT;
  TABULATOR  = HT;
  SPACE      = SP;
  APOSTROPHE = SINGLEQUOTE;
  PERIOD     = FULLSTOP;
  SLASH      = SOLIDUS;
  EQUALS     = EQUAL;
  LPAREN     = LEFTPAREN;
  RPAREN     = RIGHTPAREN;
  LBRACKET   = LEFTBRACKET;
  RBRACKET   = RIGHTBRACKET;
  LBRACE     = LEFTBRACE;
  RBRACE     = RIGHTBRACE;

END ISO646.
```

## CharArr

```modula-2
DEFINITION MODULE CharArr;

(* Character Array String Handling *)

FROM Collections IMPORT Status, Ordering;

(* ---------------------------------------------------------------------------
 * function:  CharArr.lastStatus()
 * ---------------------------------------------------------------------------
 *
 * Returns the status of the last operation within CharArr. *)

PROCEDURE lastStatus () : Status;

(* ---------------------------------------------------------------------------
 * procedure:  CharArr.CopyChars( chrArr, buffer )
 * ---------------------------------------------------------------------------
 *
 * Copies character array <chrArr> into <buffer> and adds a NUL terminator.
 * Fails if the capacity of <buffer> is insufficient to hold all characters of
 * <chrArr> and the NUL terminator.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE CopyChars ( chrArr : ARRAY OF CHAR;
                  VAR buffer : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * procedure:  CharArr.CopySlice( chrArr, start, end, buffer )
 * ---------------------------------------------------------------------------
 *
 * Copies slice [start..end] from <chrArr> into <buffer> adding a trailing NUL
 * terminator.  Fails if <start> is greater than <end>, or if the capacity of
 * <buffer> is insufficient to hold the slice and the NUL terminator.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE CopySlice ( chrArr : ARRAY OF CHAR;
                      start,
                      end    : CARDINAL;
                  VAR buffer : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * function:  CharArr.isEq( chrArr1, chrArr2 )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the character arrays <chrArr1> and <chrArr2> match>. *)

PROCEDURE isEq ( chrArr1, chrArr2 : ARRAY OF CHAR ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * function:  CharArr.rank( chrArr1, chrArr2 )
 * ---------------------------------------------------------------------------
 *
 * Returns the rank of <chrArr1> relative to <chrArr2> after comparing them
 * using the prevailing collation order setting in module Collation. *)

PROCEDURE rank ( chrArr1, chrArr2 : ARRAY OF CHAR ) : Ordering;

(* ---------------------------------------------------------------------------
 * function:  CharArr.TrimWhitespace( chrArr )
 * ---------------------------------------------------------------------------
 *
 * Removes leading and trailing whitespae from <chrArr>. *)

PROCEDURE TrimWhitespace ( VAR chrArr : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * function:  CharArr.CollapseWhitespace( chrArr )
 * ---------------------------------------------------------------------------
 *
 * Removes leading, trailing whitespace from <chrArr> and collapses sequences
 * of consecutive whitespace into a single whitespace within <chrArr>. *)

PROCEDURE CollapseWhitespace ( VAR chrArr : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * procedure:  CharArr.AppendChars( chrArr, chars, status )
 * ---------------------------------------------------------------------------
 *
 * Appends <chars> to <chrArr>.  Fails if the operation would exceed the
 * capacity of <chrArr>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE AppendChars ( VAR chrArr : ARRAY OF CHAR;
                            chars  : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * procedure:  CharArr.InsertChars( chrArr, index, chars )
 * ---------------------------------------------------------------------------
 *
 * Inserts <chars> at index <index> in <chrArr>.  Fails if index is equal or
 * greater than the length of <chrArr>, or if the operation would exceed the
 * capacity of <chrArr>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE InsertChars ( VAR chrArr : ARRAY OF CHAR;
                            index  : CARDINAL;
                            chars  : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * procedure:  CharArr.ReplaceChars( chrArr, index, chars )
 * ---------------------------------------------------------------------------
 *
 * Replaces <chars> with an equal number of characters stored at index <index>
 * in <chrArr>.  Fails if index is equal or greater than the length of
 * <chrArr>, or if the operation would exceed the capacity of <chrArr>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE ReplaceChars ( VAR chrArr : ARRAY OF CHAR;
                         index  : CARDINAL;
                         chars  : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * procedure:  CharArr.RemoveChars( chrArr, start, end )
 * ---------------------------------------------------------------------------
 *
 * Removes characters from start index <start> to end index <end> in <chrArr>.
 * Fails if <start> or <end> is equal or greater than the length of <chrArr>,
 * or if <start> is greater than <end>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE RemoveChars ( VAR chrArr : ARRAY OF CHAR;
                            start,
                            end    : CARDINAL );

(* ---------------------------------------------------------------------------
 * procedure:  CharArr.Concat2( chrArr1, chrArr2, target )
 * ---------------------------------------------------------------------------
 *
 * Concatenates character arrays <chrArr1> and <chrArr2> into <target>.
 * Fails if the result would exceed the capacity of <target>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE Concat2 ( chrArr1,
                    chrArr2 : ARRAY OF CHAR;
                 VAR target : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * procedure:  CharArr.Concat3( chrArr, start, end )
 * ---------------------------------------------------------------------------
 *
 * Concatenates character arrays <chrArr1>, <chrArr2> and <chrArr3> into
 * <target>.  Fails if the result would exceed the capacity of <target>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE Concat3 ( chrArr1,
                    chrArr2,
                    chrArr3 : ARRAY OF CHAR;
                 VAR target : ARRAY OF CHAR );

END CharArr.
```

## UniCharArr

```modula-2
DEFINITION MODULE UniCharArr;

(* Character Array String Handling *)

FROM Collections IMPORT Status, Ordering;

(* ---------------------------------------------------------------------------
 * function:  UniCharArr.lastStatus()
 * ---------------------------------------------------------------------------
 *
 * Returns the status of the last operation within UniCharArr. *)

PROCEDURE lastStatus () : Status;

(* ---------------------------------------------------------------------------
 * procedure:  UniCharArr.CopyChars( chrArr, buffer )
 * ---------------------------------------------------------------------------
 *
 * Copies character array <chrArr> into <buffer> and adds a NUL terminator.
 * Fails if the capacity of <buffer> is insufficient to hold all characters of
 * <chrArr> and the NUL terminator.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE CopyChars ( chrArr : ARRAY OF UNICHAR;
                  VAR buffer : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * procedure:  UniCharArr.CopySlice( chrArr, start, end, buffer )
 * ---------------------------------------------------------------------------
 *
 * Copies slice [start..end] from <chrArr> into <buffer> adding a trailing NUL
 * terminator.  Fails if <start> is greater than <end>, or if the capacity of
 * <buffer> is insufficient to hold the slice and the NUL terminator.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE CopySlice ( chrArr : ARRAY OF UNICHAR;
                      start,
                      end    : CARDINAL;
                  VAR buffer : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * function:  UniCharArr.isEq( chrArr1, chrArr2 )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the character arrays <chrArr1> and <chrArr2> match>. *)

PROCEDURE isEq ( chrArr1, chrArr2 : ARRAY OF UNICHAR ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * function:  UniCharArr.rank( chrArr1, chrArr2 )
 * ---------------------------------------------------------------------------
 *
 * Returns the rank of <chrArr1> relative to <chrArr2> after comparing them
 * using the prevailing collation order setting in module Collation. *)

PROCEDURE rank ( chrArr1, chrArr2 : ARRAY OF UNICHAR ) : Ordering;

(* ---------------------------------------------------------------------------
 * function:  UniCharArr.TrimWhitespace( chrArr )
 * ---------------------------------------------------------------------------
 *
 * Removes leading and trailing whitespae from <chrArr>. *)

PROCEDURE TrimWhitespace ( VAR chrArr : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * function:  UniCharArr.CollapseWhitespace( chrArr )
 * ---------------------------------------------------------------------------
 *
 * Removes leading, trailing whitespace from <chrArr> and collapses sequences
 * of consecutive whitespace into a single whitespace within <chrArr>. *)

PROCEDURE CollapseWhitespace ( VAR chrArr : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * procedure:  UniCharArr.AppendChars( chrArr, chars, status )
 * ---------------------------------------------------------------------------
 *
 * Appends <chars> to <chrArr>.  Fails if the operation would exceed the
 * capacity of <chrArr>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE AppendChars ( VAR chrArr : ARRAY OF UNICHAR;
                            chars  : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * procedure:  UniCharArr.InsertChars( chrArr, index, chars )
 * ---------------------------------------------------------------------------
 *
 * Inserts <chars> at index <index> in <chrArr>.  Fails if index is equal or
 * greater than the length of <chrArr>, or if the operation would exceed the
 * capacity of <chrArr>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE InsertChars ( VAR chrArr : ARRAY OF UNICHAR;
                            index  : CARDINAL;
                            chars  : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * procedure:  UniCharArr.ReplaceChars( chrArr, index, chars )
 * ---------------------------------------------------------------------------
 *
 * Replaces <chars> with an equal number of characters stored at index <index>
 * in <chrArr>.  Fails if index is equal or greater than the length of
 * <chrArr>, or if the operation would exceed the capacity of <chrArr>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE ReplaceChars ( VAR chrArr : ARRAY OF UNICHAR;
                         index  : CARDINAL;
                         chars  : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * procedure:  UniCharArr.RemoveChars( chrArr, start, end )
 * ---------------------------------------------------------------------------
 *
 * Removes characters from start index <start> to end index <end> in <chrArr>.
 * Fails if <start> or <end> is equal or greater than the length of <chrArr>,
 * or if <start> is greater than <end>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE RemoveChars ( VAR chrArr : ARRAY OF UNICHAR;
                            start,
                            end    : CARDINAL );

(* ---------------------------------------------------------------------------
 * procedure:  UniCharArr.Concat2( chrArr1, chrArr2, target )
 * ---------------------------------------------------------------------------
 *
 * Concatenates character arrays <chrArr1> and <chrArr2> into <target>.
 * Fails if the result would exceed the capacity of <target>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE Concat2 ( chrArr1,
                    chrArr2 : ARRAY OF UNICHAR;
                 VAR target : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * procedure:  UniCharArr.Concat3( chrArr, start, end )
 * ---------------------------------------------------------------------------
 *
 * Concatenates character arrays <chrArr1>, <chrArr2> and <chrArr3> into
 * <target>.  Fails if the result would exceed the capacity of <target>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE Concat3 ( chrArr1,
                    chrArr2,
                    chrArr3 : ARRAY OF UNICHAR;
                 VAR target : ARRAY OF UNICHAR );

END UniCharArr.
```

## String

```modula-2
DEFINITION MODULE String;

(* Dynamic Strings *)

FROM Collections IMPORT Status, Ordering;

(* ---------------------------------------------------------------------------
 * Synonyms for status codes
 * ------------------------------------------------------------------------ *)

CONST
  InvalidString = InvalidCollection;

(* ---------------------------------------------------------------------------
 * Opaque handle type:  String.String
 * ------------------------------------------------------------------------ *)

TYPE String; (* OPAQUE *)

TYPE StringT = String; (* for unqualified Import *)

(* ---------------------------------------------------------------------------
 * function:  String.new( status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new string object. Returns NIL if the string object
 * could not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE new ( VAR status : Status ) : StringT;

(* ---------------------------------------------------------------------------
 * function:  String.newWithChars( chars, status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new string object, initialised with <chars>. Returns
 * NIL if the string object could not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE newWithChars
  ( chars : ARRAY OF CHAR; VAR status : Status ) : StringT;

(* ---------------------------------------------------------------------------
 * function:  String.newWithCapacity( capacity, status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new string object with the given storage capacity.
 * Returns NIL if the string object could not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE newWithCapacity
  ( capacity : CARDINAL; VAR status : Status ) : StringT;

(* ---------------------------------------------------------------------------
 * function:  String.status( string )
 * ---------------------------------------------------------------------------
 *
 * Returns the status of the last operation on string object <string>. *)

PROCEDURE status ( VAR string : StringT ) : Status;

(* ---------------------------------------------------------------------------
 * function:  String.capacity( string )
 * ---------------------------------------------------------------------------
 *
 * Returns the capacity of string <string>, returns zero if NIL is passed
 * in for <string>. *)

PROCEDURE capacity ( string : StringT ) : CARDINAL;

(* ---------------------------------------------------------------------------
 * function:  String.Retain( string )
 * ---------------------------------------------------------------------------
 *
 * Increments the reference count of string object <string>. *)

PROCEDURE Retain ( VAR string : StringT );

(* ---------------------------------------------------------------------------
 * function:  String.Release( string )
 * ---------------------------------------------------------------------------
 *
 * Decements the reference count of string object <string>.  Deallocates the
 * object and passes back NIL if its reference count has reached zero. *)

PROCEDURE Release ( VAR string : StringT );

(* ---------------------------------------------------------------------------
 * function:  String.isResizable( string )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the capacity of <string> can change after <string> has been
 * instantiated, returns FALSE otherwise. *)

PROCEDURE isResizable ( string : StringT ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * function:  String.AssignChars( string, chars )
 * ---------------------------------------------------------------------------
 *
 * Stores character array <chars> in <string>, overwriting any characters that
 * may be stored in <string>. Fails if the operation would exceed the capacity
 * of <string> or if NIL is passed for <string>. *)

PROCEDURE AssignChars
  ( string : StringT; chars : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * procedure:  String.CopyChars( string, buffer )
 * ---------------------------------------------------------------------------
 *
 * Copies the character string stored in <string> into <buffer> followed by a
 * terminating NUL terminator.  Fails if NIL is passed in for <string> or if
 * the capacity of <buffer> is insufficient to hold all characters stored in
 * <string> and the NUL terminator. *)

PROCEDURE CopyChars
  ( string : StringT; VAR buffer : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * procedure:  String.CopySlice( string, start, end, buffer )
 * ---------------------------------------------------------------------------
 *
 * Copies slice [start..end] from <string> into <buffer> adding a trailing NUL
 * terminator.  Fails if NIL is passed in for <string>,  or if <start> is
 * greater than <end>, or if the capacity of <buffer> is insufficient to hold
 * the characters of the specified slice and the NUL terminator. *)

PROCEDURE CopySlice ( string : StringT;
                      start,
                      end    : CARDINAL;
                  VAR buffer : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * function:  String.isEq( string1, string2 )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the character arrays in <string1> and <string2> match.
 * Fails if NIL was passed for <string1> or <string2>. *)

PROCEDURE isEq ( string1, string2 : StringT ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * function:  String.rank( string1, string2 )
 * ---------------------------------------------------------------------------
 *
 * Returns the rank of <string1> relative to <string2> after comparing their
 * respective character arrays using the prevailing collation order setting
 * in module Collation. Fails if NIL was passed for <string1> or <string2>. *)

PROCEDURE rank ( string1, string2 : StringT ) : Ordering;

(* ---------------------------------------------------------------------------
 * function:  String.matches( string, chars )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the character array in <string> matches <chars>.  Fails if
 * NIL was passed for <string>. *)

PROCEDURE matches
  ( string : StringT; chars : ARRAY OF CHAR ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * procedure:  String.charAtIndex( string, index )
 * ---------------------------------------------------------------------------
 *
 * Returns the character stored at index <index> in <string>.  Fails if a NIL
 * value was passed in for <string>, if no character exists at <index>, or if
 * <index> is out of bounds. *)

PROCEDURE charAtIndex
  ( string : StringT; index : CARDINAL ) : CHAR;

(* ---------------------------------------------------------------------------
 * procedure:  String.StoreAtIndex( string, index, char )
 * ---------------------------------------------------------------------------
 *
 * Stores <char> at <index> in <string>.  Replaces any existing character at
 * <index>.  Fails if NIL is passed in for <string> or <index> is equal or
 * greater than the length of the stored string. *)

PROCEDURE StoreAtIndex ( string : StringT;
                         index  : CARDINAL;
                         char   : CHAR );

(* ---------------------------------------------------------------------------
 * function:  String.length( string )
 * ---------------------------------------------------------------------------
 *
 * Returns the length of the character string stored in <string>. Returns zero
 * if NIL is passed in for <string>. *)

PROCEDURE length ( string : StringT ) : CARDINAL;

(* ---------------------------------------------------------------------------
 * procedure:  String.AppendChars( string, chars )
 * ---------------------------------------------------------------------------
 *
 * Appends <chars> to <string>.  Fails if NIL is passed in for <string> or if
 * the operation would exceed the capacity of <string>. *)

PROCEDURE AppendChars ( string : StringT;
                        chars  : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * procedure:  String.InsertChars( string, index, chars )
 * ---------------------------------------------------------------------------
 *
 * Inserts <chars> at index <index> in <string>.  Fails if NIL is passed in
 * for <string>, if index is equal or greater than the length of <string>, or
 * if the operation would exceed the capacity of <string> *)

PROCEDURE InsertChars ( string : StringT;
                        index  : CARDINAL;
                        chars  : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * procedure:  String.ReplaceChars( string, index, chars )
 * ---------------------------------------------------------------------------
 *
 * Replaces <chars> with an equal number of characters stored at index <index>
 * in <string>.  Fails if NIL is passed in for <string>, if index is equal or
 * greater than the length of <string>, or if the operation would exceed the
 * capacity of <string>. *)

PROCEDURE ReplaceChars ( string : StringT;
                         index  : CARDINAL;
                         chars  : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * procedure:  String.RemoveChars( string, start, end )
 * ---------------------------------------------------------------------------
 *
 * Removes characters from start index <start> to end index <end> in <string>.
 * Fails if NIL is passed in for <string>, if <start> or <end> is equal or
 * greater than the length of <string>, or if <start> is greater than <end>. *)

PROCEDURE RemoveChars ( string : StringT;
                        start,
                        end    : CARDINAL );

(* ---------------------------------------------------------------------------
 * procedure:  String.withCharsDo( string, action )
 * ---------------------------------------------------------------------------
 *
 * Passes the internal character array of <string> and its current length to
 * handler <action> by value.  Fails if NIL is passed in for <string> or 
 * or <action>. *)

TYPE CharArrayHandler =
  PROCEDURE ( (* storedArray *) ARRAY OF CHAR, (* currLen *) CARDINAL );

PROCEDURE withCharsDo ( string : StringT;
                        action : CharArrayHandler );

(* ---------------------------------------------------------------------------
 * procedure:  String.withMutableCharsDo( string, action )
 * ---------------------------------------------------------------------------
 *
 * Passes the internal character array of <string> and its current length to
 * handler <action> by reference.  Fails if NIL is passed in for <string> or 
 * or <action>. *)

TYPE MutableCharArrayHandler =
  PROCEDURE ( (* storedArray *) VAR ARRAY OF CHAR, (* currLen *) VAR CARDINAL );

PROCEDURE withMutableCharsDo ( string : StringT;
                               action : MutableCharArrayHandler );

END String.
```

## UniString

```modula-2
DEFINITION MODULE UniString;

(* Dynamic Strings *)

FROM Collections IMPORT Status, Ordering;

(* ---------------------------------------------------------------------------
 * Synonyms for status codes
 * ------------------------------------------------------------------------ *)

CONST
  InvalidString = InvalidCollection;

(* ---------------------------------------------------------------------------
 * Opaque handle type:  UniString.UniString
 * ------------------------------------------------------------------------ *)

TYPE UniString; (* OPAQUE *)

TYPE UniStringT = UniString; (* for unqualified Import *)

(* ---------------------------------------------------------------------------
 * function:  UniString.new( status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new string object. Returns NIL if the string object
 * could not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE new ( VAR status : Status ) : UniStringT;

(* ---------------------------------------------------------------------------
 * function:  UniString.newWithChars( chars, status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new string object, initialised with <chars>. Returns
 * NIL if the string object could not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE newWithChars
  ( chars : ARRAY OF UNICHAR; VAR status : Status ) : UniStringT;

(* ---------------------------------------------------------------------------
 * function:  UniString.newWithCapacity( capacity, status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new string object with the given storage capacity.
 * Returns NIL if the string object could not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE newWithCapacity
  ( capacity : CARDINAL; VAR status : Status ) : UniStringT;

(* ---------------------------------------------------------------------------
 * function:  UniString.status( string )
 * ---------------------------------------------------------------------------
 *
 * Returns the status of the last operation on string object <string>. *)

PROCEDURE status ( VAR string : UniStringT ) : Status;

(* ---------------------------------------------------------------------------
 * function:  UniString.capacity( string )
 * ---------------------------------------------------------------------------
 *
 * Returns the capacity of string <string>, returns zero if NIL is passed
 * in for <string>. *)

PROCEDURE capacity ( string : UniStringT ) : CARDINAL;

(* ---------------------------------------------------------------------------
 * function:  UniString.Retain( string )
 * ---------------------------------------------------------------------------
 *
 * Increments the reference count of string object <string>. *)

PROCEDURE Retain ( VAR string : UniStringT );

(* ---------------------------------------------------------------------------
 * function:  UniString.Release( string )
 * ---------------------------------------------------------------------------
 *
 * Decements the reference count of string object <string>.  Deallocates the
 * object and passes back NIL if its reference count has reached zero. *)

PROCEDURE Release ( VAR string : UniStringT );

(* ---------------------------------------------------------------------------
 * function:  UniString.isResizable( string )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the capacity of <string> can change after <string> has been
 * instantiated, returns FALSE otherwise. *)

PROCEDURE isResizable ( string : UniStringT ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * function:  UniString.AssignChars( string, chars )
 * ---------------------------------------------------------------------------
 *
 * Stores character array <chars> in <string>, overwriting any characters that
 * may be stored in <string>. Fails if the operation would exceed the capacity
 * of <string> or if NIL is passed for <string>. *)

PROCEDURE AssignChars
  ( string : UniStringT; chars : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * procedure:  UniString.CopyChars( string, buffer )
 * ---------------------------------------------------------------------------
 *
 * Copies the character string stored in <string> into <buffer> followed by a
 * terminating NUL terminator.  Fails if NIL is passed in for <string> or if
 * the capacity of <buffer> is insufficient to hold all characters stored in
 * <string> and the NUL terminator. *)

PROCEDURE CopyChars
  ( string : UniStringT; VAR buffer : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * procedure:  UniString.CopySlice( string, start, end, buffer )
 * ---------------------------------------------------------------------------
 *
 * Copies slice [start..end] from <string> into <buffer> adding a trailing NUL
 * terminator.  Fails if NIL is passed in for <string>,  or if <start> is
 * greater than <end>, or if the capacity of <buffer> is insufficient to hold
 * the characters of the specified slice and the NUL terminator. *)

PROCEDURE CopySlice ( string : UniStringT;
                      start,
                      end    : CARDINAL;
                  VAR buffer : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * function:  UniString.isEq( string1, string2 )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the character arrays in <string1> and <string2> match.
 * Fails if NIL was passed for <string1> or <string2>. *)

PROCEDURE isEq ( string1, string2 : UniStringT ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * function:  UniString.rank( string1, string2 )
 * ---------------------------------------------------------------------------
 *
 * Returns the rank of <string1> relative to <string2> after comparing their
 * respective character arrays using the prevailing collation order setting
 * in module Collation. Fails if NIL was passed for <string1> or <string2>. *)

PROCEDURE rank ( string1, string2 : UniStringT ) : Ordering;

(* ---------------------------------------------------------------------------
 * function:  UniString.matches( string, chars )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the character array in <string> matches <chars>.  Fails if
 * NIL was passed for <string>. *)

PROCEDURE matches
  ( string : UniStringT; chars : ARRAY OF UNICHAR ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * procedure:  UniString.charAtIndex( string, index )
 * ---------------------------------------------------------------------------
 *
 * Returns the character stored at index <index> in <string>.  Fails if a NIL
 * value was passed in for <string>, if no character exists at <index>, or if
 * <index> is out of bounds. *)

PROCEDURE charAtIndex
  ( string : UniStringT; index : CARDINAL ) : UNICHAR;

(* ---------------------------------------------------------------------------
 * procedure:  UniString.StoreAtIndex( string, index, char )
 * ---------------------------------------------------------------------------
 *
 * Stores <char> at <index> in <string>.  Replaces any existing character at
 * <index>.  Fails if NIL is passed in for <string> or <index> is equal or
 * greater than the length of the stored string. *)

PROCEDURE StoreAtIndex ( string : UniStringT;
                         index  : CARDINAL;
                         char   : UNICHAR );

(* ---------------------------------------------------------------------------
 * function:  UniString.length( string )
 * ---------------------------------------------------------------------------
 *
 * Returns the length of the character string stored in <string>. Returns zero
 * if NIL is passed in for <string>. *)

PROCEDURE length ( string : UniStringT ) : CARDINAL;

(* ---------------------------------------------------------------------------
 * procedure:  UniString.AppendChars( string, chars )
 * ---------------------------------------------------------------------------
 *
 * Appends <chars> to <string>.  Fails if NIL is passed in for <string> or if
 * the operation would exceed the capacity of <string>. *)

PROCEDURE AppendChars ( string : UniStringT;
                        chars  : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * procedure:  UniString.InsertChars( string, index, chars )
 * ---------------------------------------------------------------------------
 *
 * Inserts <chars> at index <index> in <string>.  Fails if NIL is passed in
 * for <string>, if index is equal or greater than the length of <string>, or
 * if the operation would exceed the capacity of <string> *)

PROCEDURE InsertChars ( string : UniStringT;
                        index  : CARDINAL;
                        chars  : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * procedure:  UniString.ReplaceChars( string, index, chars )
 * ---------------------------------------------------------------------------
 *
 * Replaces <chars> with an equal number of characters stored at index <index>
 * in <string>.  Fails if NIL is passed in for <string>, if index is equal or
 * greater than the length of <string>, or if the operation would exceed the
 * capacity of <string>. *)

PROCEDURE ReplaceChars ( string : UniStringT;
                         index  : CARDINAL;
                         chars  : ARRAY OF UNICHAR );

(* ---------------------------------------------------------------------------
 * procedure:  UniString.RemoveChars( string, start, end )
 * ---------------------------------------------------------------------------
 *
 * Removes characters from start index <start> to end index <end> in <string>.
 * Fails if NIL is passed in for <string>, if <start> or <end> is equal or
 * greater than the length of <string>, or if <start> is greater than <end>. *)

PROCEDURE RemoveChars ( string : UniStringT;
                        start,
                        end    : CARDINAL );

(* ---------------------------------------------------------------------------
 * procedure:  UniString.WithCharsDo( string, action )
 * ---------------------------------------------------------------------------
 *
 * Passes the internal character array of <string> and its current length to
 * handler <action> by value.  Fails if NIL is passed in for <string> or 
 * or <action>. *)

TYPE CharArrayHandler =
  PROCEDURE ( (* storedArray *) ARRAY OF UNICHAR, (* currLen *) CARDINAL );

PROCEDURE WithCharsDo ( string : UniStringT;
                        action : CharArrayHandler );

(* ---------------------------------------------------------------------------
 * procedure:  UniString.WithMutableCharsDo( string, action )
 * ---------------------------------------------------------------------------
 *
 * Passes the internal character array of <string> and its current length to
 * handler <action> by reference.  Fails if NIL is passed in for <string> or 
 * or <action>. *)

TYPE MutableCharArrayHandler =
  PROCEDURE ( (* storedArray *) VAR ARRAY OF UNICHAR, (* currLen *) VAR CARDINAL );

PROCEDURE WithMutableCharsDo ( string : UniStringT;
                               action : MutableCharArrayHandler );

END UniString.
```

## LocalizedString

```modula-2
DEFINITION MODULE LocalizedString;

(* Localized String Lookup *)

FROM UniString IMPORT UniStringT;

TYPE Status =
  ( Success,
    FileNotFound,
    SyntaxError,
    BufferTooSmall,
    AllocationFailed );

(* Locate and parse <progName> translations for the current user locale *)
PROCEDURE ReadTranslations ( progName : ARRAY OF CHAR; VAR status : Status );

(* Return localised string for <key>, or a string containing <key> if unmapped *)
PROCEDURE forKey ( key : ARRAY OF CHAR ) : UniStringT;

(* Copy localised string for <key> into <chrArr> with terminating (UCHR(0)) *)
PROCEDURE GetUniCharArray ( key : ARRAY OF CHAR;
                            VAR chrArr : ARRAY OF UNICHAR;
                            VAR status : Status );

(* Compose localised message for <key> substituting %1 to %9 from <args> *)
PROCEDURE ComposeMessage ( key    : ARRAY OF CHAR;
                           args   : ARRAY OF UniStringT;
                       VAR result : ARRAY OF UNICHAR;
                       VAR status : Status );

END LocalizedString.
```


## Exceptions

```modula-2
FOREIGN DEFINITION MODULE Exceptions;

FROM SYSTEM IMPORT ADDRESS;

TYPE Exception = ARRAY [1 .. 32] OF ADDRESS; (* PRIVATE *)

PROCEDURE SetJmp (VAR exc : Exception) : LONGINT;

PROCEDURE LongJmp (VAR exc : Exception; val : LONGINT);

END Exceptions.
```

## Hash

```modula-2
DEFINITION MODULE Hash;

(* General Purpose 32-bit Hash Function *)

FROM SYSTEM IMPORT TSIZE;

(* ---------------------------------------------------------------------------
 * 32-bit key type
 * ------------------------------------------------------------------------ *)

TYPE Key = CARDINAL32;

(* ---------------------------------------------------------------------------
 * Key bitwidth
 * ------------------------------------------------------------------------ *)

CONST Bitwidth = TSIZE(Key) * 8;

(* ---------------------------------------------------------------------------
 * Initial value for incremental hash calculation
 * ------------------------------------------------------------------------ *)

CONST InitialValue = 0;

(* ---------------------------------------------------------------------------
 * Function:  Hash.valueForNextChar( hash, ch )
 * ------------------------------------------------------------------------ *)

PROCEDURE valueForNextChar ( hash : Key; ch : CHAR ) : Key;

(* ---------------------------------------------------------------------------
 * Function:  Hash.finalValue( hash )
 * ------------------------------------------------------------------------ *)

PROCEDURE finalValue ( hash : Key ) : Key;

(* ---------------------------------------------------------------------------
 * Function:  Hash.valueForArray( array )
 * ------------------------------------------------------------------------ *)

PROCEDURE valueForArray ( VAR (* CONST *) array : ARRAY OF CHAR ) : Key;

END Hash.
```

## LongHash

```modula-2
DEFINITION MODULE LongHash;

(* General Purpose 64-bit Hash Function *)

FROM SYSTEM IMPORT TSIZE;

(* ---------------------------------------------------------------------------
 * 64-bit key type
 * ------------------------------------------------------------------------ *)

TYPE Key = CARDINAL64;

(* ---------------------------------------------------------------------------
 * Key bitwidth
 * ------------------------------------------------------------------------ *)

CONST Bitwidth = TSIZE(Key) * 8;

(* ---------------------------------------------------------------------------
 * Initial value for incremental hash calculation
 * ------------------------------------------------------------------------ *)

CONST InitialValue = 0;

(* ---------------------------------------------------------------------------
 * Function:  LongHash.valueForNextChar( hash, ch )
 * ------------------------------------------------------------------------ *)

PROCEDURE valueForNextChar ( hash : Key; ch : CHAR ) : Key;

(* ---------------------------------------------------------------------------
 * Function:  LongHash.finalValue( hash )
 * ------------------------------------------------------------------------ *)

PROCEDURE finalValue ( hash : Key ) : Key;

(* ---------------------------------------------------------------------------
 * Function:  LongHash.valueForArray( array )
 * ------------------------------------------------------------------------ *)

PROCEDURE valueForArray ( VAR (* CONST *) array : ARRAY OF CHAR ) : Key;

END LongHash.
```

## MD5

```modula-2
DEFINITION MODULE MD5;

(* RFC 1321 128-bit Message-Digest *)

FROM SYSTEM IMPORT TSIZE, BYTE;

(* ---------------------------------------------------------------------------
 * 128-bit digest key type
 * ------------------------------------------------------------------------ *)

TYPE Digest = ARRAY [0..3] OF CARDINAL32;

CONST Bitwidth = TSIZE(Digest) * 8;

TYPE Key = RECORD
  digest : Digest;
  count  : ARRAY [0..1] OF CARDINAL32;
  buffer : ARRAY [0..63] OF BYTE;
END;

(* ---------------------------------------------------------------------------
 * Function:  MD5.isEqual( d1, d2 )
 * ------------------------------------------------------------------------ *)

PROCEDURE isEqual ( d1, d2 : Digest ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * Procedure:  MD5.SetInitialValue( hash )
 * ------------------------------------------------------------------------ *)

PROCEDURE SetInitialValue ( VAR hash : Key );

(* ---------------------------------------------------------------------------
 * Procedure:  MD5.ValueForNextChar( hash, ch )
 * ------------------------------------------------------------------------ *)

PROCEDURE ValueForNextChar ( VAR hash : Key; ch : CHAR );

(* ---------------------------------------------------------------------------
 * Procedure:  MD5.ValueForNextByte( hash, byte )
 * ------------------------------------------------------------------------ *)

PROCEDURE ValueForNextByte ( VAR hash : Key; byte : BYTE );

(* ---------------------------------------------------------------------------
 * Procedure:  MD5.SetFinalValue( hash )
 * ------------------------------------------------------------------------ *)

PROCEDURE SetFinalValue ( VAR hash : Key );

(* ---------------------------------------------------------------------------
 * Procedure:  MD5.ValueForCharArray( hash, array )
 * ------------------------------------------------------------------------ *)

PROCEDURE ValueForCharArray
  ( VAR hash : Key; VAR (* CONST *) array : ARRAY OF CHAR );

(* ---------------------------------------------------------------------------
 * Procedure:  MD5.ValueForByteArray( hash, array )
 * ------------------------------------------------------------------------ *)

PROCEDURE ValueForByteArray
  ( VAR hash : Key; VAR (* CONST *) array : ARRAY OF BYTE );

END MD5.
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

# Legacy API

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

---

[« Chapter 3 : Implementation](/trijezdci/MOCKA/wiki/MOCKA-Manual-3-Implementation) | [Table of Contents](/trijezdci/MOCKA/wiki) | [Chapter 5 : Utilities »](/trijezdci/MOCKA/wiki/MOCKA-Manual-5-Utilities)
