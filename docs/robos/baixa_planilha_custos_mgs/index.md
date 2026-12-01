---
comments: true
hide:
  - navigation
tags:
  - RH
 
---

# Baixa planilha de custos e detalhamento de custos da MGS

## Informações gerais

| Campo | Informação |
| --- | --- |
| **Autor** | DPGF FJP |
| **Contato do autor** | automatizacaodpgf@fjp.mg.gov.br |
| **Órgão/Entidade** | FJP |
| **Ferramentas** | Power Automate Desktop |

- [x] Faz login no portal do cliente da MGS, navega até a página que contém as planilhas de custo (PDF) e planilha de detalhamento de custos (Excel) e faz o download delas.
- [x] Desative as ações 41, 42, 51 e 52 caso seu computador não esteja configurado para escolher o nome dos arquivos baixados.

--8<-- "\robos\00_baixa_planilha_de_custos_e_detalhamento_de_custos_da_mgs\assets\requisitos_montando_seu_proprio_robo_fx.md"

<div class="grid" markdown>

:fontawesome-solid-1: Baixe o <a href="assets/cod_baixar_planilha_custos_mgs.txt" download="cod_baixar_planilha_custos_mgs.txt">__código fonte__</a>.
{ .card }

:fontawesome-solid-2: __Abra__ o arquivo baixado.
{ .card }

:fontawesome-solid-3: __Copie__ o conteúdo com ++ctrl+a++ e, depois, ++ctrl+c++.
{ .card }

:fontawesome-solid-4: Abra um __novo fluxo__ no Power Automate Desktop.
{ .card }

:fontawesome-solid-5: __Cole__ o conteúdo copiado.
{ .card }

:fontawesome-solid-6: Crie a __variável de entrada__ `Login`.
{ .card }

:fontawesome-solid-7: Crie a __variável de entrada__ `Senha` e marque-a como __confidencial__.
{ .card }

</div>

--8<-- "docs/overrides/partials/modelo_robo/ajuda.md"

