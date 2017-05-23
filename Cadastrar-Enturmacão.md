# Cadastrar Enturmação.

### DESCRIÇÃO
1. Efetuar o cadastro de turmas no sistema.

### ATORES
1.Funcionário da Secretária.

### PRÉ-CONDIÇÕES
1. Ter uma pessoa responsável/confiável.

### FLUXO PRINCIPAL

1. Usuário acessa o cadastro das turmas.
2. Sistema exibe as turmas já cadastradas (exibir todos os campos do cadastro).
3. Usuário seleciona a opção "INCLUIR".
4. Sistema exibe a tela de cadastro de turmas, com os seguintes campos: NOME, TURNO, CURSO, ANO, DISCIPLICA.
5. O usuário preenche todos os campos e clica em "SALVAR".
6. O sistema valida as informações de acordo com as regras: RN1, RN2.
7. Sistema exibe mensagem de sucesso "Turma salva com sucesso".

### FLUXOS ALTERNATIVOS

O fluc

### ESTRUTURAS DE DADOS

Turma()
1. Nome
2. Curso
3. Disciplina
4. Ano Letivo

### REGRAS DE NEGÓCIO

(R1) Validar o nome da aluno

O sistema deve permite que o cadastro de alunos com um nome já existente, se eles tiverem uma matrícula diferente.