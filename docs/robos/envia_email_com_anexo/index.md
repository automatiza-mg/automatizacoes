---
comments: true
hide:
  - navigation
tags:
  - E-mail
  
---

# Extrai categoria de planilha e envia por e-mail

## Informações gerais

| Campo | Informação |
| --- | --- |
| **Autor** | Francisco Junior|
| **Contato do autor** | francisco.junior@fjp.mg.gov.br |
| **Órgão/Entidade** | FJP |
| **Ferramentas** | Power Automate Desktop<br>Excel |

- [x] Lê uma planilha e identifica os registros de cada categoria 
- [x] Cria uma planilha individual com os dados de cada categoria 
- [x] Envia cada planilha por e-mail ao destinatário definido para a categoria.

--8<-- "docs/overrides/partials/modelo_robo/requisitos_montando_seu_proprio_robo.md"

<div class="grid" markdown>

:fontawesome-solid-1: <a href="assets/planilha_categorias_modelo.xlsx" download="planilha_categorias_modelo.xlsx">__Baixe a planilha de exemplo__</a>. 
{ .card }

[:fontawesome-solid-2: :octicons-copy-16: __Copie o código do robô__](https://raw.githubusercontent.com/automatiza-mg/automatizacoes/refs/heads/Inser%C3%A7%C3%A3o_de_novos_robos/docs/robos/envia_email_com_anexo/assets/cod_envia_email_com_planilha_determinada_categoria.txt)[^1] e cole em um novo fluxo Power Automate Desktop.
{ .card }

:fontawesome-solid-3: __Crie a variável__ `caminhoexcel_planilhageral` com o caminho da planilha mestra excel [^2]
{ .card }

:fontawesome-solid-4: __Crie a variável__ `caminhopasta_salvarplanilhasindividuais`[^3].
{ .card }

:fontawesome-solid-5: __Crie a variável__ `colunacategoria_planilhageral`[^4].
{ .card }

:fontawesome-solid-6: __Defina os destinatários__ de cada categoria na tabela  __tab_regras_categoria_email__, na linha 8 do fluxo do Power Automate Desktop.
{ .card }

</div>

--8<-- "docs/overrides/partials/modelo_robo/ajuda.md"

[^1]: Na nova aba que será aberta, basta apertar ++ctrl+a++ para selecionar todo código e ++ctrl+c++ para copiar.
[^2]: Caso não tenha uma planilha, use a de exemplo baixada no passo 1
[^3]: Caminho da pasta onde será salvo as novas planilhas
[^4]: Coluna da planilha que possui as categorias
