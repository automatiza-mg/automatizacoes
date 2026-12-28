# **Automatização da instrução processual de valores de compensação previdenciária**

Através do Sistema de Compensação Previdenciária (Comprev), que permite o acerto financeiro entre os regimes previdenciários, o setor de Compensação Previdenciária do Ipsemg - MG processa **valores a receber** e **valores a pagar** referente aos demais entes federados e seus respectivos regimes. 

Esta informação é coletada no sistema do Comprev, sendo necessária a instrução de um processo SEI para cada ente federado e a inclusão dos documentos a cada mês informando os valores, prazos, informações bancárias e outos. Devido à padronização das tarefas e à sua natureza repetitiva, foi desenvolvida a seguinte automação para apoiar as atividades do setor.

## 1. O que o robô faz 
- [x] Acessa o site do Comprev e realiza o download de arquivo `.csv` com informações do mês de competência;
- [x] Para cada item/ente, verifica se já há processo SEI instruído ou se é necessário a criação de novo processo;
- [x] Cria processo SEI;
- [x] Inclui despacho para setor financeiro com informações de compensação previdenciária;
- [x] Inclui documentos em bloco de assinatura.


## 2. Subfluxos e suas funcionalidades no robô 

1. **Main**:  
  Fluxo principal no qual é realizada a seleção do mês de competência e do tipo de processo que se busca realizar, podendo ser referente aos **valores a receber** ou aos **valores a pagar**. Identifica se já existe processo SEI para cada ente listado no `.csv` e, em seguida,  direciona para os subfluxos adequados para cada caso.
2. **extrai_dados_comprev**:
  Acessa o site do Comprev e realiza o download de arquivo `.csv` com informações do mês de competência e tipo de processo;
3. **gera_lista**:  
  Gera listas a partir do arquivo coletado no site do Comprev e lista de processos SEI já existentes. 
4. **api_sei**:   
  Aciona uma chamada HTTP (API do SEI) para fazer os próximos passos, de acordo com o que foi identificado. 
  Adiciona documento despacho em processo SEI com as informações de compensação previdenciária para ser encaminhada ao setor financeiro. Inclui esse despacho em bloco de assinatura. 
  Instrui processo SEI com despacho incial indicando a qual ente federado o processo se refere e o inclui em bloco interno. Grava informação do número do processo, CNPJ e nome identificado do ente em planilha Excel. 


## 3. Pré-requisitos para o funcionamento do robô 

### 3.1. Configurar o navegador Google Chrome: 

  - Desbloquear pop-ups do SEI nas **configurações do navegador**. 
  - Extensão **Power Automate** deverá estar instalada e habilitada. 

### 3.2. Salvar arquivo Excel: 

  - A planilha nomeada “Lista de SEIs de Pagamento” deve estar salva em pasta no computador local antes de o robô começar a rodar. Certifique-se que o cabeçalho da planilha corresponde está organizado da seguinte forma: `Número do SEI(A1)`, `RPPS e RGPS (B1)`, `CNPJ (C1)`. O caminho do arquivo deverá ser incluído na terceira ação do subfluxo “gerar_listas”, qual seja, `Iniciar o Excel`.

### 3.3 Configurar caixa de download - navegação 

  - **Configurações de download** deverão estar programadas para “Perguntar onde salvar cada arquivo antes de fazer download”.
  - Neste processo, as ações de download e upload de documentos ocorrem na caixa de navegação do próprio Windows. A navegação nessa janela é sensível a alteração de visualização dos ícones. A configuração programada é lista detalhada.


## 4. Resultados da execução do robô

Após a execução do robô, o bloco de assinatura deve estar com todos os despachos do mês de competência, conforme informações do Comprev. Ainda, se for o caso, a planilha “Lista de SEIs de Pagamento” deverá estar atualizada com os novos processos criados. 

É possível que o robô pare inesperadamente, seja por problemas na conexão com a internet, instabilidade no SEI, queda de energia, dentre outros. Nesses casos, é necessário verificar qual foi o último despacho incluido no bloco e em qual estágio dele o robô parou. 


## 5. Métricas alcançadas

Após a primeira etapa de extração de dados do site do Comprev (que ocorre apenas uma vez a cada rodagem e dura cerca de 4 minutos), cada verificação na lista de processos e posterior adição de documento no processo e inclusão em bloco no SEI dura, em média, 5 segundos.
