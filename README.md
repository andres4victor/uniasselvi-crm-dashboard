# Projeto de Análise de Performance de E-mail Marketing - UNIASSELVI

![Dashboard Screenshot](https://i.pinimg.com/736x/0d/ca/e0/0dcae0c143babc3b345fdf764c6e9ecb.jpg)

## 📖 Sobre o Projeto

Este projeto consiste em um dashboard de Business Intelligence desenvolvido em **Power BI** para monitorar e analisar os resultados das campanhas de e-mail marketing da UNIASSELVI. O objetivo é fornecer uma visão clara e consolidada sobre a performance dos disparos de CRM, permitindo uma tomada de decisão mais estratégica e baseada em dados.

O grande diferencial deste projeto é a sua **automação completa**, que garante a atualização diária dos dados sem qualquer intervenção manual.

## ⚙️ Arquitetura e Fluxo de Dados

O processo de coleta e atualização dos dados é orquestrado por uma automação robusta, utilizando as seguintes ferramentas:

1.  **Salesforce Marketing Cloud**: Diariamente, às 6h da manhã, a plataforma gera e envia o relatório **"Resumos de Envios Recentes"**, contendo os dados das últimas 24 horas.
2.  **E-mail (Outlook/Gmail)**: O relatório é enviado para uma caixa de correio específica, que serve como gatilho para o próximo passo.
3.  **Microsoft Power Automate**: Um fluxo de automação (`flow`) monitora a chegada de novos e-mails. Ao receber o relatório da Salesforce, o Power Automate extrai o anexo (arquivo de dados) e o salva em um local centralizado.
4.  **Power BI**: O dashboard está conectado à fonte de dados alimentada pelo Power Automate. Ele realiza o tratamento, a agregação e a visualização dos dados, atualizando os indicadores de performance automaticamente.

![Fluxo de Automação](https://i.pinimg.com/1200x/ce/6e/76/ce6e760dccefcaa66353708a55c2658d.jpg)

## 📊 Indicadores Monitorados (KPIs)

O dashboard apresenta as métricas mais importantes para a análise de campanhas de e-mail marketing:

*   **Total Enviado**: Número total de e-mails disparados no período.
*   **Total Entregue**: Volume de e-mails entregues com sucesso aos destinatários.
*   **Total Não Entregue / Rejeitado**: Quantidade de e-mails que falharam na entrega (bounces).
*   **Taxa de Entrega (%)**: Percentual de e-mails que chegaram com sucesso à caixa de entrada (`Total Entregue / Total Enviado`).
*   **Taxa de Abertura Única (%)**: Percentual de destinatários únicos que abriram o e-mail.
*   **Taxa de Abertura Total (%)**: Número total de aberturas em relação ao total de e-mails entregues (inclui múltiplas aberturas pelo mesmo usuário).
*   **Taxa de Cliques Exclusivos (%)**: Percentual de destinatários que clicaram em pelo menos um link contido no e-mail.
*   **Taxa de Bounce (%)**: Percentual de e-mails não entregues em relação ao total enviado.
*   **Taxa de Cancelamento de Assinatura (%)**: Percentual de usuários que se descadastraram da lista a partir daquele e-mail.

## 🚀 Tecnologias Utilizadas

*   **Visualização de Dados**: Microsoft Power BI
*   **Automação de Fluxo**: Microsoft Power Automate
*   **Fonte de Dados**: Salesforce Marketing Cloud
*   **Repositório de Dados**: (Ex: SharePoint, OneDrive, Banco de Dados SQL)

## 🎯 Como Utilizar

Este dashboard é uma ferramenta estratégica para a equipe de Experiência e Permanência da UNIASSELVI. Com ele, é possível:

*   Avaliar a saúde e o engajamento da base de contatos.
*   Identificar as campanhas com melhor (e pior) performance.
*   Analisar tendências de abertura, cliques e cancelamentos ao longo do tempo.
*   Otimizar o conteúdo, os horários de envio e a segmentação das campanhas para maximizar os resultados.

## contribuidores

*   [Andres Victor Silva Loures](https://www.linkedin.com/in/andres-victor0loures/)
*   [Gisele Cristina da Silva](https://www.linkedin.com/in/gisele-cristina-da-silva-24338391/)
