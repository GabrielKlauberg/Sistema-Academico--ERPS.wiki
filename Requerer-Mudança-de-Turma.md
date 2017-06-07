# Requerer Mudança de Turma.

### DESCRIÇÃO

1. Fazer um pedido de transferencia de um aluno para outra turma.

### ATORES

1.Funcionário da secretaria.

2.Aluno.

### PRÉ-CONDIÇÕES

1. [Aluno já Cadastrado](https://github.com/GabrielKlauberg/Sistema-Academico--ERPS/wiki/cadastrar-Aluno)
2. [Aluno em uma Turma](https://github.com/GabrielKlauberg/Sistema-Academico--ERPS/wiki/Cadastrar-Enturmac%C3%A3o)

### FLUXO PRINCIPAL

1. Aluno vem até a secretaria e faz um pedido para mudar de turma.
2. Usuário funcionário do caixa acessa a tela de enturmação.
3. Sistema mostra a seleção de turmas (apenas do ano letivo atual).
4. Usuário seleciona turma desejada.
5. Sistema vai exibir alunos já enturmados naquela turma(se houver)
6. Usuário seleciona consulta de alunos.
7. Sistema exibe tela de alunos daquele curso.
8. Requerimento é emitido e uma ordem de transferência é concluída.
9. [Realizar Enturmação](https://github.com/GabrielKlauberg/Sistema-Academico--ERPS/wiki/Cadastrar-Enturmac%C3%A3o)

### FLUXOS ALTERNATIVOS

"Limite de pessoas" 

1. Usuário seleciona mais alunos do que permite no cadastro da turma.
2. O sistema exibe mensagem "Limite de turma ultrapassado".
3. O sistema não efetua a enturmação.

### ESTRUTURAS DE DADOS

(Alteração na Enturmação)
1. Turma
2. Aluno
3. Boleto
4. Funcionário 

### REGRAS DE NEGÓCIO

(RN1) Validar limite de alunos por turma.

* Sistema deve consultar o limite de alunos por turma.
* Se o limite for ultrapassado, não permitir enturmação.

(RN2) Validar dependências da biblioteca.

* Sistema não deve permitir enturmação de alunos que possuem débitos na biblioteca.

(RN3) Validar dependência financeira.

* Sistema não deve permitir enturmação de alunos que possuem débitos financeiros.