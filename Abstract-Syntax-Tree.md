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
      (DEFMOD moduleIdentNode impListNode reexpListNode defnListNode)

### Implementation Module Node ###

    impModuleNode :=
      (IMPMOD moduleIdentNode impListNode declListNode blockNode)

### Program Module Node ###

    pgmModuleNode :=
      (PGMMOD moduleIdentNode impListNode declListNode blockNode)