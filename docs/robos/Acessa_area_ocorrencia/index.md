---
comments: true
hide:
  - navigation
tags:
  - MGS
---

# Acessa área de ocorrências da MGS

## Informações gerais

| Campo | Informação |
| --- | --- |
| **Autor** | DPGF FJP |
| **Contato do autor** | automatizacaodpgf@fjp.mg.gov.br |
| **Órgão/Entidade** | FJP |
| **Ferramentas** | Power Automate Desktop |

- [x] Faz login no portal do cliente da MGS 
- [x] Navega até a página que contém as marcações do ponto dos empregados da MGS.

--8<-- "docs/overrides/partials/modelo_robo/requisitos_montando_seu_proprio_robo.md"

<div class="grid" markdown>

:fontawesome-solid-1: :octicons-copy-16: [__Copie o código do robô__](https://raw.githubusercontent.com/automatiza-mg/automatizacoes/refs/heads/Inser%C3%A7%C3%A3o_de_novos_robos/docs/robos/loga_ponto_digital/assets/cod_login_ponto_digital.txt)[^1] e cole em um novo fluxo Power Automate Desktop.
{ .card }

:fontawesome-solid-2: Crie a variável de entrada `login_ponto`.
{ .card }

:fontawesome-solid-3: Crie a variável de entrada `senha_ponto`.
{ .card }

</div>

--8<-- "docs/overrides/partials/modelo_robo/ajuda.md"

[^1]: Na nova aba que será aberta, basta apertar ++ctrl+a++ para selecionar todo código e ++ctrl+c++ para copiar.