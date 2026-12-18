# Sistema de Gestão Documental e Automação de Processos

## Aplicação Web para digitalização e controle de processos administrativos

### 1. Contexto e problema

Este projeto surgiu da identificação de dificuldades no processo de recebimento e acompanhamento mensal de documentos enviados por múltiplas unidades administrativas.

O procedimento anterior era realizado por e-mails, o que dificultava a organização dos arquivos, o controle das entregas, a identificação de pendências e a padronização das informações.

### 2. Objetivo

Desenvolver uma aplicação Web capaz de centralizar e automatizar o fluxo de recebimento, armazenamento e acompanhamento de documentos, proporcionando maior organização, rastreabilidade e eficiência operacional.

### 3. Solução desenvolvida

Foi criada uma aplicação Web com interface para envio de documentos, consulta de entregas, disponibilização de modelos padronizados e painel administrativo.

### 4. Principais funcionalidades

- Envio digital de documentos com validação de formatos e regras de negócio.
- Organização automática de arquivos por categoria e período de referência.
- Registro de informações e histórico das submissões.
- Painel de acompanhamento de entregas e pendências.
- Geração automática de comprovantes e notificações por e-mail.
- Rotinas programadas de lembretes e identificação de pendências.
- Administração de cadastros, parâmetros e permissões.
- Tratamento de reenvios e substituição de documentos.
- **Armazenamento e organização automatizada:** os documentos enviados são armazenados no Google Drive, em pastas individualizadas por tipo de documento e mês de referência. Os arquivos são renomeados automaticamente, seguindo um padrão que identifica o local de origem e a competência, garantindo organização, padronização e facilidade de localização.
- **Notificações automáticas por e-mail:** após cada envio, o sistema encaminha uma confirmação ao responsável pela submissão e uma notificação à chefia do RH, informando o recebimento de um novo documento e facilitando o acompanhamento das movimentações.
- **Controle de duplicidade e substituição de arquivos:** antes de concluir um novo envio, o sistema verifica se a unidade já possui um documento registrado para o mesmo tipo e mês de referência. Caso exista um arquivo anterior, apresenta ao usuário a opção de manter o documento existente ou substituí-lo pelo novo. Na substituição, o arquivo anterior é encaminhado à lixeira do Google Drive e o registro é atualizado, evitando duplicidades e mantendo a organização documental.

### 5. Tecnologias utilizadas

- Google Apps Script (JavaScript)
- JavaScript
- HTML5
- CSS3
- Google Sheets
- Google Drive

### 6. Arquitetura e integração

A aplicação utiliza Google Apps Script como ambiente de execução do back-end, com interface desenvolvida em HTML, CSS e JavaScript.

O Google Sheets é utilizado para estruturar e registrar informações, enquanto o Google Drive realiza o armazenamento organizado dos documentos.

A comunicação entre a interface e o back-end permite processar os envios, validar informações e executar operações de forma integrada aos serviços do Google Workspace.

### 7. Competências aplicadas

- Levantamento e análise de requisitos.
- Mapeamento e melhoria de processos.
- Lógica de programação.
- Desenvolvimento de aplicações Web.
- Organização e estruturação de dados.
- Integração entre serviços e sistemas.
- Automação de tarefas e notificações.
- Resolução de problemas e melhoria contínua.

### 8. Participação no desenvolvimento

Atuei na identificação do problema, definição dos requisitos, estruturação do fluxo operacional, especificação das funcionalidades, acompanhamento do desenvolvimento, testes e ajustes da solução, utilizando ferramentas de inteligência artificial como apoio à construção do código.

### 9. Observação

Projeto apresentado em formato de estudo de caso, com informações institucionais e dados operacionais preservados. O sistema original é de uso interno e não possui acesso público.

## DEMONSTRAÇÃO VISUAL

### 1. ORIENTAÇÕES E FLUXO DE ENVIO

![Orientações e fluxo](imagens/01_orientacoes_fluxo.png)

### 2. ENVIO DE DOCUMENTOS

![Envio de documentos](imagens/02_envio_documentos.png)

### 3. CONSULTA E ACOMPANHAMENTO DAS ENTREGAS

![Consulta de entregas](imagens/03_consulta_entregas.png)

### 4. MODELOS PARA PREENCHIMENTO

![Modelos para preenchimento](imagens/04_modelos_documentos.png)

### 5. ADMINISTRAÇÃO DE UNIDADES

![Administração de unidades](imagens/05_administracao_unidades.png)

### 6. LEMBRETES AUTOMÁTICOS

![Lembretes automáticos](imagens/06_administracao_lembretes.png)
