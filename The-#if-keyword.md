## The #if keyword is another form for "#isNotNull", "#isNull".

## Supported Boolean-expression style:
    boolExpression: 
        SYNTAX OpenBrace nsSyntax? (Comma nsSyntax)* CloseBrace  #BoolFunc      |
        Bool                                                     #BoolLeteral   |
        OpenBrace boolExpression CloseBrace                      #BoolBrace     |
        nsSyntax (Equal | NotEqual) Null                         #BoolNull      |
        nsSyntax                                                 #BoolNsSyntax  |
        boolExpression OpAnd boolExpression                      #BoolOpAnd     |
        boolExpression OpOr  boolExpression                      #BoolOpOr      |
        OpNot boolExpression                                     #BoolOpNot;