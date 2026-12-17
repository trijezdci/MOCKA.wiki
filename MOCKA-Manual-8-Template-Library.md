# Modula-2 Template Library

## Base Library

- [Collections](#collections)
- [Collation](#collation)

## Templates

- [AAT](#aat)
- [DEQ](#deq)
- [FIFO](#fifo)
- [KVS](#kvs)
- [LIFO](#lifo)
- [PQ](#pq)
- [Patricia](#patricia)
- [Splay](#splay)

- [CharArrays](#chararrays)
- [Strings](#strings)

- [Sort](#sort)

---

## Collections

```modula-2
DEFINITION MODULE Collections;

(* Types and Constants Common Across All Collections *)

TYPE

(* ---------------------------------------------------------------------------
 * Ordinal type for the size or capacity of collections
 * ------------------------------------------------------------------------ *)

    Capacity = CARDINAL32;

(* ---------------------------------------------------------------------------
 * Universal key type for key/value collections
 * ------------------------------------------------------------------------ *)

    Key = CARDINAL32;


(* ---------------------------------------------------------------------------
 * Status codes for all collections
 * ------------------------------------------------------------------------ *)

    Status = (
        Success,
        InvalidCapacity,
        InvalidCollection,
        InvalidKey,
        InvalidDataValue,
        InvalidHandler,
        KeyNotUnique,
        EntryNotFound,
        CollectionEmpty,
        CollectionFull,
        AllocationFailed );

(* ---------------------------------------------------------------------------
 * Sort Order
 * ------------------------------------------------------------------------ *)

    SortOrder = ( Ascending, Descending );

(* ---------------------------------------------------------------------------
 * Comparison Result
 * ------------------------------------------------------------------------ *)

    Ordering = ( Precedes, Equals, Succeeds );

END Collections.
```

## Collation

```modula-2
DEFINITION MODULE Collation;

(* Collation mode management *)

TYPE Mode =
  ( ByCodepoint,       (* ASCII and Unicode code point order *)
    Lexicographical ); (* printer's order: 0-9, A, a, B, b, ... *)

(*  For later addition:
    CaseInsensitive,   (* Case folded code point order *)
    Natural *)         (* printer's order, digit sequences ranked as a group *)

CONST Fallback = ByCodepoint;

PROCEDURE mode ( ) : Mode;
PROCEDURE SetMode ( mode : Mode );

END Collation.
```

## AAT

```modula-2
DEFINITION MODULE <#ModuleIdent#>; (*!m2pim*)

(* Arne Andersson (AA) Balanced Binary Search Tree *)

FROM Collections IMPORT Capacity, Status;

(* ---------------------------------------------------------------------------
 * Synonyms for status codes
 * ------------------------------------------------------------------------ *)

CONST
  InvalidTree = InvalidCollection;

(* ---------------------------------------------------------------------------
 * Key and Value types
 * ------------------------------------------------------------------------ *)

TYPE
  Key   = <#KeyType#>;
  Value = <#ValueType#>;

(* ---------------------------------------------------------------------------
 * Opaque handle type:  <#ModuleIdent#>.<#TreeType#>
 * ------------------------------------------------------------------------ *)

TYPE <#TreeType#>; (* OPAQUE *)

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.new( status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new AA tree object. Returns NIL if the tree object
 * could not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE new ( VAR status : Status ) : <#TreeType#>;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.StoreEntry( tree, key, value, status )
 * ---------------------------------------------------------------------------
 *
 * Stores <value> for <key> in <tree>. Replaces any existing entry for <key>.
 * Fails if NIL is passed in for <tree>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE StoreEntry ( tree   : <#TreeType#>;
                       key    : Key;
                       value  : Value;
                   VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.GetValue( tree, key, value, status )
 * ---------------------------------------------------------------------------
 *
 * Passes the value stored for <key> in <tree> back in <value>. Fails if NIL
 * is passed in for <tree> or if no entry for <key> exists in <tree>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE GetValue ( tree   : <#TreeType#>;
                     key    : Key;
                 VAR value  : Value;
                 VAR status : Status );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.containsKey( tree, key )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if <tree> contains an entry for <key>, returns FALSE if <key>
 * is not present or if NIL is passed in for <tree>. *)

PROCEDURE containsKey ( tree : <#TreeType#>; key : Key ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.RemoveEntry( tree, key, status )
 * ---------------------------------------------------------------------------
 *
 * Removes the entry stored for <key> from <tree>. Fails if NIL is passed in
 * for <tree> or if no entry for <key> is stored in <tree>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE RemoveEntry ( tree   : <#TreeType#>;
                        key    : Key;
                    VAR status : Status );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.capacity( tree )
 * ---------------------------------------------------------------------------
 *
 * Returns the total capacity of tree <tree>, returns zero if NIL is passed
 * in for <tree>. *)

PROCEDURE capacity ( tree : <#TreeType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.entryCount( tree )
 * ---------------------------------------------------------------------------
 *
 * Returns the number of entries stored in tree <tree>, returns zero if NIL
 * is passed in for <tree>. *)

PROCEDURE entryCount ( tree : <#TreeType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.isResizable( tree )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the capacity of <tree> can change after <tree> has been
 * instantiated, returns FALSE otherwise. *)

PROCEDURE isResizable ( tree : <#TreeType#> ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Dispose( tree )
 * ---------------------------------------------------------------------------
 *
 * Disposes of tree object <tree> and passes NIL in <tree>. *)

PROCEDURE Dispose ( VAR tree : <#TreeType#> );

END <#ModuleIdent#>.
```

## DEQ

```modula-2
DEFINITION MODULE <#ModuleIdent#>; (*!m2pim*)

(* Double-Ended Queue (Deque) *)

FROM Collections IMPORT Capacity, Status;

(* ---------------------------------------------------------------------------
 * Default and maximum queue capacities
 * ------------------------------------------------------------------------ *)

CONST
  DefaultCapacity = 0;
  MaximumCapacity = 1024 * 1024 * 1024;  (* more than 1 billion entries *)

(* ---------------------------------------------------------------------------
 * Synonyms for status codes
 * ------------------------------------------------------------------------ *)

CONST
  InvalidQueue = InvalidCollection;
  QueueFull    = CollectionFull;
  QueueEmpty   = CollectionEmpty;

(* ---------------------------------------------------------------------------
 * Entry value type
 * ------------------------------------------------------------------------ *)

TYPE Value = <#ValueType#>;

(* ---------------------------------------------------------------------------
 * Opaque handle types:  <#ModuleIdent#>.<#QueueType#>, <#ModuleIdent#>.<#IteratorType#>
 * ------------------------------------------------------------------------ *)

TYPE
  <#QueueType#>;    (* OPAQUE *)
  <#IteratorType#>; (* OPAQUE *)

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.new( status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new queue object. Returns NIL if the queue object
 * could not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE new ( VAR status : Status ) : <#QueueType#>;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Prepend( queue, value, status )
 * ---------------------------------------------------------------------------
 *
 * Prepends a new entry <value> at the head of <queue>. Fails if NIL is passed
 * in for <queue>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE Prepend ( queue : <#QueueType#>; value : Value; VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Append( queue, value, status )
 * ---------------------------------------------------------------------------
 *
 * Appends a new entry <value> at the tail of <queue>. Fails if NIL is passed
 * in for <queue>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE Append ( queue : <#QueueType#>; value : Value; VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.RemoveFirst( queue, value, status )
 * ---------------------------------------------------------------------------
 *
 * Removes the first entry from the head of <queue> and passes it back in
 * <value>. Fails if <queue> is empty or if NIL is passed in for <queue>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE RemoveFirst ( queue : <#QueueType#>; VAR value : Value; VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.RemoveLast( queue, value, status )
 * ---------------------------------------------------------------------------
 *
 * Removes the last entry from the tail of <queue> and passes it back in
 * <value>. Fails if <queue> is empty or if NIL is passed in for <queue>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE RemoveLast ( queue : <#QueueType#>; VAR value : Value; VAR status : Status );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.capacity( queue )
 * ---------------------------------------------------------------------------
 *
 * Returns the total capacity of queue <queue>, returns zero if NIL is passed
 * in for <queue>. *)

PROCEDURE capacity ( queue : <#QueueType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.entryCount( queue )
 * ---------------------------------------------------------------------------
 *
 * Returns the number of entries stored in queue <queue>, returns zero if NIL
 * is passed in for <queue>. *)

PROCEDURE entryCount ( queue : <#QueueType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.isResizable( queue )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the capacity of <queue> can change after <queue> has been
 * instantiated, returns FALSE otherwise. *)

PROCEDURE isResizable ( queue : <#QueueType#> ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.newIterator( queue, status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new iterator object for iterating entries in queue
 * <queue>. Returns NIL if <queue> is NIL or empty.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE newIterator ( queue : <#QueueType#>; VAR status : Status ) : <#IteratorType#>;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.GetNext( iterator, value, status )
 * ---------------------------------------------------------------------------
 *
 * On the first call, passes back the first entry of the queue associated with
 * <iterator> in <value>. Subsequent calls pass back the respective successor
 * entries. Fails if no entries remain or if NIL is passed in for <iterator>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE GetNext ( iterator : <#IteratorType#>; VAR value : Value; VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.DisposeIterator( iterator )
 * ---------------------------------------------------------------------------
 *
 * Disposes of iterator object <iterator> and passes NIL in <iterator>. *)

PROCEDURE DisposeIterator ( VAR iterator : <#IteratorType#> );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Dispose( queue )
 * ---------------------------------------------------------------------------
 *
 * Disposes of queue object <queue> and passes NIL in <queue>. *)

PROCEDURE Dispose ( VAR queue : <#QueueType#> );

END <#ModuleIdent#>.
```

## FIFO

```modula-2
DEFINITION MODULE <#ModuleIdent#>; (*!m2pim*)

(* Bounded First-In-First-Out (FIFO) Queue *)

FROM Collections IMPORT Capacity, Status;

(* ---------------------------------------------------------------------------
 * Default and maximum queue capacities
 * ------------------------------------------------------------------------ *)

CONST
  DefaultCapacity = 256;  (* 256 entries *)
  MaximumCapacity = 1024 * 1024 * 1024;  (* more than 1 billion entries *)

(* ---------------------------------------------------------------------------
 * Synonyms for status codes
 * ------------------------------------------------------------------------ *)

CONST
  InvalidQueue = InvalidCollection;
  QueueEmpty   = CollectionEmpty;
  QueueFull    = CollectionFull;

(* ---------------------------------------------------------------------------
 * Entry value type
 * ------------------------------------------------------------------------ *)

TYPE Value = <#ValueType#>;

(* ---------------------------------------------------------------------------
 * Opaque handle type:  <#ModuleIdent#>.<#QueueType#>
 * ------------------------------------------------------------------------ *)

TYPE <#QueueType#>; (* OPAQUE *)

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.new( size, status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new queue object with a storage capacity of <size>.
 * If zero is passed in for <size>, then the new queue object will be created
 * with a capacity of DefaultCapacity. Returns NIL if the queue object could
 * not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE new ( size : Capacity; VAR status : Status ) : <#QueueType#>;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Enqueue( queue, value, status )
 * ---------------------------------------------------------------------------
 *
 * Adds a new entry <value> to the head of queue <queue>. If the queue is full,
 * then no new entry is added to <queue>. Fails if NIL is passed in for
 * <queue>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE Enqueue ( queue : <#QueueType#>; value : Value; VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Dequeue( queue, value, status )
 * ---------------------------------------------------------------------------
 *
 * Removes the oldest entry from the tail of queue <queue> and passes it back
 * in <value>. Fails if the queue is empty or if NIL is passed in for <queue>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE Dequeue ( queue : <#QueueType#>; VAR value : Value; VAR status : Status );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.capacity( queue )
 * ---------------------------------------------------------------------------
 *
 * Returns the total capacity of queue <queue>, returns zero if NIL is passed
 * in for <queue>. *)

PROCEDURE capacity ( queue : <#QueueType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.entryCount( queue )
 * ---------------------------------------------------------------------------
 *
 * Returns the number of entries stored in queue <queue>, returns zero if NIL
 * is passed in for <queue>. *)

PROCEDURE entryCount ( queue : <#QueueType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.isResizable( queue )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the capacity of <queue> can change after <queue> has been
 * instantiated, returns FALSE otherwise. *)

PROCEDURE isResizable ( queue : <#QueueType#> ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Dispose( queue )
 * ---------------------------------------------------------------------------
 *
 * Disposes of queue object <queue> and passes NIL in <queue>. *)

PROCEDURE Dispose ( VAR queue : <#QueueType#> );

END <#ModuleIdent#>.
```

## KVS

```modula-2
DEFINITION MODULE <#ModuleIdent#>;

(* Key/Value Storage w/ Reference counted Values *)

FROM Collections IMPORT Capacity, Status;

CONST
  DefaultCapacity   = 1031;
  MaximumCapacity   = 16777259;
  EntryLimit        = 1024 * 1024 * 1024;
  InvalidTable      = InvalidCollection;
  EntryLimitReached = CollectionFull;

TYPE
  Key = <#KeyType#>;
  Value = <#ValueType#>;
  ValuePtr = POINTER TO Value;
  <#TableType#>; (* OPAQUE *)

PROCEDURE new ( size : Capacity; VAR status : Status ) : <#TableType#>;

PROCEDURE StoreValue
  ( table : <#TableType#>; key : Key; value : Value; VAR status : Status );

PROCEDURE StoreReference
  ( table : <#TableType#>; key : Key; value : ValuePtr; VAR status : Status );

PROCEDURE entryExists
  ( table : <#TableType#>; key : Key; VAR status : Status ) : BOOLEAN;

PROCEDURE GetValue
  ( table : <#TableType#>; key : Key; VAR value : Value; VAR status : Status );

PROCEDURE GetReference
  ( table : <#TableType#>; key : Key; VAR value : ValuePtr; VAR status : Status );

PROCEDURE referenceCountForKey
  ( table : <#TableType#>; key : Key; VAR status : Status ) : CARDINAL;

PROCEDURE ReleaseEntry
  ( table : <#TableType#>; key : Key; VAR status : Status );

PROCEDURE RemoveEntry
  ( table : <#TableType#>; key : Key; VAR status : Status );

PROCEDURE capacity ( table : <#TableType#> ) : Capacity;

PROCEDURE entryCount ( table : <#TableType#> ) : Capacity;

PROCEDURE isResizable ( table : <#TableType#> ) : BOOLEAN;

PROCEDURE Dispose ( VAR table : <#TableType#> );

END <#ModuleIdent#>.
```

## LIFO

```modula-2
DEFINITION MODULE <#ModuleIdent#>;

(* Last-In-First-Out (LIFO) Stack *)

FROM Collections IMPORT Capacity, Status;

(* ---------------------------------------------------------------------------
 * Default and maximum stack capacities
 * ------------------------------------------------------------------------ *)

CONST
  DefaultCapacity = 256;  (* 256 entries *)
  MaximumCapacity = 1024 * 1024 * 1024;  (* more than 1 billion entries *)

(* ---------------------------------------------------------------------------
 * Synonyms for status codes
 * ------------------------------------------------------------------------ *)

CONST
  InvalidStack = InvalidCollection;
  StackEmpty = CollectionEmpty;
  StackFull = CollectionFull;

(* ---------------------------------------------------------------------------
 * Entry value type
 * ------------------------------------------------------------------------ *)

TYPE Value = <#ValueType#>;

(* ---------------------------------------------------------------------------
 * Opaque handle type:  <#ModuleIdent#>.<#StackType#>
 * ------------------------------------------------------------------------ *)

TYPE <#StackType#>; (* OPAQUE *)

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.new( initialSize, status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new LIFO stack object with an initial capacity of
 * <initialSize>. If zero is passed in for <initialSize>, then the stack will
 * be created with an initial capacity of DefaultCapacity. Fails if a value
 * greater than MaximumCapacity is passed in for <initialSize> or if memory
 * could not be allocated.
 *
 * The initial capacity of a stack is the number of entries that can be stored
 * in the stack without enlargement.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE new ( initialSize : Capacity; VAR status : Status ) : <#StackType#>;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Push( stack, value, status )
 * ---------------------------------------------------------------------------
 *
 * Adds a new entry <value> to the top of stack <stack>. However, no entry is
 * added if the stack is full, that is when the number of entries stored in
 * the stack has reached MaximumCapacity. Fails if NIL is passed in for
 * <stack> or if memory could not be allocated.
 *
 * New entries are allocated dynamically if the number of entries exceeds the
 * initial capacity of the stack.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE Push ( stack : <#StackType#>; value : Value; VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Pop( stack, value, status )
 * ---------------------------------------------------------------------------
 *
 * Removes the top-most entry from stack <stack> and passes it back in
 * <value>. Fails if the stack is empty or if NIL is passed in for <stack>.
 *
 * Entries which were allocated dynamically (above the initial capacity) are
 * deallocated when their values are popped.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE Pop ( stack : <#StackType#>; VAR value : Value; VAR status : Status );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.capacity( stack )
 * ---------------------------------------------------------------------------
 *
 * Returns the current capacity of <stack>. The current capacity is the total
 * number of allocated entries. Returns zero if NIL is passed in for <stack>. *)

PROCEDURE capacity ( stack : <#StackType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.entryCount( stack )
 * ---------------------------------------------------------------------------
 *
 * Returns the number of entries stored in stack <stack>, returns zero if NIL
 * is passed in for <stack>. *)

PROCEDURE entryCount ( stack : <#StackType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.isResizable( stack )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the capacity of <stack> can change after <stack> has been
 * instantiated, returns FALSE otherwise. *)

PROCEDURE isResizable ( stack : <#StackType#> ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Dispose( stack )
 * ---------------------------------------------------------------------------
 *
 * Disposes of stack object <stack> and passes NIL in <stack>. *)

PROCEDURE Dispose ( VAR stack : <#StackType#> );

END <#ModuleIdent#>.
```

## PQ

```modula-2
DEFINITION MODULE <#ModuleIdent#>;

(* Binomial Priority Queue *)

FROM Collections IMPORT Capacity, Status;

(* ---------------------------------------------------------------------------
 * Default and maximum queue capacities
 * ------------------------------------------------------------------------ *)

CONST
  DefaultCapacity = 256;          (* 256 entries *)
  MaximumCapacity = 16*1024*1024; (* more than 16 million entries *)

(* ---------------------------------------------------------------------------
 * Synonyms for status codes
 * ------------------------------------------------------------------------ *)

CONST
  InvalidQueue = InvalidCollection;
  QueueFull    = CollectionFull;
  QueueEmpty   = CollectionEmpty;

(* ---------------------------------------------------------------------------
 * Entry value type
 * ------------------------------------------------------------------------ *)

TYPE Value = <#ValueType#>;

(* ---------------------------------------------------------------------------
 * Opaque handle type:  <#ModuleIdent#>.<#QueueType#>
 * ------------------------------------------------------------------------ *)

TYPE <#QueueType#>; (* OPAQUE *)

(* ---------------------------------------------------------------------------
 * Priority Comparison Handler type
 * ---------------------------------------------------------------------------
 *
 * Priority comparison handlers are called by priority queues whenever the
 * priority of a value needs to be determined. The handler associated with a
 * priority queue is authoritative to determine priority for the queue.
 *
 * Handlers take two arguments of type Value and return:
 *
 *  o  TRUE to indicate <value1> has higher than or equal priority to <value2>
 *  o  FALSE to indicate <value1> has lower priority than <value2> *)

TYPE ComparisonHandler =
  PROCEDURE ( (* value1 *) Value, (* value2 *) Value ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.new( size, handler, status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new priority queue object. The capacity of the queue
 * depends on the value passed in for <size>. If <size> is less than or equal
 * to DefaultCapacity, the capacity will be DefaultCapacity. If <size> is
 * greater than MaximumCapacity or if memory could not be allocated then no
 * queue will be created and NIL will be returned. Otherwise the capacity of
 * the new queue will be equal to the value of <size>.
 *
 * The capacity of a queue is the number of entries it can hold. The under-
 * lying implementation uses a binomial queue (a set of power-of-two heaps) as
 * its internal storage structure. Whilst storage for entries is allocated
 * dynamically, pointers for the power-of-two heaps are allocated when the
 * queue is created. The number of heap pointers is determined by the queue's
 * capacity using the formula: heap count = log2( capacity + 1 ).
 *
 * The priority of entries to be added to the queue is determined by calling
 * the priority comparison handler passed in for <handler>. If NIL is passed
 * in for <handler>, no queue will be created and NIL will be returned.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE new ( size       : Capacity;
                handler    : ComparisonHandler;
                VAR status : Status ) : <#QueueType#>;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Enqueue( queue, value, status )
 * ---------------------------------------------------------------------------
 *
 * Adds a new entry <value> to priority queue <queue>. No entry is added if
 * the queue's capacity is insufficient to hold the new entry, if memory could
 * not be allocated, or if NIL is passed in for <queue>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE Enqueue ( queue : <#QueueType#>; value : Value; VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.InspectNext( queue, value, status )
 * ---------------------------------------------------------------------------
 *
 * Retrieves the entry with the highest priority from <queue> and passes it
 * back in <value> without removing the entry. Fails if the queue is empty or
 * if NIL is passed in for <queue>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE InspectNext ( queue : <#QueueType#>; VAR value : Value; VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Dequeue( queue, value, status )
 * ---------------------------------------------------------------------------
 *
 * Removes the entry with the highest priority from <queue> and passes it back
 * in <value>. Fails if the queue is empty or if NIL is passed in for <queue>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE Dequeue ( queue : <#QueueType#>; VAR value : Value; VAR status : Status );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.capacity( queue )
 * ---------------------------------------------------------------------------
 *
 * Returns the total capacity of queue <queue>, returns zero if NIL is passed
 * in for <queue>. *)

PROCEDURE capacity ( queue : <#QueueType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.entryCount( queue )
 * ---------------------------------------------------------------------------
 *
 * Returns the number of entries stored in queue <queue>, returns zero if NIL
 * is passed in for <queue>. *)

PROCEDURE entryCount ( queue : <#QueueType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.isResizable( queue )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the capacity of <queue> can change after <queue> has been
 * instantiated, returns FALSE otherwise. *)

PROCEDURE isResizable ( queue : <#QueueType#> ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Dispose( queue )
 * ---------------------------------------------------------------------------
 *
 * Disposes of priority queue object <queue> and passes NIL in <queue>. *)

PROCEDURE Dispose ( VAR queue : <#QueueType#> );

END <#ModuleIdent#>.
```

## Patricia

```modula-2
DEFINITION MODULE <#ModuleIdent#>;

(* Patricia Trie *)

FROM Collections IMPORT Capacity, Status;

(* ---------------------------------------------------------------------------
 * Maximum trie capacity
 * ------------------------------------------------------------------------ *)

CONST
  MaximumCapacity = 1024 * 1024 * 1024;  (* more than 1 billion entries *)

(* ---------------------------------------------------------------------------
 * Synonyms for status codes
 * ------------------------------------------------------------------------ *)

CONST
  InvalidTrie = InvalidCollection;
  EntryLimitReached = CollectionFull;

(* ---------------------------------------------------------------------------
 * Entry value type
 * ------------------------------------------------------------------------ *)

TYPE Value = <#ValueType#>;

(* ---------------------------------------------------------------------------
 * Opaque handle type:  <#ModuleIdent#>.<#TrieType#>
 * ------------------------------------------------------------------------ *)

TYPE <#TrieType#>; (* OPAQUE *)

(* ---------------------------------------------------------------------------
 * Trie Action Handler type
 * ---------------------------------------------------------------------------
 *
 * Action handlers are called by function forEachEntryDo to report key/value
 * pairs that match the search criteria passed to the forEachEntryDo function.
 *
 * Handlers take two arguments <key> and <value>:
 *
 *  o  <key> is a key that matches the search criteria
 *  o  <value> is the value stored for key <key> in the searched trie *)

TYPE ActionHandler =
  PROCEDURE ( (* key *) ARRAY OF CHAR, (* value *) Value );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.new( status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new trie object. Returns NIL if the trie object
 * could not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE new ( VAR status : Status ) : <#TrieType#>;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.StoreEntry( trie, key, value, status )
 * ---------------------------------------------------------------------------
 *
 * Stores <value> for <key> in <trie>. Fails if NIL is passed in for <trie>
 * or if a zero-length string is passed in for <key>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE StoreEntry ( trie   : <#TrieType#>;
                       key    : ARRAY OF CHAR;
                       value  : Value;
                   VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.ReplaceEntry( trie, key, value, status )
 * ---------------------------------------------------------------------------
 *
 * Searches for an entry in <trie> whose key exactly matches <key> and re-
 * places its value with <value>. Fails if NIL is passed in for <trie>, if a
 * zero-length string is passed in for <key>, or if no entry is found in
 * <trie> with a key that exactly matches <key>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE ReplaceEntry ( trie   : <#TrieType#>;
                         key    : ARRAY OF CHAR;
                         value  : Value;
                     VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.GetValue( trie, key, value, status )
 * ---------------------------------------------------------------------------
 *
 * Passes the value stored for <key> in <trie> back in <value>. Fails if no
 * value for <key> exists in <trie> or if NIL is passed in for <trie>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE GetValue ( trie   : <#TrieType#>;
                     key    : ARRAY OF CHAR;
                 VAR value  : Value;
                 VAR status : Status );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.forEachEntryDo( trie, prefix, action, status )
 * ---------------------------------------------------------------------------
 *
 * Traverses <trie> visiting all entries whose keys have a common prefix with
 * <prefix> and invokes the action handler passed in for <action> for each
 * entry visited. If an empty string is passed in for <prefix> then every
 * entry in <trie> will be visited. Returns the total number of entries
 * visited. Fails and returns zero if NIL is passed in for <trie> or <action>.
 *
 * Each time <action> is called, the following parameters are passed to it:
 *
 *  o  first parameter :  the key of the visited node
 *  o  second parameter:  the value of the visited node
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE forEachEntryDo ( trie   : <#TrieType#>;
                           prefix : ARRAY OF CHAR;
                           action : ActionHandler;
                       VAR status : Status ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.numberOfEntriesWithPrefix( trie, prefix )
 * ---------------------------------------------------------------------------
 *
 * Returns the number of entries stored in <trie> whose keys have a common
 * prefix with <prefix>. If an empty string is passed in for <prefix>, then
 * the total number of entries stored in <trie> is returned. Fails and
 * returns zero if NIL is passed in for <trie>. *)

PROCEDURE numberOfEntriesWithPrefix ( trie   : <#TrieType#>;
                                      prefix : ARRAY OF CHAR ) : Capacity;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.RemoveEntry( trie, key, status )
 * ---------------------------------------------------------------------------
 *
 * Removes the entry stored for <key> from <trie>. Fails if NIL is passed in
 * for <trie> or if no entry for <key> is stored in <trie>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE RemoveEntry ( trie   : <#TrieType#>;
                        key    : ARRAY OF CHAR;
                    VAR status : Status );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.capacity( trie )
 * ---------------------------------------------------------------------------
 *
 * Returns the total capacity of trie <trie>, returns zero if NIL is passed
 * in for <trie>. *)

PROCEDURE capacity ( trie : <#TrieType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.entryCount( trie )
 * ---------------------------------------------------------------------------
 *
 * Returns the number of entries stored in trie <trie>, returns zero if NIL
 * is passed in for <trie>. *)

PROCEDURE entryCount ( trie : <#TrieType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.isResizable( trie )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the capacity of <trie> can change after <trie> has been
 * instantiated, returns FALSE otherwise. *)

PROCEDURE isResizable ( trie : <#TrieType#> ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Dispose( trie )
 * ---------------------------------------------------------------------------
 *
 * Disposes of trie object <trie> and passes NIL in <trie>. *)

PROCEDURE Dispose ( VAR trie : <#TrieType#> );

END <#ModuleIdent#>.
```

## Splay

```modula-2
DEFINITION MODULE <#ModuleIdent#>;

(* Self-Adjusting Splay Tree *)

FROM Collections IMPORT Capacity, Status;

(* ---------------------------------------------------------------------------
 * Synonyms for status codes
 * ------------------------------------------------------------------------ *)

CONST
  InvalidTree = InvalidCollection;

(* ---------------------------------------------------------------------------
 * Key and Value types
 * ------------------------------------------------------------------------ *)

TYPE
  Key   = <#KeyType#>;
  Value = <#ValueType#>;

(* ---------------------------------------------------------------------------
 * Opaque handle type:  <#ModuleIdent#>.<#TreeType#>
 * ------------------------------------------------------------------------ *)

TYPE <#TreeType#>; (* OPAQUE *)

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.new( status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new splay tree object. Returns NIL if the tree
 * object could not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE new ( VAR status : Status ) : <#TreeType#>;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.StoreEntry( tree, key, value, status )
 * ---------------------------------------------------------------------------
 *
 * Stores <value> for <key> in <tree>. Replaces any existing entry for <key>.
 * Fails if NIL is passed in for <tree>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE StoreEntry ( tree   : <#TreeType#>;
                       key    : Key;
                       value  : Value;
                   VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.GetValue( tree, key, value, status )
 * ---------------------------------------------------------------------------
 *
 * Passes the value stored for <key> in <tree> back in <value>. Fails if no
 * value for <key> exists in <tree> or if NIL is passed in for <tree>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE GetValue ( tree   : <#TreeType#>;
                     key    : Key;
                 VAR value  : Value;
                 VAR status : Status );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.containsKey( tree, key )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if <tree> contains an entry for <key>, returns FALSE if <key>
 * is not present or if NIL is passed in for <tree>. *)

PROCEDURE containsKey ( tree : <#TreeType#>; key : Key ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.RemoveEntry( tree, key, status )
 * ---------------------------------------------------------------------------
 *
 * Removes the entry stored for <key> from <tree>. Fails if NIL is passed in
 * for <tree> or if no entry for <key> is stored in <tree>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE RemoveEntry ( tree   : <#TreeType#>;
                        key    : Key;
                    VAR status : Status );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.capacity( tree )
 * ---------------------------------------------------------------------------
 *
 * Returns the total capacity of tree <tree>, returns zero if NIL is passed
 * in for <tree>. *)

PROCEDURE capacity ( tree : <#TreeType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.entryCount( tree )
 * ---------------------------------------------------------------------------
 *
 * Returns the number of entries stored in tree <tree>, returns zero if NIL
 * is passed in for <tree>. *)

PROCEDURE entryCount ( tree : <#TreeType#> ) : Capacity;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.isResizable( tree )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the capacity of <tree> can change after <tree> has been
 * instantiated, returns FALSE otherwise. *)

PROCEDURE isResizable ( tree : <#TreeType#> ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Dispose( tree )
 * ---------------------------------------------------------------------------
 *
 * Disposes of tree object <tree> and passes NIL in <tree>. *)

PROCEDURE Dispose ( VAR tree : <#TreeType#> );

END <#ModuleIdent#>.
```

## CharArrays

```modula-2
/* Use CHAR or UNICHAR for ValueType */
DEFINITION MODULE <#ModuleIdent#>;

(* Character Array String Handling *)

FROM Collections IMPORT Status, Ordering;


(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.lastStatus()
 * ---------------------------------------------------------------------------
 *
 * Returns the status of the last operation within <#ModuleIdent#>. *)

PROCEDURE lastStatus () : Status;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.CopyChars( chrArr, buffer )
 * ---------------------------------------------------------------------------
 *
 * Copies character array <chrArr> into <buffer> and adds a NUL terminator.
 * Fails if the capacity of <buffer> is insufficient to hold all characters of
 * <chrArr> and the NUL terminator.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE CopyChars ( chrArr : ARRAY OF <#ValueType#>;
                  VAR buffer : ARRAY OF <#ValueType#> );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.CopySlice( chrArr, start, end, buffer )
 * ---------------------------------------------------------------------------
 *
 * Copies slice [start..end] from <chrArr> into <buffer> adding a trailing NUL
 * terminator.  Fails if <start> is greater than <end>, or if the capacity of
 * <buffer> is insufficient to hold the slice and the NUL terminator.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE CopySlice ( chrArr : ARRAY OF <#ValueType#>;
                      start,
                      end    : CARDINAL;
                  VAR buffer : ARRAY OF <#ValueType#> );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.isEq( chrArr1, chrArr2 )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the character arrays <chrArr1> and <chrArr2> match>. *)

PROCEDURE isEq ( chrArr1, chrArr2 : ARRAY OF <#ValueType#> ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.rank( chrArr1, chrArr2 )
 * ---------------------------------------------------------------------------
 *
 * Returns the rank of <chrArr1> relative to <chrArr2> after comparing them
 * using the prevailing collation order setting in module Collation. *)

PROCEDURE rank ( chrArr1, chrArr2 : ARRAY OF <#ValueType#> ) : Ordering;


(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.length( chrArr )
 * ---------------------------------------------------------------------------
 *
 * Returns the length of the character string <chrArr>. *)

PROCEDURE length ( chrArr : ARRAY OF <#ValueType#> ) : CARDINAL;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.TrimWhitespace( chrArr )
 * ---------------------------------------------------------------------------
 *
 * Removes leading and trailing whitespae from <chrArr>. *)

PROCEDURE TrimWhitespace ( VAR chrArr : ARRAY OF <#ValueType#> );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.CollapseWhitespace( chrArr )
 * ---------------------------------------------------------------------------
 *
 * Removes leading, trailing whitespace from <chrArr> and collapses sequences
 * of consecutive whitespace into a single whitespace within <chrArr>. *)

PROCEDURE CollapseWhitespace ( VAR chrArr : ARRAY OF <#ValueType#> );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.AppendChars( chrArr, chars, status )
 * ---------------------------------------------------------------------------
 *
 * Appends <chars> to <chrArr>.  Fails if the operation would exceed the
 * capacity of <chrArr>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE AppendChars ( VAR chrArr : ARRAY OF <#ValueType#>;
                            chars  : ARRAY OF <#ValueType#> );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.InsertChars( chrArr, index, chars )
 * ---------------------------------------------------------------------------
 *
 * Inserts <chars> at index <index> in <chrArr>.  Fails if index is equal or
 * greater than the length of <chrArr>, or if the operation would exceed the
 * capacity of <chrArr>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE InsertChars ( VAR chrArr : ARRAY OF <#ValueType#>;
                            index  : CARDINAL;
                            chars  : ARRAY OF <#ValueType#> );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.ReplaceChars( chrArr, index, chars )
 * ---------------------------------------------------------------------------
 *
 * Replaces <chars> with an equal number of characters stored at index <index>
 * in <chrArr>.  Fails if index is equal or greater than the length of
 * <chrArr>, or if the operation would exceed the capacity of <chrArr>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE ReplaceChars ( VAR chrArr : ARRAY OF <#ValueType#>;
                         index  : CARDINAL;
                         chars  : ARRAY OF <#ValueType#> );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.RemoveChars( chrArr, start, end )
 * ---------------------------------------------------------------------------
 *
 * Removes characters from start index <start> to end index <end> in <chrArr>.
 * Fails if <start> or <end> is equal or greater than the length of <chrArr>,
 * or if <start> is greater than <end>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE RemoveChars ( VAR chrArr : ARRAY OF <#ValueType#>;
                            start,
                            end    : CARDINAL );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Concat2( chrArr1, chrArr2, target )
 * ---------------------------------------------------------------------------
 *
 * Concatenates character arrays <chrArr1> and <chrArr2> into <target>.
 * Fails if the result would exceed the capacity of <target>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE Concat2 ( chrArr1,
                    chrArr2 : ARRAY OF <#ValueType#>;
                 VAR target : ARRAY OF <#ValueType#> );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Concat3( chrArr, start, end )
 * ---------------------------------------------------------------------------
 *
 * Concatenates character arrays <chrArr1>, <chrArr2> and <chrArr3> into
 * <target>.  Fails if the result would exceed the capacity of <target>.
 *
 * A subsequent call to lastStatus() returns the status of the operation. *)

PROCEDURE Concat3 ( chrArr1,
                    chrArr2,
                    chrArr3 : ARRAY OF <#ValueType#>;
                 VAR target : ARRAY OF <#ValueType#> );

END <#ModuleIdent#>.
```

## Strings

```modula-2
/* Use CHAR of UNICHAR for ValueType */
DEFINITION MODULE <#ModuleIdent#>;

(* Dynamic Strings *)

FROM Collections IMPORT Status, Ordering;

(* ---------------------------------------------------------------------------
 * Synonyms for status codes
 * ------------------------------------------------------------------------ *)

CONST
  InvalidString = InvalidCollection;

(* ---------------------------------------------------------------------------
 * Opaque handle type:  <#ModuleIdent#>.<#StringType#>
 * ------------------------------------------------------------------------ *)

TYPE <#StringType#>; (* OPAQUE *) /* String or UniString */

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.new( status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new string object. Returns NIL if the string object
 * could not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE new ( VAR status : Status ) : <#StringType#>;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.newWithChars( chars, status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new string object, initialised with <chars>. Returns
 * NIL if the string object could not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE newWithChars
  ( chars : ARRAY OF Value; VAR status : Status ) : <#StringType#>;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.newWithCapacity( capacity, status )
 * ---------------------------------------------------------------------------
 *
 * Creates and returns a new string object with the given storage capacity.
 * Returns NIL if the string object could not be created.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE newWithCapacity
  ( capacity : CARDINAL; VAR status : Status ) : <#StringType#>;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.status( string )
 * ---------------------------------------------------------------------------
 *
 * Returns the status of the last operation on string object <string>. *)

PROCEDURE status ( string : <#StringType#> ) : Status;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.capacity( string )
 * ---------------------------------------------------------------------------
 *
 * Returns the capacity of string <string>, returns zero if NIL is passed
 * in for <string>. *)

PROCEDURE capacity ( string : <#StringType#> ) : CARDINAL;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.Retain( string )
 * ---------------------------------------------------------------------------
 *
 * Increments the reference count of string object <string>. *)

PROCEDURE Retain ( VAR string : <#StringType#> );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.Release( string )
 * ---------------------------------------------------------------------------
 *
 * Decrements the reference count of string object <string>.  Deallocates the
 * object and passes back NIL if its reference count has reached zero. *)

PROCEDURE Release ( VAR string : <#StringType#> );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.isResizable( string )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the capacity of <string> can change after <string> has been
 * instantiated, returns FALSE otherwise. *)

PROCEDURE isResizable ( string : <#StringType#> ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.AssignChars( string, chars )
 * ---------------------------------------------------------------------------
 *
 * Stores character array <chars> in <string>, overwriting any characters that
 * may be stored in <string>. Fails if the operation would exceed the capacity
 * of <string> or if NIL is passed for <string>. *)

PROCEDURE AssignChars
  ( string : <#StringType#>; chars : ARRAY OF Value );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.CopyChars( string, buffer )
 * ---------------------------------------------------------------------------
 *
 * Copies the character string stored in <string> into <buffer> followed by a
 * terminating NUL terminator.  Fails if NIL is passed in for <string> or if
 * the capacity of <buffer> is insufficient to hold all characters stored in
 * <string> and the NUL terminator. *)

PROCEDURE CopyChars
  ( string : <#StringType#>; VAR buffer : ARRAY OF <#ValueType#> );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.CopySlice( string, start, end, buffer )
 * ---------------------------------------------------------------------------
 *
 * Copies slice [start..end] from <string> into <buffer> adding a trailing NUL
 * terminator.  Fails if NIL is passed in for <string>,  or if <start> is
 * greater than <end>, or if the capacity of <buffer> is insufficient to hold
 * the characters of the specified slice and the NUL terminator. *)

PROCEDURE CopySlice ( string : <#StringType#>;
                      start,
                      end    : CARDINAL;
                  VAR buffer : ARRAY OF <#ValueType#> );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.isEq( string1, string2 )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the character arrays in <string1> and <string2> match.
 * Fails if NIL was passed for <string1> or <string2>. *)

PROCEDURE isEq ( string1, string2 : <#StringType#> ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.rank( string1, string2 )
 * ---------------------------------------------------------------------------
 *
 * Returns the rank of <string1> relative to <string2> after comparing their
 * respective character arrays using the prevailing collation order setting
 * in module Collation. Fails if NIL was passed for <string1> or <string2>. *)

PROCEDURE rank ( string1, string2 : <#StringType#> ) : Ordering;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.matches( string, chars )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the character array in <string> matches <chars>.  Fails if
 * NIL was passed for <string>. *)

PROCEDURE matches
  ( string : <#StringType#>; chars : ARRAY OF <#ValueType#> ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.charAtIndex( string, index )
 * ---------------------------------------------------------------------------
 *
 * Returns the character stored at index <index> in <string>.  Fails if a NIL
 * value was passed in for <string>, if no character exists at <index>, or if
 * <index> is out of bounds. *)

PROCEDURE charAtIndex
  ( string : <#StringType#>; index : CARDINAL ) : Value;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.StoreAtIndex( string, index, char )
 * ---------------------------------------------------------------------------
 *
 * Stores <char> at <index> in <string>.  Replaces any existing character at
 * <index>.  Fails if NIL is passed in for <string> or <index> is equal or
 * greater than the length of the stored string. *)

PROCEDURE StoreAtIndex ( string : <#StringType#>;
                         index  : CARDINAL;
                         char   : <#ValueType#> );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.length( string )
 * ---------------------------------------------------------------------------
 *
 * Returns the length of the character string stored in <string>. Returns zero
 * if NIL is passed in for <string>. *)

PROCEDURE length ( string : <#StringType#> ) : CARDINAL;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.AppendChars( string, chars )
 * ---------------------------------------------------------------------------
 *
 * Appends <chars> to <string>.  Fails if NIL is passed in for <string> or if
 * the operation would exceed the capacity of <string>. *)

PROCEDURE AppendChars ( string : <#StringType#>;
                        chars  : ARRAY OF <#ValueType#> );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.InsertChars( string, index, chars )
 * ---------------------------------------------------------------------------
 *
 * Inserts <chars> at index <index> in <string>.  Fails if NIL is passed in
 * for <string>, if index is equal or greater than the length of <string>, or
 * if the operation would exceed the capacity of <string> *)

PROCEDURE InsertChars ( string : <#StringType#>;
                        index  : CARDINAL;
                        chars  : ARRAY OF <#ValueType#> );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.ReplaceChars( string, index, chars )
 * ---------------------------------------------------------------------------
 *
 * Replaces <chars> with an equal number of characters stored at index <index>
 * in <string>.  Fails if NIL is passed in for <string>, if index is equal or
 * greater than the length of <string>, or if the operation would exceed the
 * capacity of <string>. *)

PROCEDURE ReplaceChars ( string : <#StringType#>;
                         index  : CARDINAL;
                         chars  : ARRAY OF <#ValueType#> );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.RemoveChars( string, start, end )
 * ---------------------------------------------------------------------------
 *
 * Removes characters from start index <start> to end index <end> in <string>.
 * Fails if NIL is passed in for <string>, if <start> or <end> is equal or
 * greater than the length of <string>, or if <start> is greater than <end>. *)

PROCEDURE RemoveChars ( string : <#StringType#>;
                        start,
                        end    : CARDINAL );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.WithCharsDo( string, action )
 * ---------------------------------------------------------------------------
 *
 * Passes the internal character array of <string> and its current length to
 * handler <action> by value.  Fails if NIL is passed in for <string> or 
 * or <action>. *)

TYPE CharArrayHandler =
  PROCEDURE ( (* storedArray *) ARRAY OF <#ValueType#>, (* currLen *) CARDINAL );

PROCEDURE WithCharsDo ( string : <#StringType#>;
                        action : CharArrayHandler );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.WithMutableCharsDo( string, action )
 * ---------------------------------------------------------------------------
 *
 * Passes the internal character array of <string> and its current length to
 * handler <action> by reference.  Fails if NIL is passed in for <string> or 
 * or <action>. *)

TYPE MutableCharArrayHandler =
  PROCEDURE ( (* storedArray *) VAR ARRAY OF <#ValueType#>, (* currLen *) VAR CARDINAL );

PROCEDURE WithMutableCharsDo ( string : <#StringType#>;
                               action : MutableCharArrayHandler );

END <#ModuleIdent#>.
```

## Sort

```modula-2
DEFINITION MODULE <#ModuleIdent#>;

(* In-Place Array Sorting *)

FROM Collections IMPORT SortOrder, Ordering;

(* ---------------------------------------------------------------------------
 * Element type
 * ------------------------------------------------------------------------ *)

TYPE Element = <#ElementType#>;

(* ---------------------------------------------------------------------------
 * Comparison Handler type
 * ---------------------------------------------------------------------------
 *
 * Returns:
 *  o  Precedes if <elem1> precedes <elem2>
 *  o  Equals   if <elem1> is equal to <elem2>
 *  o  Succeeds if <elem1> follows <elem2> *)

TYPE CompareProc = PROCEDURE ( Element, Element ) : Ordering;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.Sort( array, order )
 * ---------------------------------------------------------------------------
 *
 * Sorts <array> in-place according to <order>. *)

PROCEDURE Sort ( VAR array : ARRAY OF Element; order : SortOrder );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.SortWith( array, compare, order )
 * ---------------------------------------------------------------------------
 *
 * Sorts <array> in-place using custom comparison function <compare> according
 * to <order>. *)

PROCEDURE SortWith
  ( VAR array : ARRAY OF Element; compare : CompareProc; order : SortOrder );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.isSorted( array, order )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if <array> is sorted according to <order>, FALSE otherwise. *)

PROCEDURE isSorted
  ( VAR (* CONST *) array : ARRAY OF Element; order : SortOrder ) : BOOLEAN;

END <#ModuleIdent#>.
```
---

[« Chapter 7 : Regex Library](/trijezdci/MOCKA/wiki/MOCKA-Manual-7-Regex-Library) | [Table of Contents](/trijezdci/MOCKA/wiki) | [Chapter 9 : Utilities »](/trijezdci/MOCKA/wiki/MOCKA-Manual-9-Utilities)