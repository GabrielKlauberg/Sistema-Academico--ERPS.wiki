# Gerar Mensalidade. 

### DESCRIÇÃO

1. Gera a Mensalidade/Gera um boleto.

### ATORES

1.Funcionário.
2.Aluno.

### PRÉ-CONDIÇÕES

1. [Cadastrar Aluno](https://github.com/GabrielKlauberg/Sistema-Academico--ERPS/wiki/cadastrar-Aluno)
2. 

### FLUXO PRINCIPAL

1. Usuário faz o cadastro dos alunos. 
2. Usuário acessa o cadastro de alunos.
3. Sistema exibe os alunos já cadastrados (exibir todos os campos do cadastro)
4. Usuário seleciona a opção "INCLUIR"
5. Sistema exibe a tela de cadastro de alunos, com os seguintes campos: NOME, TURNO, CURSO, ANO, DISCIPLINA.
6. O usuário preenche todos os campos e clica em "SALVAR"
7. O sistema valida as informações de acordo com as regras: RN1, RN2
8. Sistema exibe mensagem de sucesso "Aluno cadastrado com sucesso"

### FLUXOS ALTERNATIVOS

O nome do aluno pode ser publicado.
1. Sistema valida regra de negocio Rn1

### ESTRUTURAS DE DADOS

(ALUNO)
1. 
2. 
3.
4. 

### REGRAS DE NEGÓCIO

(R1) 

O sistema deve permite que o cadastro de alunos com um nome já existente, se eles tiverem uma matrícula diferente.