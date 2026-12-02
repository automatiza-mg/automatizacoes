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

## Pré-requisitos

<div class="grid" markdown>

:material-play-circle: __Power Automate__ na [versão correta](#informacoes-gerais)
{ .card }

:fontawesome-brands-chrome: __Chrome__ como navegador
{ .card }

:simple-gitextensions:  __Extensão Chrome__ para [Power Automate](https://chromewebstore.google.com/detail/microsoft-power-automate/ljglajjnnkapghbckkcmodicjhacbfhk) ativada.
{ .card }

:material-play-circle: __PowerFX ativado.__
{ .card }


</div>

## Montando o seu robô

Este é um **protótipo de robô**.
Entenda seu funcionamento e, caso precise, ajuste-o às suas necessidades.

Para dar vida a ele:


<div class="grid" markdown>

:fontawesome-solid-1: Baixe o __[código fonte](https://raw.githubusercontent.com/automatiza-mg/automatizacoes/refs/heads/Inser%C3%A7%C3%A3o_de_novos_robos/docs/robos/baixa_planilha_custos_mgs/assets/cod_baixar_planilha_custos_mgs.txt)__.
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

