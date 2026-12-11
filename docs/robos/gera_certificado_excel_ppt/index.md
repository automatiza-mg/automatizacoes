---
comments: true
hide:
  - navigation
tags:
  - RH
---

# Gera certificados


## Informações gerais

| **Desenvolvedor**| Núcleo de Desenvolvimento de Soluções em Inovação e Inteligência Artificial |
| ----------- | ------------------------------------ |
| **E-mail**       | escritorio@planejamento.mg.gov.br|
| **Ferramenta**    | Excel com VBA e Power Point |
| **Versão Excel**    | 2016 ou superior |


- [x] Gera certificados a partir de um modelo e de uma lista de informações.
- [x] Salva os certificados em PDF, com o nome da pessoa participante.

## Pré-requisitos

<div class="grid" markdown>

:material-microsoft-excel:  __Excel instalado__ no computador.
{ .card }

:material-file-powerpoint: __Power Point instalado__ no computador.
{ .card }

:material-play-circle: __Aba desenvolvedor__ habilitada no Excel
{ .card }


</div>

## Montando o seu robô

Este é um **protótipo de robô**.
Entenda seu funcionamento e, caso precise, ajuste-o às suas necessidades.

Para dar vida a ele:

<div class="grid" markdown>

:fontawesome-solid-1: :material-file-powerpoint: <a href="./assets/certificado_modelo.pptx" download="Certificado modelo.pptx">__Baixe o certificado-modelo.__</a>
{ .card }

:fontawesome-solid-2: :material-file-powerpoint: __Altere o certificado-modelo__ de acordo com sua preferência, mantendo as caixas de texto da forma como estão. Lembre-se de alterar o nome da secretaria. [^1]
{ .card }

:fontawesome-solid-3: :material-microsoft-excel: <a href="./assets/Planilha_modelo.xlsm" download="Planilha modelo para gerar certificado.xlsm">__Baixe a planilha-modelo.__</a>
{ .card }

:fontawesome-solid-4: :material-microsoft-excel: __Vá nas propriedades da planilha, depois na aba 'Geral' e selecione 'Desbloquear', conforme imagem mais abaixo__
{ .card }

:fontawesome-solid-5: :material-microsoft-excel: __Abra a planilha e habilite seu conteúdo.__
{ .card }

:fontawesome-solid-6: :material-microsoft-excel: __Preencha os dados da planilha de Excel__ sem alterar ou excluir colunas. Mantenha o formato das informações [^2].
{ .card }

:fontawesome-solid-7: :material-microsoft-excel: Clique no botão __'Gerar Certificados'__.
{ .card }


</div>

Para desbloquear o conteúdo da planilha (Passo 4):

![Print propriedades planilha](image.png)


<!--
##Informações extras
Essa automatização foi feita baseada no vídeo <a href= "https://www.youtube.com/watch?v=NXJvP0JAvlw"> __Como Integrar o Excel com o PowerPoint - Gerador de Certificados"__</a>
-->

--8<-- "docs/overrides/partials/modelo_robo/ajuda.md"

[^1]: Não delete as caixas de "Nome completo"; "Nome do evento"; "Qte de horas" e "Data completa". Essas caixas estão interligadas com o excel e, por isso, podem ser movimentadas no slide, não podem ser deletadas. Os demais textos do slide podem ser alterados ou removidos. 

[^2]: No local indicado, cole o caminho do modelo do ppt e o caminho da pasta onde os certificados serão inseridos. Na tabela, preencha os nomes completos dos participantes, o nome do evento, a quantidade de horas e a data completa. Mantenha a quantidade de horas com a palavra "horas". Mantenha a data com o formato __dia__ de __mês__ de __ano__