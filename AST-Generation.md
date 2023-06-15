## Modula-2 Source to AST ##

### Non-Terminals ###

#### Source File ####

The **filename** of a source file, its checksum, called **module key** and its contained source code,
called **compilation unit** are encoded in the **root node** of the AST, called a
[File Node](https://github.com/m2sf/m2c/wiki/Abstract-Syntax-Tree#file-node).

An interface source file `Foobar.def` is encoded as

    (FILE (FILENAME "Foobar.def") (Key 0xDEADBEEF) (INTERFACE ...))

An implementation source file `Foobar.mod` is encoded as

    (FILE (FILENAME "Foobar.mod") (Key 0xCAFEBABE) (IMPLEMENTATION ...))

A program source file `FooProg.mod` is encoded as

    (FILE (FILENAME "FooProg.mod") (Key 0xCAFED00D) (PROGRAM ...))

#### Interface Module ####

Module identifier, import list, re-export list, definitions and declarations of an interface
module are encoded in an
[Interface Module Node](https://github.com/m2sf/m2c/wiki/Abstract-Syntax-Tree#interface-module-node).

    INTERFACE MODULE Foobar;
    ...
    END Foobar.

is encoded as

    (INTERFACE (IDENT Foobar)
      (IMPORT ...)
      (RE-EXPORT ...)
      (DECL-LIST ...))

#### Implementation Module ####

Module identifier, import list, definitions and initialisation code of an implementation
module are encoded in an
[Implementation Module Node](https://github.com/m2sf/m2c/wiki/Abstract-Syntax-Tree#implementation-module-node).

    IMPLEMENTATION MODULE Foobar;
    ...
    END Foobar.

is encoded as

    (IMPLEMENTATION (IDENT Foobar)
      (IMPORT ...)
      (DEF-LIST ...)
      (INIT ...))

#### Program Module ####

Module identifier, import list, definitions and execution code of a program
module are encoded in a
[Program Module Node](https://github.com/m2sf/m2c/wiki/Abstract-Syntax-Tree#program-module-node).

    MODULE FooProg;
    ...
    END FooProg.

is encoded as

    (PROGRAM (IDENT FooProg)
      (IMPORT ...)
      (DEF-LIST ...)
      (EXEC ...))
