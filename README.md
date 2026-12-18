# SISTEMA DE GESTÃO DOCUMENTAL E AUTOMAÇÃO DE PROCESSOS

**Aplicação Web para digitalização, organização e acompanhamento de processos administrativos.**

## 1. CONTEXTO E PROBLEMA

O projeto surgiu da identificação de dificuldades no processo mensal de recebimento e acompanhamento de documentos enviados por diversas unidades administrativas.

Anteriormente, os documentos eram encaminhados por e-mail, o que gerava dificuldades para organizar arquivos, controlar entregas, identificar pendências, padronizar informações e acompanhar os prazos.

## 2. OBJETIVO

Desenvolver uma solução Web para centralizar e automatizar o recebimento, armazenamento e acompanhamento dos documentos, proporcionando maior organização, rastreabilidade, padronização e eficiência operacional.

## 3. SOLUÇÃO DESENVOLVIDA

Foi desenvolvida uma aplicação Web integrada ao Google Workspace, com interface para envio de documentos, consulta de entregas, disponibilização de modelos padronizados e painel administrativo.

A solução substituiu o fluxo descentralizado de e-mails por um processo digital integrado, com validações, armazenamento automatizado, notificações e acompanhamento das entregas.

## 4. PRINCIPAIS FUNCIONALIDADES

- **Envio digital de documentos:** formulário com identificação da unidade, mês de referência e responsável pelo envio, incluindo validação dos formatos e das regras de negócio.
- **Armazenamento automatizado:** organização dos documentos no Google Drive em pastas individualizadas por tipo de documento e mês de referência. Os arquivos são renomeados automaticamente, utilizando o nome do local e a competência.
- **Controle de duplicidade:** verificação de documentos já enviados para a mesma unidade, tipo e competência. Quando existe um arquivo anterior, o sistema permite manter o documento existente ou substituí-lo pelo novo.
- **Atualização de documentos:** na substituição, o arquivo anterior é encaminhado à lixeira do Google Drive e o registro correspondente é atualizado.
- **Notificações automáticas:** envio de e-mail de confirmação ao responsável pela submissão e notificação à chefia do RH sobre o recebimento de novos documentos.
- **Acompanhamento de entregas:** painel de consulta por competência e unidade, permitindo visualizar documentos recebidos e identificar pendências.
- **Modelos padronizados:** disponibilização de documentos oficiais para preenchimento e download.
- **Lembretes programados:** envio automático de mensagens para abertura de prazo e alerta de encerramento, com identificação de unidades que ainda possuem pendências.
- **Painel administrativo:** gerenciamento de unidades, contatos, administradores, parâmetros e configurações das notificações.

## 5. RESULTADOS E BENEFÍCIOS

A implantação da aplicação proporcionou melhorias no fluxo de recebimento e acompanhamento dos documentos:

- Centralização dos envios em um único ambiente digital.
- Redução da dependência de e-mails e controles manuais.
- Maior agilidade na identificação de documentos recebidos e pendências.
- Padronização dos arquivos e da estrutura de armazenamento.
- Facilidade de localização e recuperação dos documentos por unidade, tipo e competência.
- Redução de retrabalho decorrente de envios duplicados e documentos desorganizados.
- Automatização das confirmações de recebimento e dos lembretes de prazo.
- Maior rastreabilidade das movimentações e previsibilidade do processo.

## 6. TECNOLOGIAS UTILIZADAS

- Google Apps Script — lógica de back-end e integração com serviços Google.
- JavaScript — lógica de programação e interatividade da aplicação.
- HTML5 — estrutura da interface.
- CSS3 — estilização e responsividade.
- Google Sheets — armazenamento e gerenciamento dos registros.
- Google Drive — armazenamento e organização dos documentos.
- Google Workspace — integração com serviços de e-mail e arquivos.

## 7. ARQUITETURA E INTEGRAÇÃO

A aplicação utiliza uma arquitetura Web integrada aos serviços do Google Workspace.

O Google Apps Script executa as operações de back-end e realiza a comunicação entre a interface e os serviços utilizados.

O Google Sheets mantém os registros e dados de controle, enquanto o Google Drive armazena os documentos enviados em uma estrutura organizada por categoria e competência.

A interface, desenvolvida em HTML, CSS e JavaScript, permite a interação dos usuários com as funcionalidades do sistema e a execução dos processos de forma integrada.

## 8. COMPETÊNCIAS APLICADAS

- Levantamento e análise de requisitos.
- Mapeamento e automação de processos.
- Lógica de programação.
- Desenvolvimento de aplicações Web.
- Organização e estruturação de dados.
- Integração entre sistemas e serviços.
- Automatização de tarefas e notificações.
- Validação de dados e regras de negócio.
- Resolução de problemas e melhoria contínua.

## 9. PARTICIPAÇÃO NO DESENVOLVIMENTO

Atuei na identificação do problema, análise do processo existente, definição dos requisitos, estruturação do fluxo operacional e especificação das funcionalidades.

Também participei da construção da solução, realizando testes, validações e ajustes para adequação às necessidades operacionais.

Utilizei ferramentas de inteligência artificial como apoio ao desenvolvimento e à construção do código, participando da análise, orientação, revisão e validação das funcionalidades implementadas.

## 10. DEMONSTRAÇÃO VISUAL

As imagens abaixo apresentam algumas das principais funcionalidades da aplicação. Os dados e identificações operacionais foram anonimizados para preservar as informações institucionais.

### 01. ORIENTAÇÕES E FLUXO DE ENVIO

Apresentação das instruções, responsabilidades e prazos para encaminhamento dos documentos.

![Orientações e fluxo](imagens/01_orientacoes_fluxo.png)

### 02. ENVIO DE DOCUMENTOS

Interface de envio com identificação da unidade, competência, responsável e anexação dos documentos.

![Envio de documentos](imagens/02_envio_documentos.png)

### 03. CONSULTA E ACOMPANHAMENTO DAS ENTREGAS

Painel de acompanhamento dos documentos recebidos, com consulta por competência e unidade.

![Consulta de entregas](imagens/03_consulta_entregas.png)

### 04. MODELOS PARA PREENCHIMENTO

Repositório de modelos padronizados disponíveis para consulta e download.

![Modelos para preenchimento](imagens/04_modelos_documentos.png)

### 05. ADMINISTRAÇÃO DE UNIDADES

Painel de gerenciamento dos locais participantes do processo.

![Administração de unidades](imagens/05_administracao_unidades.png)

### 06. LEMBRETES AUTOMÁTICOS

Configuração de notificações programadas, mensagens e prazos de envio.

![Lembretes automáticos](imagens/06_administracao_lembretes.png)

## 11. OBSERVAÇÕES

Projeto desenvolvido para atender a uma necessidade real de gestão administrativa na Secretaria Municipal da Saúde de Ribeirão Preto.

A aplicação original é de uso interno e não possui acesso público. Este repositório apresenta o projeto em formato de estudo de caso, com imagens demonstrativas e informações operacionais anonimizadas.
