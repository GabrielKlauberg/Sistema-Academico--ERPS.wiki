# Gerar Mensalidade. 

### DESCRIÇÃO

1. Gera a Mensalidade/Gera um boleto.

### ATORES

1.Funcionário.

2.Aluno.

### PRÉ-CONDIÇÕES

1. [Cadastrar Aluno](https://github.com/GabrielKlauberg/Sistema-Academico--ERPS/wiki/cadastrar-Aluno)

### FLUXO PRINCIPAL

1. Usuário acessa o emissor do boleto. 
2. Usuário exibe os boletos pendentes a serem gerados e os que já foram pagos.
3. Usuário seleciona "Gerar Boleto".
4. Sistema exibe a tela o boleto emitido, com os seguintes campos: Nome, Curso, Turno, Valor, Juros e Condições de Taxas(caso o vencimento do boleto).
5. O usuário preenche todos os campos e clica em "Emitir".
6. Sistema exibe mensagem de sucesso "Mensalidade gerada com sucesso".

### FLUXOS ALTERNATIVOS
  
* N/A

### ESTRUTURAS DE DADOS

(Gerar Boleto)
1. Nome do Pagador.
2. Valor a pagar.
3. Método de pagamento. 

### REGRAS DE NEGÓCIO

(R1) Gerar Segunda Via.

* Gera a segunda via de boleto.

(R2) Boleto Vencido.

* Gera um novo boleto com os juros adicionados ao valor total do mês.