# Registro de síntese do projeto GAS

## Objetivo do projeto
Este projeto em Google Apps Script (GAS) implementa um **painel web de indicadores assistenciais e operacionais** para a Hotelaria do Hospital Regional do Cariri. A aplicação serve HTML pelo `doGet()`, monta um painel único em formato de acordeão e busca dados em planilhas Google Sheets para transformar registros operacionais em KPIs, séries históricas, rankings e planos de ação.

## Como a solução está estruturada
- **Camada GAS / servidor:** arquivos `*_Backend.txt` e `Código.gs.txt` concentram as funções que leem planilhas, consolidam os dados e devolvem objetos prontos para o front-end.
- **Camada de interface:** `Index.html.txt` compõe a página principal usando `include()` para injetar os blocos HTML e scripts de cada serviço.
- **Camada visual:** Bootstrap 5 e ApexCharts são usados para layout, cartões KPI, gráficos e interações.
- **Camada de gestão:** existe um fluxo comum de **Plano de Ação (5W2H)** gravado na aba `Planos_Acao`, reaproveitado pelos indicadores.

## O que o painel faz hoje
### 1. Rouparia
É o módulo mais completo do projeto. Ele consolida dados de atendimento, pesagem e rotas para gerar pelo menos quatro visões principais:
- **Percentual de enxoval entregue** e análise de consumo por setor.
- **Taxa de enxoval devolvido após triagem**, com motivos e peças mais devolvidas.
- **Eficiência e custo por paciente-dia**, incluindo benchmarking entre setores.
- **Percentual de cumprimento das rotas**, com análise por turno e falhas.
- Em todos esses blocos, o usuário também pode registrar **causa, ação, responsável, prazo e status** para acompanhamento corretivo.

### 2. CGRSS
O backend de CGRSS já está implementado e calcula indicadores como:
- geração total de resíduos;
- kg por paciente-dia;
- recorte por tipo de resíduo;
- taxa de reciclagem;
- custo estimado;
- retorno financeiro da reciclagem;
- benchmarking/ranking por setor.

O front-end também já possui script para carregar e renderizar esses dados. Porém, no HTML incluído no painel principal, a seção ainda aparece como **“Indicadores em construção”**, o que indica uma inconsistência entre backend/script e a tela publicada.

### 3. Segurança Patrimonial
Há um módulo funcional para três frentes:
- **ocorrências** (volume, tipos, setores críticos, perfil dos envolvidos e turnos);
- **movimentação de bens** (volume, taxa de liberação, setores e motivos);
- **simulados de prontidão** (índice de sucesso, distribuição de resultados, tipos e turnos).

Esse módulo já usa filtros por mês e detalhamento visual com gráficos.

### 4. Hotelaria e Limpeza
As seções de **Hotelaria** e **Limpeza** ainda estão em estágio inicial no front-end e hoje mostram apenas placeholder de “Indicadores em construção”. Além disso, o arquivo `Limpeza_Backend.txt` está nomeado como limpeza, mas o conteúdo atual implementa a função `getDadosSeguranca()`, sinalizando provável sobreposição ou reorganização pendente.

## Fontes de dados mapeadas
O projeto depende principalmente de três planilhas Google:
- uma planilha principal de indicadores (`SPREADSHEET_ID`);
- uma planilha de pesagem/enxoval (`SPREADSHEET_PESO_ID`);
- uma planilha específica de resíduos/CGRSS (`SPREADSHEET_CGRSS_ID`).

Também existe uma planilha adicional usada no módulo de segurança para ocorrências, bens e simulados.

## Leitura executiva
Em síntese, este GAS é um **cockpit operacional hospitalar** voltado para transformar registros de rotina em acompanhamento visual de desempenho. O projeto já tem:
- arquitetura de dashboard consolidada;
- integração com múltiplas planilhas;
- regras de cálculo de KPIs;
- visual moderno com gráficos;
- mecanismo de registro de plano de ação.

Ao mesmo tempo, ele ainda apresenta pontos claros para aprimoramento:
- padronizar nomes/escopo dos módulos;
- concluir as áreas ainda em placeholder;
- alinhar HTML, backend e scripts para evitar partes prontas que não aparecem na interface;
- revisar organização de arquivos para facilitar manutenção.

## Registro para próximos aprimoramentos
Fica registrado que o projeto atual já funciona como base de **monitoramento gerencial por serviço**, com foco prático em Rouparia, Segurança e CGRSS, enquanto Hotelaria/Limpeza ainda precisam de consolidação funcional e visual.
