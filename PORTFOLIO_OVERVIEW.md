# Projetos e trabalhos

Este documento reúne os projetos que mantenho no GitHub e explica o que foi desenvolvido em cada um. A proposta é facilitar a consulta ao código, às decisões metodológicas e aos resultados disponíveis.

## GridFlow: dados de geração distribuída

Repositório: https://github.com/nasc5/gridflow-aneel-data-platform

Demonstração: https://nasc5.github.io/gridflow-aneel-data-platform/

O GridFlow automatiza a coleta de dados públicos de micro e minigeração distribuída disponibilizados pela ANEEL. O fluxo identifica o recurso no catálogo, faz o download, normaliza os campos e verifica a estrutura dos dados antes de gerar os arquivos utilizados nas análises.

O projeto também mantém um histórico agregado por município e mês. Esse arquivo guarda a quantidade de projetos e a potência instalada, além das informações necessárias para identificar a origem de cada coleta. Não são armazenados identificadores de projetos nem dados pessoais nesse histórico.

**O que já está documentado:**
- Coleta automatizada da base pública da ANEEL.
- Validação de estrutura e registro de checksum SHA-256.
- Consolidação de indicadores por estado e município.
- Histórico mensal agregado.
- Análises de concentração territorial e ferramentas exploratórias de econometria espacial e de painel.

**Limite dos dados:** o mês informado pela ANEEL é a referência do snapshot. Ele não corresponde necessariamente à data de conexão do sistema. Potência instalada também não deve ser interpretada como geração efetiva ou consumo de energia.

Relatório com a última fotografia analisada: https://github.com/nasc5/gridflow-aneel-data-platform/blob/main/docs/real-data-baseline-2026-12.md

## SolarScope: modelagem estatística

Repositório: https://github.com/nasc5/solarscope-statistical-modeling

Demonstração: https://nasc5.github.io/solarscope-statistical-modeling/

O SolarScope reúne procedimentos para preparar dados, ajustar modelos e comparar previsões em séries relacionadas à geração distribuída. A avaliação considera cortes cronológicos, baselines e métricas de erro. Há também rotinas para análise de resíduos, comparação pareada e construção de intervalos de previsão.

A validação temporal depende da quantidade e da continuidade dos snapshots disponíveis. O desenho configurado exige 39 meses distintos: 24 meses para o treinamento inicial, 12 meses de horizonte e 3 meses de teste. O histórico real atualmente disponível não atende a esse requisito. Por isso, o perfil empírico transversal pode ser calculado, mas não há base para afirmar que uma previsão temporal foi validada com esses dados.

## RegulaDocs: documentos regulatórios

Repositório: https://github.com/nasc5/reguladocs-document-intelligence

Demonstração: https://nasc5.github.io/reguladocs-document-intelligence/

O RegulaDocs recebe documentos PDF, extrai o texto por página, divide o conteúdo em trechos e permite localizar passagens relacionadas a uma consulta. Os resultados mantêm referência ao documento e à página de origem.

O repositório inclui avaliação de recuperação lexical e BM25, comparação de rankings e medidas como Precision@k, Recall@k, MRR, MAP@k e nDCG@k. Também há protocolos para consultas sem resposta, documentos conflitantes e tentativas de prompt injection.

As métricas de recuperação avaliam se os trechos relevantes foram encontrados. Elas não comprovam, por si só, que uma resposta está semanticamente correta, que o documento é juridicamente válido ou que sua versão é a aplicável. Essas verificações exigem análise documental e revisão humana.

## EnergiaAssist: API e ferramentas para consultas de energia

Repositório: https://github.com/nasc5/energiaassist-python-agents

Demonstração: https://nasc5.github.io/energiaassist-python-agents/

O EnergiaAssist é uma aplicação FastAPI que organiza consultas do setor elétrico por meio de ferramentas locais e determinísticas. O projeto inclui histórico de sessão, orquestração sequencial, integração opcional com modelo compatível com a API da OpenAI e processamento assíncrono de eventos por uma outbox.

Também foram desenvolvidas rotinas de avaliação offline para verificar abstenção, presença de termos, alegações proibidas, rastreabilidade de evidências e consistência entre avaliações humanas. Os casos de teste são sintéticos e não representam uma avaliação de desempenho em produção.

A entrega de eventos é do tipo at-least-once. Portanto, uma repetição pode ocorrer em determinadas falhas entre o envio ao provedor e o registro local da confirmação. O sistema não deve ser descrito como exactly-once.

## Trabalhos acadêmicos

### Análises Estatísticas

https://github.com/nasc5/Analises_Estatisticas

Reúne trabalhos da graduação em Estatística na UFPB. Entre eles estão um estudo multivariado sobre equipes da NFL na temporada de 2007 e uma comparação de métodos de imputação aplicados a dados de nascidos vivos do DATASUS.

### Raspagem de PDF

https://github.com/nasc5/Raspagem_PDF

Notebook para extrair texto de arquivos PDF, localizar palavras-chave e organizar os resultados em Excel.

### Análise 1

https://github.com/nasc5/Analise-1

Repositório mantido no perfil. A descrição será ampliada depois da revisão dos arquivos que compõem o estudo.

## Ferramentas utilizadas

Python, R, SQL, pandas, NumPy, scikit-learn, FastAPI, SQLite, PostgreSQL, Docker, GitHub Actions, pytest, Ruff e CodeQL.

## Como consultar os projetos

Cada repositório contém instruções próprias de instalação e execução. Os documentos de validação explicam quais bases foram utilizadas, como os indicadores foram calculados e quais conclusões podem ser sustentadas pelos dados disponíveis.

As demonstrações publicadas no GitHub Pages executam recursos no navegador. Elas não correspondem à hospedagem contínua das APIs, bancos de dados ou workers.
