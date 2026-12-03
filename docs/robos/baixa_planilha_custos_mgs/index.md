---
comments: true
hide:
  - navigation
tags:
  - MGS
 
---

# Baixa planilha e detalhamento de custos da MGS

## Informações gerais

| Campo | Informação |
| --- | --- |
| **Autor** | DPGF FJP |
| **Contato do autor** | automatizacaodpgf@fjp.mg.gov.br |
| **Órgão/Entidade** | FJP |
| **Ferramentas** | Power Automate Desktop |

- [x] Faz login no portal do cliente da MGS
- [x] Faz download das planilhas de custo (PDF) e planilha de detalhamento de custos (Excel).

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

[:fontawesome-solid-1: :octicons-copy-16: __Copie o código do robô__](https://raw.githubusercontent.com/automatiza-mg/automatizacoes/refs/heads/Inser%C3%A7%C3%A3o_de_novos_robos/docs/robos/baixa_planilha_custos_mgs/assets/cod_baixar_planilha_custos_mgs.txt)[^1] e cole em um novo fluxo Power Automate Desktop.
{ .card }

:fontawesome-solid-2: Crie a __variável de entrada__ `Login`.
{ .card }

:fontawesome-solid-3: Crie a __variável de entrada__ `Senha` e marque-a como __confidencial__.
{ .card }

:fontawesome-solid-4: __Caso seu computador não esteja configurado para escolher__ o nome dos arquivos baixados, __desative__ as ações das linhas 41, 42, 51 e 52.
{ .card }

</div>

--8<-- "docs/overrides/partials/modelo_robo/ajuda.md"


[^1]: Na nova aba que será aberta, basta apertar ++ctrl+a++ para selecionar todo código e ++ctrl+c++ para copiar.

