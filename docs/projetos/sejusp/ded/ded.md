# DED/SEJUSP - Cadastro e conformidade de Notas Fiscais

Os robôs automatizam etapas do tratamento de notas fiscais referentes ao fornecimento de alimentação às unidades prisionais do estado. As notas fiscais, que estão em processos no SEI, são lidas por uma inteligência artificial. Em seguida, a solução cadastra as notas no Portal de Compras e realiza a conformidade orçamentária das despesas no mesmo portal.

A solução combina dois robôs no Power Automate Desktop e um fluxo no Power Automate Web. O primeiro robô acessa e baixa as notas fiscais. O fluxo Web extrai e organiza suas informações. Por fim, o segundo robô no desktop utiliza essas informações para realizar o cadastro e a conformidade orçamentária no Portal de Compras.

<!-- more -->
## 1. O que os robôs fazem

- [x] Acessam notas fiscais em processos no SEI.
- [x] Baixam as notas fiscais para uma pasta vinculada ao OneDrive.
- [x] Realizam OCR das notas fiscais com IA.
- [x] Enviam o conteúdo para leitura de informações no ChatGPT.
- [x] Registram as informações extraídas em uma planilha do Excel Online.
- [x] Cadastram as notas fiscais no Portal de Compras.
- [x] Realizam a conformidade orçamentária das despesas no Portal de Compras.
- [x] Identificam erros nas etapas realizadas no Portal de Compras, inclusive os relacionados a saldo insuficiente.

## 2. Como funciona? Passo a passo explicado do Automate

1. Primeiro robô do Power Automate Desktop: lê uma planilha com algumas colunas previamente preenchidas pelo operador. Com esses dados, acessa as notas fiscais nos respectivos processos no SEI, baixa os arquivos e os move para uma pasta vinculada ao OneDrive. A inclusão dos arquivos nessa pasta ativa o fluxo do Power Automate Web.

2. Fluxo do Power Automate Web: realiza o OCR[^1] das notas fiscais com o AI Builder[^2]via o conteúdo para leitura de informações através de uma API de inteligência artificial e salva as informações obtidas como variáveis. Em seguida, registra essas informações em uma planilha do Excel Online.

3. Segundo robô do Power Automate Desktop: após ser acionado manualmente, baixa uma cópia da planilha do Excel Online e copia suas informações para a planilha utilizada na primeira etapa, que também é usada pelo setor para outras atividades. Depois, acessa o Portal de Compras para cadastrar as notas fiscais, preenchendo os campos da nota e dos elementos-item de despesa em diferentes abas. Em seguida, realiza a conformidade orçamentária da despesa, preenchendo os demais campos necessários no portal.

## 3. Utilização dos robôs

Antes da primeira etapa, o operador deve preencher as colunas necessárias na planilha utilizada pelo primeiro robô. Após o processamento das notas fiscais pelo fluxo Web, o segundo robô do Power Automate Desktop deve ser acionado manualmente. É necessário configurar a API de inteligência artificial para que o fluxo web execute com êxito.

## 4. Resultados

As informações extraídas das notas fiscais são registradas em uma planilha do Excel Online e, posteriormente, copiadas para a planilha utilizada pelo setor. Os robôs também realizam o cadastro das notas fiscais e a conformidade orçamentária das despesas no Portal de Compras.

Nas etapas realizadas no Portal de Compras, há um robusto controle de erros, para identificar situações como saldo insuficiente.

### Siglas e abreviaturas

[^1]: OCR (Reconhecimento Óptico de Caracteres, do inglês Optical Character Recognition) é uma tecnologia que permite identificar e extrair automaticamente textos presentes em imagens, documentos digitalizados e arquivos PDF, transformando-os em informações digitais que podem ser copiadas, pesquisadas, editadas e processadas por sistemas. Essa tecnologia é muito utilizada na automação de processos, pois elimina a necessidade de digitação manual de informações

[^2] IA Bilder uma ferramenta de Inteligência Artificial integrada ao Power Automate Web, que permite incorporar recursos de IA aos fluxos de automação sem a necessidade de conhecimentos avançados em programação. Com ele, é possível automatizar tarefas como extrair informações de documentos e imagens, reconhecer textos por OCR, classificar documentos, analisar sentimentos e processar dados
