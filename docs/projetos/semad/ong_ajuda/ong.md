# Leitura automatizada de fichas padronizadas de castração

A Diretoria de Fauna Doméstica (DFAD), da Secretaria de Estado de Meio Ambiente e Desenvolvimento Sustentável de Minas Gerais (SEMAD-MG), recebe fichas de castração de cães e gatos encaminhadas por instituições parceiras. As informações precisam ser analisadas e registradas em planilhas para acompanhamento.

Para apoiar esse trabalho, foi desenvolvido um fluxo no Power Automate Desktop para ler fichas digitais que seguem o modelo padronizado da ONG Ajuda, também utilizado por outras instituições. Como o formato é conhecido e os documentos são nativamente digitais, o robô extrai os campos previstos sem utilizar inteligência artificial e registra as informações em uma planilha Excel.

<!-- more -->
## 1. O que o robô faz
- [x] Localiza os arquivos PDF na pasta de entrada configurada.
- [x] Lê o resumo e as fichas individuais do modelo padronizado.
- [x] Extrai os campos previstos no formulário.
- [x] Registra as informações na planilha Excel configurada.
- [x] Organiza os arquivos nas pastas de processamento do fluxo.

## 2. Como funciona?

O usuário salva o PDF na pasta de entrada do OneDrive e inicia o fluxo no Power Automate Desktop. O robô lê o documento e registra os dados na planilha configurada para aquele analista.

<div align="center">

~~~mermaid
flowchart TD
    A[Início] --> B("<b>Salvar o PDF na pasta de entrada do OneDrive</b>")
    B --> C("<b>Iniciar o fluxo no Power Automate Desktop</b>")
    C --> D[Localizar e ler o PDF]
    D --> E[Extrair os dados das fichas padronizadas]
    E --> F[Preencher a planilha Excel]
    F --> G[Organizar o arquivo processado]
    G --> H[Fim]
~~~
</div>

<center>**A inclusão do arquivo e o início do fluxo são feitos pelo usuário.**</center>

## 3. Premissas e utilização

- O fluxo foi desenvolvido para fichas digitais que seguem o modelo padronizado da ONG Ajuda.
- Alterações no layout ou nos campos da ficha podem exigir ajustes no fluxo.
- Cada analista utiliza sua própria planilha e deve configurar os caminhos das pastas e do arquivo Excel.
- Os dados registrados devem ser conferidos antes de serem utilizados oficialmente.
- Os testes realizados até o momento não abrangeram todas as variações de documentos recebidos pela DFAD.

## 4. Resultados

Em um teste realizado durante o intercâmbio no Automatiza, o robô processou um PDF de aproximadamente 90 páginas em até 10 minutos. Esse resultado corresponde a um teste e ainda não é uma medição de operação contínua no setor.

Como referência informada pela equipe, a análise e o lançamento manual de um documento desse tipo levam cerca de duas horas para um analista. Ainda não foi feita uma medição formal comparando o tempo do robô e o processo manual em produção.

## 5. Código

O fluxo da ONG Ajuda foi desenvolvido no Power Automate Desktop. O código enviado para este projeto lê o resumo da página 3 e as fichas individuais a partir da página 4, extrai as imagens, registra os dados na planilha e move o PDF para a pasta de processados.

O arquivo exportado deverá ser publicado após revisão das referências de conexão e dos identificadores da planilha. Caminhos locais podem precisar de configuração em cada computador.

- Fluxo principal: [Main.txt](<https://raw.githubusercontent.com/automatiza-mg/biblioteca-de-robos/refs/heads/main/robos/site/semad/Rob%C3%B4%20Ajuda%20-%20c%C3%B3digo%20.txt>)