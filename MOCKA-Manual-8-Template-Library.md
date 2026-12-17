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

CONST Default = ByCodepoint;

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

## Strings

```modula-2
DEFINITION MODULE <#ModuleIdent#>;

(* Dynamic Strings *)

FROM Collections IMPORT Status, Ordering;

(* ---------------------------------------------------------------------------
 * Synonyms for status codes
 * ------------------------------------------------------------------------ *)

CONST
  InvalidString = InvalidCollection;

(* ---------------------------------------------------------------------------
 * Value type
 * ------------------------------------------------------------------------ *)

TYPE
  Value = <#ValueType#>; /* CHAR or UNICHAR */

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
 * function:  <#ModuleIdent#>.capacity( string, status )
 * ---------------------------------------------------------------------------
 *
 * Returns the capacity of string <string>, returns zero if NIL is passed
 * in for <string>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE capacity ( string : <#StringType#>; VAR status : Status ) : CARDINAL;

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
 * Decements the reference count of string object <string>.  Deallocates the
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
 * function:  <#ModuleIdent#>.AssignChars( string, chars, status )
 * ---------------------------------------------------------------------------
 *
 * Stores character array <chars> in <string>, overwriting any characters that
 * may be stored in <string>. Fails if the operation would exceed the capacity
 * of <string> or if NIL is passed for <string>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE AssignChars
  ( string : <#StringType#>; chars : ARRAY OF Value; VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.CopyChars( string, buffer, status )
 * ---------------------------------------------------------------------------
 *
 * Copies the character string stored in <string> into <buffer> followed by a
 * terminating NUL terminator.  Fails if NIL is passed in for <string> or if
 * the capacity of <buffer> is insufficient to hold all characters stored in
 * <string> and the NUL terminator.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE CopyChars ( string : <#StringType#>;
                  VAR buffer : ARRAY OF Value;
                  VAR status : Status );

(* Copies slice [start..end] from <str> into <buf> with a trailing NUL. *)
PROCEDURE CopySlice ( str : <#StringType#>; start, end : CARDINAL;
                      VAR buf : ARRAY OF Value; VAR res : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.CopySlice( string, start, end, buffer, status )
 * ---------------------------------------------------------------------------
 *
 * Copies slice [start..end] from <string> into <buffer> adding a trailing NUL
 * terminator.  Fails if NIL is passed in for <string>,  or if <start> is
 * greater than <end>, or if the capacity of <buffer> is insufficient to hold
 * the characters of the specified slice and the NUL terminator.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE CopySlice ( string : <#StringType#>;
                      start,
                      end    : CARDINAL;
                  VAR buffer : ARRAY OF Value;
                  VAR status : Status );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.isEq( string1, string2, status )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the character arrays in <string1> and <string2> match. Fails
 * if NIL was passed for <string1> or <string2>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE isEq ( string1, string2 : <#StringType#>; VAR status : Status ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.rank( string1, string2, status )
 * ---------------------------------------------------------------------------
 *
 * Returns the rank of <string1> relative to <string2> after comparing their
 * respective character arrays using the prevailing collation order setting
 * in module Collation. Fails if NIL was passed for <string1> or <string2>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE rank ( string1, string2 : <#StringType#>; VAR status : Status ) : Ordering;

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.matches( string, chars, status )
 * ---------------------------------------------------------------------------
 *
 * Returns TRUE if the character array in <string> matches <chars>.  Fails if
 * NIL was passed for <string>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE matches
  ( string : <#StringType#>; chars : ARRAY OF Value; VAR status : Status ) : BOOLEAN;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.charAtIndex( string, index, status )
 * ---------------------------------------------------------------------------
 *
 * Returns the character stored at index <index> in <string>.  Fails if a NIL
 * value was passed in for <string>, if no character exists at <index>, or if
 * <index> is out of bounds.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE charAtIndex
  ( string : <#StringType#>; index : CARDINAL; VAR status : Status ) : Value;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.StoreAtIndex( string, index, char, status )
 * ---------------------------------------------------------------------------
 *
 * Stores <char> at <index> in <string>.  Replaces any existing character at
 * <index>.  Fails if NIL is passed in for <string> or <index> is equal or
 * greater than the length of the stored string.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE StoreAtIndex ( string : <#StringType#>;
                         index  : CARDINAL;
                         char   : Value;
                     VAR status : Status );

(* ---------------------------------------------------------------------------
 * function:  <#ModuleIdent#>.length( string, status )
 * ---------------------------------------------------------------------------
 *
 * Returns the length of the character string stored in <string>. Returns zero
 * if NIL is passed in for <string>.
 *
 * The status of the operation is passed in <status> *)

PROCEDURE length ( string : <#StringType#>; VAR status : Status ) : CARDINAL;

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.AppendChars( string, chars, status )
 * ---------------------------------------------------------------------------
 *
 * Appends <chars> to <string>.  Fails if NIL is passed in for <string> or if
 * the operation would exceed the capacity of <string>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE AppendChars ( string : <#StringType#>;
                        chars  : ARRAY OF Value;
                    VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.InsertChars( string, index, chars, status )
 * ---------------------------------------------------------------------------
 *
 * Inserts <chars> at index <index> in <string>.  Fails if NIL is passed in
 * for <string>, if index is equal or greater than the length of <string>, or
 * if the operation would exceed the capacity of <string>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE InsertChars ( string : <#StringType#>;
                        index  : CARDINAL;
                        chars  : ARRAY OF Value;
                    VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.ReplaceChars( string, index, chars, status )
 * ---------------------------------------------------------------------------
 *
 * Replaces <chars> with an equal number of characters stored at index <index>
 * in <string>.  Fails if NIL is passed in for <string>, if index is equal or
 * greater than the length of <string>, or if the operation would exceed the
 * capacity of <string>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE ReplaceChars ( string : <#StringType#>;
                         index  : CARDINAL;
                         chars  : ARRAY OF Value;
                     VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.RemoveChars( string, start, end, status )
 * ---------------------------------------------------------------------------
 *
 * Removes characters from start index <start> to end index <end> in <string>.
 * Fails if NIL is passed in for <string>, if <start> or <end> is equal or
 * greater than the length of <string>, or if <start> is greater than <end>.
 *
 * The status of the operation is passed back in <status>. *)

PROCEDURE RemoveChars ( string : <#StringType#>;
                        start,
                        end    : CARDINAL;
                    VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.withCharsDo( string, action, status )
 * ---------------------------------------------------------------------------
 *
 * Passes the internal character array of <string> and its current length to
 * handler <action> by value.  Fails if NIL is passed in for <string> or 
 * or <action>.
 *
 * The status of the operation is passed back in <status>. *)

TYPE CharArrayHandler =
  PROCEDURE ( (* storedArray *) ARRAY OF Value, (* currLen *) CARDINAL );

PROCEDURE withCharsDo ( string : <#StringType#>;
                        action : CharArrayHandler;
                    VAR status : Status );

(* ---------------------------------------------------------------------------
 * procedure:  <#ModuleIdent#>.withMutableCharsDo( string, action, status )
 * ---------------------------------------------------------------------------
 *
 * Passes the internal character array of <string> and its current length to
 * handler <action> by reference.  Fails if NIL is passed in for <string> or 
 * or <action>.
 *
 * The status of the operation is passed back in <status>. *)

TYPE MutableCharArrayHandler =
  PROCEDURE ( (* storedArray *) VAR ARRAY OF Value, (* currLen *) VAR CARDINAL );

PROCEDURE withMutableCharsDo ( string : <#StringType#>;
                               action : MutableCharArrayHandler;
                           VAR status : Status );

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