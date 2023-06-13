## AST Specification ##

### Non-Terminal Nodes ###

#### File Node ####

    fileNode :=
      '(' FILE filenameNode moduleKeyNode moduleNode ')'
      ;

#### Module Nodes ####

    moduleNode :=
      ifcModuleNode | impModuleNode | pgmModuleNode ;

#### Interface Module Node ####

    ifcModuleNode :=
      '(' INTERFACE moduleIdentNode impListNode rxpListNode declListNode ')'
      ;

    alias moduleIdentNode = identNode ;

#### Implementation Module Node ####

    impModuleNode :=
      '(' IMPLEMENTATION moduleIdentNode impListNode defListNode blockNode ')'
      ;

#### Program Module Node ####

    pgmModuleNode :=
      '(' PROGRAM moduleIdentNode impListNode defListNode blockNode ')'
      ;

#### Declaration List Node ####

    declListNode :=
      '(' DECL-LIST defOrDeclNode+ ')'
      ;

#### Definition Or Declaration Node ####

    defOrDeclNode :=
      constDefListNode | typeDefListNode |
      typeDeclListNode| varDeclListNode | procDeclListNode ;

#### Definition List Node ####

    defListNode :=
      '(' DEF-LIST defNode+ ')'
      ;

#### Definition Node ####

    defNode :=
      constDefNode | typeDefNode | varDefNode | procDefNode
      ;

#### Constant Definition Node ####

    constDefNode :=
      '(' CONSTDEF identNode ( typeIdentNode | emptyNode ) exprNode ')'
      ;

    alias typeIdentNode = identNode ;

#### Type Declaration Node ####

    typeDeclNode :=
      '(' TYPEDECL identNode opaqueTypeNode ')'
      ;

#### Type Definition Node ####

    typeDefNode :=
      '(' TYPEDEF identNode typeNode ')'
      ;

#### Type Node ###

    typeNode :=
      derivedTypeNode | aliasTypeNode | subrTypeNode | enumTypeNode | setTypeNode |
      arrayTypeNode | recTypeNode | pointerTypeNode | procTypeNode
      ;

    alias derivedTypeNode = typeIdentNode ;

#### Variable Declaration Node ####

    varDeclNode :=
      '(' VARDECL identNode ( typeIdentNode | anonTypeNode ) ')'
      ;

#### Variable Definition Node ####

    varDefNode :=
      '(' VARDEF identNode ( typeIdentNode | anonTypeNode ) ')'
      ;

#### Anonymous Type Node ####

    anonTypeNode :=
      subrTypeNode | arrayTypeNode | procTypeNode
      ;

#### Procedure Declaration Node ####

    procDeclNode :=
      '(' PROCDECL procSigNode ')'
      ;

#### Procedure Definition Node ####

    procDefNode :=
      '(' PROCDEF procSigNode blockNode ')'
      ;


#### Empty Node ####

    emptyNode := '( EMPTY ')' ;

#### Constant Binding Node ####

    constBindNode :=
      '(' BIND-CONST constIdentNode constBindSpecNode ')'
      ;

    alias constIdentNode = identNode ;

#### Procedure Binding Node ####

    procBindNode :=
      '(' BIND-PROC procIdentNode procBindSpecNode ')'
      ;

    alias procIdentNode identNode ;

#### Procedure Signature Node ####

    procSigNode :=
      '(' PSIG identNode paramListNode retTypeNode ')'
      ;

    alias retTypeNode = typeIdentNode ;

#### Alias Type Node ####

    aliasTypeNode :=
      '(' ALIAS baseTypeNode ')'
      ;

    alias baseTypeNode = typeIdentNode ;

#### Subrange Type Node ####

    subrangeTypeNode :=
      '(' SUBR baseTypeNode rangeNode ')'
      ;

#### Range Node ####

    rangeNode :=
      '(' RANGE lowerBound upperBound ')'
      ;

    alias lowerBound, upperBound = exprNode ;

#### Enumeration Type Node ####

    enumTypeNode :=
      '(' ENUM ( baseTypeNode | emptyNode ) enumValueListNode ')'
      ;

    alias enumValueListNode = identListNode ;

#### Set Type Node ####

    setTypeNode :=
      '(' SET baseTypeNode ')'
      ;

#### Array Type Node ####

    arrayTypeNode :=
      '(' ARRAY baseTypeNode capacityNode ')'
      ;

    alias capacityNode = intValueNode ;

#### Record Type Node ####

    recordTypeNode :=
      '(' RECORD ( baseTypeNode | emptyNode ) fieldListSeqNode ')'
      ;

#### Field List Sequence Node ####

    fieldListSeqNode :=
      '(' FIELD-LIST-SEQ fieldListNode+ ')'
      ;

    alias fieldListNode = varDefNode ;

#### Pointer Type Node ####

    pointerTypeNode :=
      '(' POINTER targetTypeNode ')'
      ;

    alias targetTypeNode = qualidentNode ;

#### Opaque Type Node ####

    opaqueTypeNode :=
      '(' OPAQUE ( allocSizeNode | emptyNode ) ')'
      ;

    alias allocSizeNode = exprNode ;

#### Procedure Type Node ####

    procTypeNode :=
      '(' PROC-TYPE formalTypeListNode retTypeNode ')'
      ;

#### Statement Sequence Node ####

    stmtSeqNode :=
      assignStmtNode | copyStmtNode | procCallNode | returnStmtNode | newStmtNode |
      newArgStmtNode | newCapStmtNode | retainStmtNode | releaseStmtNode | ifStmtNode |
      caseStmtNode | loopStmtNode | whileStmtNode | repeatStmtNode | forStmtNode |
      readStmtNode | readNewStmtNode | writeStmtNode | writeFmtStmtNode | nopStmtNode
      ;

#### Assignment Statement Node ####

    assignStmtNode :=
      '(' ASSIGN tgtDesigNode exprNode ')'
      ;

#### COPY Statement Node ####

    copyStmtNode :=
      '(' tgtDesigNode srcDesigNode ')'
      ;

#### Procedure Call Node ####

    procCallNode :=
      '(' PCALL desigNode argsNode ')'
      ;

#### RETURN Statement Node ###

    returnStmtNode :=
      '(' RETURN exprNode ')'
      ;

#### NEW Statement Node ####

    newStmtNode :=
      '(' NEW desigNode ')'
      ;

#### NEW ARGLIST Statement Node ###

    newArgStmtNode :=
      '(' NEWARG desigNode srcDesigNode ')'
      ;

#### NEW CAPACITY Statement Node ####

    newCapStmtNode :=
      '(' NEWCAP desigNode capacityNode ')'
      ;

    alias capacityNode = exprNode ;

#### RETAIN Statement Node ####

    retainStmtNode :=
      '(' RETAIN desigNode ')'
      ;

#### RELEASE Statement Node ####

    releaseStmtNode :=
      '(' RELEASE desigNode ')'
      ;

#### IF Statement Node ####

    ifStmtNode :=
      '(' IF exprNode stmtSeqNode elsifSeqNode elseStmtNode ')'
      ;

    alias elseStmtNode = stmtSeqNode ;

#### CASE Statement Node ####

    caseStmtNode :=
      '(' SWITCH caseListNode+ ')'
      ;

#### LOOP Statement Node ####

    loopStmtNode :=
      '(' LOOP stmtSeqNode ')'
      ;

#### WHILE Statement Node ####

    whileStmtNode :=
      '(' WHILE exprNode stmtSeqNode ')'
      ;

#### REPEAT Statement Node ####

    repeatStmtNode :=
      '(' REPEAT stmtSeqNode exprNode ')'
      ;

#### FOR Statement Node ####

    forStmtNode :=
      '(' FOR loopVariantNode iterableNode stmtSeqNode ')'
      ;

#### READ Statement Node ####

    readStmtNode :=
      '(' READ chanNode desigNode ')'
      ;

#### READ NEW Statement Node ####

    readNewStmtNode :=
      '(' READNEW chanNode ptrDesigNode ')'
      ;

    alias ptrDesigNode = desigNode ;

#### WRITE Statement Node ####

    writeStmtNode :=
      '(' WRITE chanNode desigNode ')'
      ;

#### WRITE # Statement Node ####

    writeFmtStmtNode :=
      '(' WRITEF chanNode fmtNode desigNode ')'
      ;

#### NOP Statement Node ####

    nopStmtNode :=
      '(' NOP ')'
      ;

### Terminal Nodes ###

#### Filename Node ####

    filenameNode :=
      '(' FILENAME '"' Filename '"' ')'
      ;

    Filename := Basename '.' FileSuffix ;

    Basename := Letter ( Letter | Digit )* ;

    FileSuffix := 'def' | 'ifm' | 'mod' ;

#### Module Key Node ####

    moduleKeyNode :=
      '(' KEY Base16IntValue ')'
      ;

    Base16IntValue := '0x' Base16Digit+ ;

#### Import List Node ####

    impListNode :=
      '(' IMPORT QuotedLibIdent+ ')'
      ;

    QuotedLibIdent := '"' Letter ( Letter | Digit )* '"' ;
    
#### Re-Export List Node ####

    rxpListNode :=
      '(' RE-EXPORT QuotedLibIdent+ ')'
      ;

#### Constant Binding Specifier Node ####

    constBindSpecNode :=
      '(' IDENT ConstBindTarget ')'
      ;

    ConstBindTarget := "COLLATION" | "TLIMIT" ;

#### Procedure Binding Specifier Node ####

    procBindSpecNode :=
      '(' IDENT ProcBindTarget ')'
      ;

    ProcBindTarget :=
      "NEW" | "NEWARG" | "NEWCAP" | "RETAIN" | "RELEASE" | "READ" | "READNEW" |
      "WRITE" | "WRITEF" | "ALLOC" | "APPEND" | "ATINSERT" | "ATREMOVE" |
      "ATSTORE" | "ATVALUE" | "COUNT" | "DEALLOC" | "FIRST" | "LAST" | "LENGTH" |
      "NEXT" | "PREV" | "REMOVE" | "STDIN" | "STDOUT" | "STORE" | "VALUE"
      ;

#### Identifier Node ####

    identNode :=
      '(' IDENT IdentLexeme ')'
      ;

    IdentLexeme := '"' Letter ( Letter | Digit )* '"' ;

#### Qualified Identifier Node ####

    qualidentNode :=
      '(' QUALIDENT IdentLexeme+ ')'
      ;

#### Identifier List Node ####

    identListNode :=
      '(' IDENT-LIST IdentLexeme+ ')'
      ;

#### Integer Value Node ####

    intValNode :=
      '(' INTVAL IntValue ')'
      ;

    IntValue := Base16IntValue | NonZeroDigit Digit* ;

