---
comments: true
hide:
  - navigation
tags:
  - E-mail
  
---

# Extrai categoria de planilha mestra e envia por e-mail

## Informações gerais

| Campo | Informação |
| --- | --- |
| **Autor** | Francisco |
| **Contato do autor** | francisco.junior@fjp.mg.gov.br |
| **Órgão/Entidade** | FJP |
| **Ferramentas** | Power Automate Desktop<br>Excel |

- [x] O robô lê uma planilha mestra e identifica os registros de cada categoria 
- [x] Cria uma planilha individual com os dados de cada categoria 
- [x] Envia cada planilha por e-mail ao destinatário definido para a categoria.
- [x] Etapa 6 contém uma planilha de exemplo
- [x] Você deve definir os destinatários de cada categoria na tabela tab_regras_categoria_email

--8<-- "docs/overrides/partials/modelo_robo/requisitos_montando_seu_proprio_robo.md"

<div class="grid" markdown>

:fontawesome-solid-1: <a href="assets/planilha_categorias_modelo.xlsx" download="planilha_categorias_modelo.xlsx">__Baixe a planilha de exemplo__</a>. 
{ .card }

:fontawesome-solid-2: __Baixe__ o [código fonte](https://raw.githubusercontent.com/automatiza-mg/automatizacoes/refs/heads/Inser%C3%A7%C3%A3o_de_novos_robos/docs/robos/envia_email_com_anexo/assets/cod_envia_email_com_planilha_determinada_categoria.txt).
{ .card }

:fontawesome-solid-3: __Abra__ o arquivo baixado.
{ .card }

:fontawesome-solid-4: __Copie o conteúdo__ com ++ctrl+a++ e, depois, ++ctrl+c++.
{ .card }

:fontawesome-solid-5: Abra um __novo fluxo__ no Power Automate Desktop.
{ .card }

:fontawesome-solid-6: __Cole__ o conteúdo copiado.
{ .card }

:fontawesome-solid-7: __Crie a variável__ caminhoexcel_planilhageral com o caminho da planilha mestra excel [^1]
{ .card }

:fontawesome-solid-8: __Crie a variável__ caminhopasta_salvarplanilhasindividuais[^2].
{ .card }

:fontawesome-solid-8: __Crie a variável__ colunacategoria_planilhageral[^3].
{ .card }


</div>

--8<-- "docs/overrides/partials/modelo_robo/ajuda.md"

[^1] Caso não tenha uma planilha, use a de exemplo baixada no passo 1
[^2] Caminho da pasta onde será salvo as novas planilhas
[^3] Coluna da planilha que possui as categorias
