# Leitura automatizada de fichas não padronizadas de castração

A Diretoria de Fauna Doméstica (DFAD), da Secretaria de Estado de Meio Ambiente e Desenvolvimento Sustentável de Minas Gerais (SEMAD-MG), recebe fichas de castração de cães e gatos com diferentes layouts. Os documentos podem ser PDFs digitais, digitalizações ou imagens com níveis variados de qualidade, o que torna a transcrição manual trabalhosa.

Para apoiar a extração dessas informações, foi desenvolvido um fluxo no Power Automate Desktop que utiliza uma API de inteligência artificial disponibilizada pelo Automatiza. O fluxo prepara as páginas do documento, solicita a identificação dos campos definidos e organiza os dados retornados em uma planilha Excel para conferência.

<!-- more -->
## 1. O que o robô faz
- [x] Localiza os PDFs na pasta de entrada configurada.
- [x] Processa documentos digitais e digitalizados.
- [x] Prepara as páginas para envio à API de inteligência artificial.
- [x] Solicita a identificação dos campos definidos para as fichas.
- [x] Organiza a resposta e registra os dados na planilha Excel.
- [x] Registra erros e fichas que precisam de análise manual.

## 2. Como funciona?

O usuário salva os PDFs na pasta de entrada do OneDrive e inicia o fluxo no Power Automate Desktop. O fluxo prepara as páginas e envia as solicitações à API. Depois, organiza os resultados na planilha para conferência.

<div align="center">

~~~mermaid
flowchart TD
    A[Início] --> B("<b>Salvar os PDFs na pasta de entrada do OneDrive</b>")
    B --> C("<b>Iniciar o fluxo no Power Automate Desktop</b>")
    C --> D[Preparar as páginas do documento]
    D --> E[Solicitar a extração à API de inteligência artificial]
    E --> F[Organizar os dados retornados]
    F --> G[Preencher a planilha Excel]
    G --> H[Conferir os dados e tratar pendências]
    H --> I[Fim]
~~~
</div>

<center>**A inclusão dos arquivos, o início do fluxo e a conferência dos resultados são feitos pelo usuário.**</center>

## 3. Premissas e limitações

- A leitura pode variar conforme o layout, a resolução, a orientação e a qualidade das imagens do PDF.
- Campos manuscritos, números de microchip e informações parcialmente cortadas podem exigir conferência manual.
- A identificação de uma foto ou de uma assinatura no documento não comprova sua autenticidade.
- Algumas páginas podem ser recusadas pelos filtros da API e precisar de digitação manual.
- O fluxo e o script Python de apoio podem precisar de ajustes conforme os documentos recebidos e os resultados dos testes.
- Os testes realizados ainda não cobriram todas as variações de fichas recebidas pela DFAD.
- O uso depende do acesso à API do Automatiza e dos limites configurados para a chave.

## 4. Resultados

O robô está em fase de aprimoramento. Os testes demonstraram que é possível processar documentos de diferentes formatos, mas a qualidade da extração depende das características de cada PDF. Os dados precisam ser conferidos antes do uso oficial.

Como referência informada pela equipe, a análise manual de um documento pode levar cerca de duas horas para um analista e cerca de quatro horas para uma estagiária. Ainda não foi realizada uma medição formal do tempo do robô em operação contínua no setor.

## 5. Código

O fluxo de fichas não padronizadas foi desenvolvido no Power Automate Desktop e utiliza um script Python para preparar as imagens e as requisições à API de inteligência artificial. O retorno da API é organizado e enviado à planilha Excel. Quando uma página é bloqueada pelo filtro da API, o fluxo registra a ocorrência para tratamento manual.

O código enviado contém referências a conexões e identificadores de planilha. Antes da publicação, é necessário revisar e substituir ou remover esses dados, além de confirmar que nenhum arquivo de chave ou dado de teste seja incluído.

- Fluxo principal: [Fluxo_automate](<https://raw.githubusercontent.com/automatiza-mg/biblioteca-de-robos/refs/heads/main/robos/site/semad/Rob%C3%B4%20Fichas%20N%C3%A3o%20Padronizadas%20-%20c%C3%B3digo%20.txt>)
- Fluxo em Python: [Preparação_ficha](<https://raw.githubusercontent.com/automatiza-mg/biblioteca-de-robos/refs/heads/main/robos/site/semad/preparar_requisicao_ficha.py>)