## AST Specification ##

### File Node ###

    fileNode :=
      '(' FILE filenameNode moduleKeyNode moduleNode ')'
      ;

### Filename Node ###

    filenameNode :=
      '(' FILENAME quotedString ')'
      ;

### Module Key Node ###

    moduleKeyNode :=
      '(' KEY Base16IntValue ')'
      ;

### Module Nodes ###

    moduleNode :=
      ifcModuleNode | impModuleNode | pgmModuleNode ;

### Interface Module Node ###

    ifcModuleNode :=
      '(' INTERFACE moduleIdentNode impListNode rxpListNode declListNode ')'
      ;

### Implementation Module Node ###

    impModuleNode :=
      '(' IMPLEMENTATION moduleIdentNode impListNode defListNode blockNode ')'
      ;

### Program Module Node ###

    pgmModuleNode :=
      '(' PROGRAM moduleIdentNode impListNode defListNode blockNode ')'
      ;

### Import Node ###

    impListNode :=
      '(' IMPORT QuotedString+ ')'
      ;
    
### Re-Export List Node ###

    rxpListNode :=
      '(' RE-EXPORT QuotedString+ ')'
      ;

### Declaration List Node ###

    declListNode :=
      (DECL-LIST defOrDeclNode1 ... defOrDeclNodeN)

### Definition Or Declaration Node ###

    defOrDeclNode :=
      constDefListNode | typeDefListNode |
      typeDeclListNode| varDeclListNode | procDeclListNode ;

### Definition List Node ###

    defListNode :=
      '(' DEF-LIST defNode+ ')'
      ;

### Definition Node ###

    defNode :=
      constDefNode | typeDefNode | varDefNode | procDefNode
      ;

### Constant Definition ###

    constDefNode :=
      '(' CONSTDEF identNode ( typeIdentNode | emptyNode ) exprNode ')'
      ;

### Type Declaration ###

    typeDeclNode :=
      '(' OPAQUE identNode ( intValNode | emptyNode ) ')'
      ;

### Type Definition ###

    typeDefNode :=
      '(' TYPEDEF identNode typeNode ')'
      ;

### Variable Declaration ###

    varDeclNode :=
      '(' VARDECL identNode typeNode ')'
      ;

### Variable Definition ###

    varDefNode :=
      '(' VARDEF identNode typeNode ')'
      ;

### Procedure Declaration ###

    procDeclNode :=
      '(' PROCDECL procSigNode ')'
      ;

### Procedure Definition ###

    procDefNode :=
      '(' PROCDEF procSigNode blockNode ')'
      ;

### Constant Binding ###

    constBindNode :=
      '(' BIND-CONST identNode constBindSpecNode ')'
      ;

### Constant Binding Specifier ###

    constBindSpecNode :=
      '(' IDENT ConstBindTarget ')'
      ;

### Constant Binding Target ###

    ConstBindTarget := "COLLATION" | "TLIMIT" ;

### Procedure Binding ###

    procBindNode :=
      '(' BIND-PROC identNode procBindSpecNode ')'
      ;

### Procedure Binding Specifier ###

    procBindSpecNode :=
      '(' IDENT ProcBindTarget ')'
      ;

### Procedure Binding Target ###

    ProcBindTarget :=
      "NEW" | "NEWARG" | "NEWCAP" | "RETAIN" | "RELEASE" |
      "READ" | "READNEW" | "WRITE" | "WRITEF" | "ALLOC" |
      "APPEND" | "ATINSERT" | "ATREMOVE" | "ATSTORE" |
      "ATVALUE" | "COUNT" | "DEALLOC" | "FIRST" | "LAST" |
      "LENGTH" | "NEXT" | "PREV" | "REMOVE" | "STDIN" |
      "STDOUT" | "STORE" | "VALUE"
      ;

### Procedure Signature Node ###

    procSigNode :=
      '(' PSIG identNode paramListNode retTypeNode ')'
      ;

