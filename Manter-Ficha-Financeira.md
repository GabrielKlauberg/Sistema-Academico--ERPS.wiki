# Manter Ficha Financeira 

### DESCRIÇÃO

1. O usuário da secretaria acessa o financeiro dos alunos, verifica os pagamentos e as mensalidades em atraso.

### ATORES

1.Funcionário da secretaria.

### PRÉ-CONDIÇÕES

1. [Aluno já Cadastrado](https://github.com/GabrielKlauberg/Sistema-Academico--ERPS/wiki/cadastrar-Aluno)
2. [Aluno em uma Turma](https://github.com/GabrielKlauberg/Sistema-Academico--ERPS/wiki/Cadastrar-Enturmac%C3%A3o)
3. [Gerar Mensalidade](https://github.com/GabrielKlauberg/Sistema-Academico--ERPS/wiki/Gerar-Mensalidade)

### FLUXO PRINCIPAL

1. Usuário acessa a tela de gerenciamento de mensalidades dos alunos.
2.  O sistema mostra todas as mensalidades em aberto do mês e aquelas que estejam vencidas (apenas do ano letivo atual).
3.  Usuário seleciona uma mensalidade de um aluno desejado.
4.  O sistema mostra todo o histórico de pagamentos do aluno.
5.  O sistema mostra ao usuário a situação da mensalidade do aluno em relação as regras de negócio R1, R2 e R3.

### ESTRUTURAS DE DADOS

(Manter a Mensalidade)
1. Aluno
2. Mensalidade (em relação ao mês).
3. Situação da Mensalidade (pago ou em atraso).

### FLUXOS ALTERNATIVOS





### ESTRUTURAS DE DADOS

(Alteração na Enturmação)
1. Turma
2. Aluno
3. Boleto
4. Funcionário 

### REGRAS DE NEGÓCIO

(RN1) Mensalidade Vencida;
* Sistema deve verificar se a mensalidade está vencida e aplicar juros sobre o valor a ser pago.

(RN2) Mensalidade Não Paga;
* Mensalidade não paga até o momento e dentro do prazo do pagamento.

(RN3) Mensalidade Paga.
* Mensalidade paga(com o acréscimo de juros ou não) .