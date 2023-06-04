## AST Specification ##

### File Node ###

    fileNode :=
      (FILE filenameNode moduleKeyNode moduleNode)

### Filename Node ###

    filenameNode :=
      (FNAME "filename.type")

### Module Key Node ###

    moduleKeyNode :=
      (KEY 0xNNNNNNNN)

### Module Nodes ###

    moduleNode :=
      defModuleNode | impModuleNode | pgmModuleNode ;

### Definition Module Node ###

    defModuleNode :=
      (DEFMOD moduleIdentNode importNode defnListNode)

### Implementation Module Node ###

    impModuleNode :=
      (IMPMOD moduleIdentNode importNode declListNode blockNode)

### Program Module Node ###

    pgmModuleNode :=
      (PGMMOD moduleIdentNode importNode declListNode blockNode)

### Import Node ###

    importNode :=
      (IMPORT impListNode rxpListNode)
    
### Import List Node ###

    impListNode :=
      (IDENTLIST "libIdent1" ... "libIdentN")

### Re-Export List Node ###

    rxpListNode :=
      (IDENTLIST "libIdent1" ... "libIdentN")

### Definition List Node ###

    defnListNode :=
      constDefnListNode | typeDefnListNode | varDefnListNode | procDefnListNode ;

### Constant Definition List Node ###

    constDefnListNode :=
      (CONSTDEFLIST constDefnNode1 ... constDefnNodeN)

### Type Definition List Node ###

    typeDefnListNode :=
      (TYPEDEFLIST typeDefnNode1 ... typeDefnNodeN)

### Variable Definition List Node ###

    varDefnListNode :=
      (VARDEFLIST varDefnNode1 ... varDefnNodeN)

### Procedure Definition List Node ###

    procDefnListNode :=
      (PROCDEFLIST procDefnNode1 ... procDefnNodeN)

### Constant Definition Node ###

    constDefnNode :=
      constBindNode | constDeclNode ;

### Constant Binding Node ###

    constBindNode :=
      (CONSTBIND identNode exprNode)

### Type Definition Node ###

    typeDefnNode :=
      (TYPEDEF identNode typeNode)

### Procedure Definition Node ###

    procDefnNode :=
      (PROCDEF procBindNode procSigNode)

### Procedure Binding Node ###

    procBindNode :=
      (BINDTO "NEW") | (BINDTO "NEW+") | (BINDTO "NEW#") | (BINDTO "RETAIN") | (BINDTO "RELEASE") |
      (BINDTO "READ") | (BINDTO "READNEW") | (BINDTO "WRITE") | (BINDTO "WRITEF") | (BINDTO "Ident")

### Procedure Signature Node ###

    procSigNode :=
      (PSIG identNode paramListNode retTypeNode)

