## Tratamento de erros
:8ball: throws -> 

:8ball: try/catch -> Digamos que coloco algo no try, ele vai tentar abrir um arquivo por exemplo, posso tratar com (FilNotFoundExeception e) e mostrar uma mensagem de que não encontrou o arquivo.

:8ball: printStackTrace -> Colocado no catch posso mostrar os erros vermelhos no console

:8ball: finally -> Se adicionado pode ser utilizado como tratamento de erros default, ou seja, vai ser executado com ou sem exception, sempre será executado.

* Para tratar o erro, existem duas formas:  repassar o erro através da cláusula throws, ou tratá-lo através do bloco try/catch.