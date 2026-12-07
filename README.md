Cálculo da média de uma turma
Análise do código original
O código apresentado calcula corretamente a média de cinco alunos, mas exige uma variável e comandos de leitura específicos para cada nota.

Se a turma tivesse 100 alunos, seria necessário criar 100 variáveis e repetir os comandos de entrada para cada um. Isso deixaria o código extenso e dificultaria sua manutenção.
Solução com estrutura de repetição
Para resolver esse problema, utilizei a estrutura PARA...FAÇA. O programa solicita a quantidade de alunos e repete a leitura das notas conforme o número informado.

Uma única variável recebe cada nota, enquanto outra acumula a soma. Ao final, a soma é dividida pela quantidade de alunos.
algoritmo "Media_Da_Turma"
var
   quantidade, aluno: inteiro
   nota, soma, media: real

inicio
   escreva("Informe a quantidade de alunos da turma: ")
   leia(quantidade)

   se quantidade > 0 entao
      soma <- 0

      para aluno de 1 ate quantidade faca
         escreva("Informe a nota do aluno ", aluno, ": ")
         leia(nota)

         soma <- soma + nota
      fimpara

      media <- soma / quantidade

      escreval("A media da turma e: ", media:5:2)
   senao
      escreval("A quantidade de alunos deve ser maior que zero.")
   fimse

fimalgoritmo

Exemplo de funcionamento
Para uma turma de cinco alunos, com as notas abaixo:
Aluno	Nota
1	7
2	8
3	6
4	9
5	10


A soma será 40 e a média será 40 ÷ 5 = 8,00.
Melhorias obtidas
O algoritmo atende turmas de diferentes tamanhos sem precisar alterar os comandos. Também reduz a repetição de código e verifica se a quantidade de alunos é maior que zero, evitando uma divisão por zero.
