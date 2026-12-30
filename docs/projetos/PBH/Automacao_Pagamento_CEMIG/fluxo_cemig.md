# Robô de Pagamento CEMIG

A Secretaria Municipal de Obras e Infraestrutura (SMOBI) recebe mensalmente entre 400 e 500 faturas de energia elétrica referente aos próprios municipais. Antes da automação, os dados de cada fatura precisavam ser registrados em duas telas distintas do sistema GRP, emissão da Ordem de Execução de Empenho (OEE) e inclusão da Nota Fiscal (NF), totalizando de 800 a 1.000 inserções manuais por mês.
Para reduzir o retrabalho e tornar o processo mais confiável e rastreável, foi desenvolvido um robô em Power Automate Desktop considerando os sistemas legados. A automação consulta os dados preparados em planilha disponibilizada pela CEMIG, registra e tramita as OEE no GRP, lança as respectivas notas fiscais e atualiza os números de protocolos gerados na base de controle.

<!-- more -->

## 1. O que o robô faz

- [x] Abre a planilha de faturas da CEMIG e lê os dados utilizados nos lançamentos (CNPJ, Data vencimento, valor, data emissão, retenção tributária, instalação etc).
- [x] Cria uma Ordem de Execução de Empenho (OEE) no GRP para cada registro processado ( Documento interno do município).
- [x] Inclui os itens e o número de empenho na OEE e realiza as etapas de tramitação previstas no fluxo institucional.
- [x] Registra a Nota Fiscal no GRP e a associa à OEE correspondente.
- [x] Grava na planilha os números da OEE e da NF para consulta e rastreabilidade.
- [x] Salva a planilha e envia informações da execução da automação( início, fim, duração, quantidade, status e mensagem )  ao painel de controle de tempo (Painel visual google app script).

## 2. Como funciona? Passo a passo

O fluxo é iniciado manualmente pelo usuário no Power Automate Desktop. Antes da execução, a base precisa estar preparada e os parâmetros do processo configurados. Em seguida, o robô abre a planilha, acessa o GRP, executa os lançamentos e registra o resultado da execução.

Veja o fluxo do robô:

<div align="center">

```mermaid
flowchart TD
    A[Início] --> B["Preparar a base de faturas e conferir os dados"]
    B --> C["Configurar os parâmetros e iniciar o fluxo no Power Automate Desktop"]
    C --> D["Abrir a planilha Faturas_CEMIG"]
    D --> E["Ler os dados de cada fatura"]
    E --> F["Acessar o GRP"]
    F --> G["Criar a OEE, incluir itens e empenho"]
    G --> H["Tramitar a OEE"]
    H --> I["Lançar a Nota Fiscal vinculada à OEE"]
    I --> J["Salvar os números de OEE e NF na planilha"]
    J --> K["Registrar duração e status no painel de controle"]
    K --> L[Fim]
```

</div>

<center>**A preparação da base, a configuração dos parâmetros e o início do fluxo dependem da atuação do(a) usuário(a).**</center>

## 3. Utilização do robô

Antes de executar o fluxo:

1. Crie ou confira a pasta local de trabalho e ajuste os caminhos para o computador em que o robô será executado.
2. Prepare a base de dados. Salve a base de dados fornecida pela CEMIG, o arquivo de origem em formato HTML com o nome `base_dados` e, na planilha **Faturas_CEMIG**, acessar **Dados > Consultar Conexões**, filtrar o número da fatura global na última coluna, aplicar as alterações e salvar.
3. Confira a planilha `Faturas_CEMIG.xlsx`, especialmente a aba `Fatura_Baixa_Tensao`, e valide os dados das faturas antes do processamento.
4. Configure no Power Automate Desktop os parâmetros utilizados pelos fluxos:
   - `Caminho_excel_PC`: caminho local da planilha `Faturas_CEMIG.xlsx`.
   - `Matricula_usuario` e `senha`: credenciais de acesso ao GRP.
   - `Contrato` e `Empenho`: dados contratuais necessários à criação da OEE.
   - `prestador`: código do fornecedor no GRP utilizado no lançamento da NF.
   - `link_web_painel_gestao_tempo_appScript`: endereço do painel que recebe os dados de execução.
5. Confira o mês e o ano informados na planilha. O fluxo usa esses dados para montar as datas e o nome do arquivo de saída.
6. Feche instâncias da planilha ou do navegador que possam interferir na automação e inicie o fluxo pelo Power Automate Desktop.

## 4. Resultados

Segundo os dados informados para o processo:

- Processo manual: aproximadamente **60 horas** para o volume mensal, com atuação de dois a três agentes publicos.
- Processo automatizado: aproximadamente **19 horas** de execução contínua para o mesmo volume.
- Redução estimada do tempo: **41 horas**, ou cerca de **68%**.

A automação reduz a repetição de lançamentos em telas distintas, diminui a possibilidade de erros de digitação e mantém os identificadores de OEE e NF associados à base de controle, favorecendo a rastreabilidade e futuras conferências.

## 5. Arquivos do fluxo

- Fluxo principal: [Main.txt](<http://raw.githubusercontent.com/automatiza-mg/biblioteca-de-robos/refs/heads/main/robos/Faturas_CEMIG_PBH/main.txt>)
- Preparação e leitura da planilha: [Iniciar_excel.txt](<https://raw.githubusercontent.com/automatiza-mg/biblioteca-de-robos/refs/heads/main/robos/Faturas_CEMIG_PBH/iniciar_excel.txt>)
- Criação e tramitação da OEE: [Criação OEE.txt](<https://raw.githubusercontent.com/automatiza-mg/biblioteca-de-robos/refs/heads/main/robos/Faturas_CEMIG_PBH/Cria%C3%A7%C3%A3o%20OEE.txt>)
- Lançamento da Nota Fiscal: [Lancamento_NF.txt](<https://raw.githubusercontent.com/automatiza-mg/biblioteca-de-robos/refs/heads/main/robos/Faturas_CEMIG_PBH/Lancamento_NF.txt>)
- Registro do tempo e do status: [Tempo_de_fluxo.txt](<https://raw.githubusercontent.com/automatiza-mg/biblioteca-de-robos/refs/heads/main/robos/Faturas_CEMIG_PBH/Tempo_de_fluxo.txt>)