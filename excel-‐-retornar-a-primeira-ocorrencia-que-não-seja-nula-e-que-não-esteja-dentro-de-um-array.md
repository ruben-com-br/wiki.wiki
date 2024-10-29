Formula libre office

=LOOKUP(2; 1/(A2:A10<>"")/(A2:A10<>"OPCAO 1")/(A2:A10<>"OPCAO 2")/(A2:A10<>"OPCAO 3"); A2:A10)

Esta formula

vai verificar dentro do campo A2-A10

o primeiro valor que não seja vazio

e não esteja denro do seguinte array = ["OPCAO 1","OPCAO 2","OPCAO 3"]