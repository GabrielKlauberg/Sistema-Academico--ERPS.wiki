# Cadastrar Disciplína.

### DESCRIÇÃO

1. Efetuar o cadastro do professor no sistema.

### ATORES

1.Funcionário da Secretaria

### PRÉ-CONDIÇÕES

1. Ser responsável por uma disciplina.

### FLUXO PRINCIPAL

1. Usuário acessa o cadastro de professores.
2. Sistema exibe os professores já cadastrados (exibir todos os campos do cadastro).
3. Usuário seleciona a opção "INCLUIR".
4. Sistema exibe a tela de cadastro de professores, com os seguintes campos: NOME, TURNO, CURSO, DISCIPLINA.
5. O usuário preenche todos os campos e clica em "SALVAR".
6. O sistema valida as informações de acordo com as regras: RN1, RN2.
7. Sistema exibe mensagem de sucesso "Professor cadastrado com sucesso".

### FLUXOS ALTERNATIVOS

** Nome de professor duplicado **

1. Sistema valida regra de negocio RN1

### ESTRUTURAS DE DADOS

(Professor)

1. Nome
2. Disciplina á ser Responsável

### REGRAS DE NEGÓCIO

(R1) Validar o nome da aluno
* O sistema deve permitir o cadastro de professores com um nome já existente, se eles tiverem um cadastro diferente.

