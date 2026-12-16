# Modula-2 Template Library

## Templates

- [AAT](#aat)
- [DEQ](#deq)
- [FIFO](#fifo)
- [KVS](#kvs)
- [LIFO](#lifo)
- [PQ](#pq)
- [Patricia](#patricia)
- [Splay](#splay)

---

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

```

## FIFO

```modula-2

```

## KVS

```modula-2

```

## LIFO

```modula-2

```

## PQ

```modula-2

```

## Patricia

```modula-2

```

## Splay

```modula-2

```