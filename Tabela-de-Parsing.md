# Noção geral
A ideia da tabela de parsing LL(1) é relacionar uma tupla(Token, RegraGramatical) à uma lista de tokens e regras gramaticais.

# Estruturas
Para realizar isso foi usada a estrutura HashMap, que não passa de uma hash table com relações chave, valor.

Foi representada as classes gramaticais com um ```enum Grammatic```, enquanto os tokens, já implementados, tem seus tipos representados no ```enum TokenType```. Já as possíveis produções que as classes gramaticais podem gerar, e que serão as células da tabela de parsing estão no ```enum Production```.

A tabela de Parsing está definida na classe ParsingTable.

# Funcionamento
Para fazer o papel de tupla foi criada uma classe Key, que é instanciada com ```new Key(tokenType, grammatic)```. Com essa estrutura consigo relacionar o par ```tokenType, grammatic``` com uma ```production``` via HashMap.

A ideia é criar todas as classes gramaticais dentro de ```Grammatic.java```, as possíveis produções das relações entre ```grammatics``` e ```tokenTypes``` em ```Production.java```. E então criar a tabela usando o método ```setRule(tokenType.TOKEN, grammatic.GrammaticClass, production.Production``` na classe ```ParsingTable.java```, que já fazer todo o trabalho de criar os objetos Key e inseri-los no HashTable.