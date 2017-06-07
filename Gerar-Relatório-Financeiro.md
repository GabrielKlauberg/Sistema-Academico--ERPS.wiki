# Gerar Relatório Financeiro

### DESCRIÇÃO

1. Fazer o relatório financeiro.

### ATORES

1. Funcionário da secretaria.
2. Funcionário do setor financeiro.

### PRÉ-CONDIÇÕES

1. Possuir histórico de lançamentos financeiros para gerar o relatório.

### FLUXO PRINCIPAL

1. Usuário acessa a tela do sistema financeiro.
2. O sistema mostra todo o histórico de lançamentos (de acordo com o histórico feito na [Integração do Sistema com o Banco](https://github.com/GabrielKlauberg/Sistema-Academico--ERPS/wiki/Fazer-Integra%C3%A7%C3%A3o-do-Sistema-com-o-Banco)).
3. Usuário seleciona o período que deseja emitir o relatório.
4. Impressão do relatório, mostrando todos os totais e saldos finais do período.

### FLUXOS ALTERNATIVOS
"Possíveis Fluxos"

1. Período de relatório errado (data inicial maior que a final)
2. Período de relatório sem registros.
3. Sistema sem histórico de registros segue com a regra R1.

### ESTRUTURAS DE DADOS

(Gerar Relatório Financeiro)

1. Seleção de Período.
2. Datas Histórico.
3. Histórico.
4. Crédito.
5. Débito.
6. Transferência.
7. Depósito.

### REGRAS DE NEGÓCIO

(RN1) Sistema sem histórico de registros.
* Se o sistema ainda não possuir histórico de registros deverá aparecer no relatório a seguinte mensagem "SISTEMA SEM HISTÓRICO DE REGISTROS FINANCEIROS É NECESSÁRIO QUE FAÇA A INTEGRAÇÃO DO SISTEMA COM O BANCO."


