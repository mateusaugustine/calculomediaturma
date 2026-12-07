# Cálculo da média de uma turma

Atividade do Fórum Avaliativo sobre estruturas de repetição.

## Problema identificado

O código original calcula a média de cinco alunos, mas utiliza uma variável e comandos de leitura específicos para cada nota.

Se a turma tivesse 100 alunos, seria necessário criar 100 variáveis e repetir os comandos de entrada para cada um. Isso tornaria o código extenso e difícil de manter.

## Solução proposta

A solução utiliza a estrutura de repetição **PARA...FAÇA**. O programa recebe a quantidade de alunos e repete a leitura das notas conforme o número informado.

A variável `nota` recebe uma nota por vez, enquanto `soma` acumula os valores. Ao final, o programa divide a soma pela quantidade de alunos e apresenta a média da turma.

## Pseudocódigo

```text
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
```

## Exemplo de funcionamento

Considerando uma turma de cinco alunos com as seguintes notas:

| Aluno | Nota |
|---|---:|
| 1 | 7 |
| 2 | 8 |
| 3 | 6 |
| 4 | 9 |
| 5 | 10 |

O cálculo será:

- Soma das notas = 7 + 8 + 6 + 9 + 10 = **40**
- Média da turma = 40 ÷ 5 = **8,00**

## Melhorias obtidas

- Redução da repetição de comandos.
- Reutilização de uma única variável para ler as notas.
- Possibilidade de atender turmas de diferentes tamanhos sem alterar o código.
- Verificação da quantidade de alunos para evitar divisão por zero.

O programa considera que as notas informadas são válidas. A melhoria está na organização e na facilidade de ampliar a solução, pois a leitura de uma nota por aluno continua sendo necessária.
