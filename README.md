# Extração de dados — Virtual TI

Consultas SQL e documentação da apuração de **FAIA** e **FARC** do fornecedor
**Virtual TI**, a partir da base do **CA Service Desk Manager** (`mdb`).

A consulta lê só o SDM e entrega os chamados da Virtual TI numa **única
tabela**, com a coluna `Contagem` (`24x7` ou `Horário TCU`) dizendo a janela
de contagem de cada chamado.

**Regra contratual:** o Edital PE 90028/2025 (Anexo VII) define as metas por
Tipo + Prioridade, os fatores FAIA e FARC, a cobertura (Contagem: 24x7 e
Horário TCU) e a terminologia. **Mecânica operacional preservada:** Primeiro
Atendimento, Tempo Primeiro Atendimento e Tempo de Atendimento seguem a lógica
operacional consolidada na Decision e adaptada à posse da Virtual TI (a mesma
da versão publicada `15dbe62`), e não a leitura literal dos marcos T0/T1/T2 do
Anexo VII; o Tempo de Atendimento não conta desde a abertura do chamado. A
rastreabilidade está em
[`docs/virtual-calculation.md`](docs/virtual-calculation.md#13-rastreabilidade).

Fonte oficial do pacote de Edital e anexos (PE 90028/2025, Comprasnet):
<https://comprasnet.gov.br/ConsultaLicitacoes/download/download_editais_detalhe.asp?coduasg=30001&modprp=5&numprp=900282025>.
Os feriados vêm do calendário do TCU guardado na consulta `FeriadosTCU` do
PBIX (cópia versionada em [`powerbi/FeriadosTCU.m`](powerbi/FeriadosTCU.m)).
O painel não lê arquivo, SharePoint nem endereço web.

Este repositório atende **somente a Virtual TI** (no SDM, grupo
`Fornecedores - Virtual`). Decision, Protect4 e COI têm repositórios
próprios.

## Estrutura

```text
.
├── analysis/
│   └── virtual-query-report-analysis.xlsx          conferência Consulta x Relatório
├── queries/
│   └── consulta_virtual_ti_faia_farc.sql           consulta de referência (e fonte do .m)
├── powerbi/
│   ├── consulta_virtual_ti_power_bi.m              A consulta do Power BI (única; gerada da referência)
│   ├── FeriadosTCU.m                               calendário de feriados (cópia da consulta FeriadosTCU do PBIX)
│   ├── powerbi-query.md                            documentação do Power BI (feriados, período, colunas)
│   └── documentacao-powerbi-virtual.html           documentação resumida (visual HTML Content)
├── tools/
│   ├── executar_consulta.ps1                       executa queries/ com os feriados de powerbi/FeriadosTCU.m
│   ├── gerar_powerbi_m.ps1                         gera powerbi/*.m a partir do SQL de referência
│   ├── atualizar_calendario_sql.ps1                copia o calendário para o bloco CALENDARIO PADRAO do SQL
│   ├── verificar_feriados.ps1                      valida o calendário, a sincronia e se o .m está em dia
│   └── feriados.ps1                                leitura e validação do calendário (uso interno)
├── docs/
│   ├── virtual-calculation.md                      regras de cálculo e rastreabilidade
│   └── historico/                                  textos substituídos (SharePoint, incremental) e o feriados.txt antigo
├── project-context/
│   └── VIRTUAL-HISTORICO-CONTEXTO-MESTRE.md        contexto de manutenção
├── support/                                        consultas auxiliares de investigação
└── README.md
```

## Consulta de referência

[`queries/consulta_virtual_ti_faia_farc.sql`](queries/consulta_virtual_ti_faia_farc.sql)
devolve **um resultado**, com 42 colunas e uma linha por chamado. A coluna
`Contagem` diz a janela de contagem (no Anexo VII, a "Cobertura" da Tabela 1):

| Contagem | Prioridades | Janela (resposta inicial e resolução) | Anexo VII |
|---|---|---|---|
| `24x7` | P1 e P2 | 00:00:00–23:59:59, todos os dias, tempo corrido | 3.1.14 |
| `Horário TCU` | P3, P4 e P5 | 08:00–20:00, segunda a sexta, dias úteis (sem feriados e pontos facultativos) | 3.1.13 |

Parâmetros no bloco `PERIODO REFERENCIA`, no topo do arquivo:

| Parâmetro | Uso |
|---|---|
| `@DataInicio` | início do período, inclusivo (horário do Brasil) |
| `@DataFim` | fim do período, **exclusivo** |
| `@DataReferencia` | `N'FECHAMENTO'` (padrão) ou `N'RESOLUCAO'`: qual data define o período |

`@DataReferencia` escolhe o marco da apuração. Para trocar, mude só essa
linha; nenhum cálculo muda. Outro valor interrompe a consulta com erro.

| Modo | Período por | Exige | Responsabilidade da Virtual TI validada em |
|---|---|---|---|
| `FECHAMENTO` | `close_date` | fechamento | fechamento (encerrou na Virtual TI) |
| `RESOLUCAO` | `resolve_date` | resolução (`close_date` pode estar vazio) | instante da resolução (dentro de uma janela de posse) |

Para um mês inteiro, use o dia 1 do mês e o dia 1 do mês seguinte, por exemplo
`2026-07-01` e `2026-08-01`. Nunca use `23:59:59`.

Em resumo:

- **Escopo:** chamados I/R do período. Em `FECHAMENTO`: fechados, em status
  terminal, cujo grupo **no fechamento** era `Fornecedores - Virtual` (nome do
  grupo no SDM), pelo histórico de transferências (última transferência de
  grupo até o fechamento foi uma entrada na Virtual TI, ou nasceram nela sem
  transferência). Ter passado pela Virtual TI não basta. Em `RESOLUCAO`:
  resolvidos dentro de uma janela de posse da Virtual TI, fechados ou não.
- **Metas, Contagem e fatores:** Anexo VII, Tabelas 1 e 2, por Tipo +
  Prioridade (bloco `[1]`). A mesma Contagem vale para a resposta inicial e
  para a resolução.
- **Posse:** o relógio começa na primeira entrada na Virtual TI (na abertura,
  se o chamado nasceu nela), para nas saídas e volta nas reentradas; todas as
  janelas de posse são somadas. O tempo em outro grupo não conta.
- **Primeiro atendimento (congelado):** `Data/Hora Início Atendimento` é o
  primeiro `Em andamento` dentro da posse (sem ele, a primeira atividade
  registrada na posse; sem atividade, a entrada); `Tini (h)` (Tempo Primeiro
  Atendimento) é o tempo de posse até ele, **menos o tempo em `Agendado`**
  nessa posse (desde 2026-12-08; o agendamento não é início de atendimento).
- **Tempo de Atendimento:** `Tsol (h)` é o tempo de posse até a resolução,
  contando só os status ativos `Em andamento`, `Aberto, aguarda atendimento` e
  `Reaberto` (lista explícita, e não `cr_stat.hold`); os demais (`Aguarda
  atendimento`, `Agendado`, solução registrada com evidência de mudança de
  status...) pausam e vão para
  `Tempo Parada Contagem NMS (h)`. `Tempo Total Virtual TI` é a soma dos dois:
  a posse até a resolução, em qualquer status (informativo).
- **Excesso e índices:** excesso = tempo − meta, quando positivo, por chamado.
  Na Contagem `Horário TCU` o tempo é o das horas dentro do Horário TCU; na
  `24x7`, o tempo corrido. Índice = horas de excesso × fator, em pontos
  percentuais.
- **Fora do escopo:** abatimento financeiro por item contratual (itens 2, 3 e 4
  do Edital) e suspensão aprovada pelo TCU (ver
  `docs/virtual-calculation.md`, seção 11).
- **Colunas:** identificação e datas (com `Data/Hora Fechamento`), as colunas
  de apuração e colunas de contexto: `Resumo` (`call_req.summary`),
  `Prioridade` (`1 - Máxima` a `5 - Mínima`, Tabela 4; as metas usam o número), `Status`, `Categoria` (`prob_ctg.sym`), os
  responsáveis pela abertura e pelo atendimento, `Item de Configuração`,
  `Grupo` (grupo no instante de referência: fechamento ou resolução, com o nome
  do SDM), `Situação Meta Resolução` e `Meta Primeiro Atendimento`
  (`Atende`/`Não Atende`). Não há `Responsável Resolução` (ver
  `docs/virtual-calculation.md`, seção 8.1). As durações saem como
  `[h]:mm:ss`; fatores e índices são numéricos e calculados em segundos.
- **Indicadores (`Sim`/`Não`):** `Indicador Reabertura` diz se o chamado foi
  reaberto. `Agendamento na posse da Virtual TI` diz se o chamado foi
  posto em `Agendado` enquanto estava com a Virtual TI (transição gravada
  dentro da posse).
  `Transferido à Virtual TI em Agendado` diz se o chamado entrou ao menos uma
  vez na Virtual TI, vindo de outro grupo, já em `Agendado` (o status em vigor
  num segundo anterior ao da transferência); independe de saídas, retornos e
  de quem agendou. Um agendamento gravado no mesmo segundo da entrada conta
  como agendamento na posse, não como transferência em `Agendado`.
  Os três são informativos e independentes: não mudam tempos, excessos nem
  índices (`docs/virtual-calculation.md`, 7.6).
- **Data de Encerramento Virtual TI:** o último encerramento da atuação da
  Virtual TI durante a posse, por entrada em `Em homologação` ou por `SOLN`
  (solução registrada). Coluna informativa, sem equivalente no contrato. Não é
  o fechamento (`close_date`) nem substitui a `Data/Hora Resolução`.
- **Horário TCU:** 08:00–20:00, segunda a sexta, fora dos feriados e pontos
  facultativos do calendário do TCU (consulta `FeriadosTCU`; cópia em
  `powerbi/FeriadosTCU.m`).

A regra completa está em [`docs/virtual-calculation.md`](docs/virtual-calculation.md).

A consulta recebe os feriados pelo parâmetro `@Feriados`, montado pelo script
a partir de `powerbi/FeriadosTCU.m`:

```powershell
.\tools\executar_consulta.ps1 -Consulta .\queries\consulta_virtual_ti_faia_farc.sql -Saida C:\temp\virtual_ti
# ou, para abrir no SSMS:
.\tools\executar_consulta.ps1 -Consulta .\queries\consulta_virtual_ti_faia_farc.sql -GerarSql C:\temp\virtual_ti_ssms.sql
```

Aberto direto no SSMS, sem o script, o arquivo roda com o calendário do bloco
`CALENDARIO PADRAO` (cópia de `powerbi/FeriadosTCU.m`, gravada por
`tools/atualizar_calendario_sql.ps1`). Pelo script, esse bloco é retirado e o
calendário vai só pelo parâmetro: substitui, nunca soma. A consulta só cria
tabelas temporárias.

## Consulta do Power BI

A **única** consulta do Power BI é
[`powerbi/consulta_virtual_ti_power_bi.m`](powerbi/consulta_virtual_ti_power_bi.m)
(Power Query M, colado no Editor Avançado). Ela é **gerada** da consulta de
referência pelo `tools/gerar_powerbi_m.ps1`: só o período muda (janela móvel
dos últimos `@CoberturaMeses` meses, padrão 12, mais o mês corrente). Não
existe um SQL separado do Power BI para manter em paralelo.

O `.m` lê o calendário da consulta `FeriadosTCU` do mesmo PBIX (Consulta Nula,
não carregada) e o envia ao SQL pelo parâmetro `@Feriados`. Não há arquivo,
SharePoint, credencial de calendário nem atualização incremental: cada
atualização carrega a janela inteira.

Documentação: [`powerbi/powerbi-query.md`](powerbi/powerbi-query.md) (arquivos,
período, colunas, feriados, carga completa, checklist) e
[`powerbi/documentacao-powerbi-virtual.html`](powerbi/documentacao-powerbi-virtual.html)
(resumo para o visual HTML Content).

## Feriados

Os feriados e pontos facultativos ficam na consulta **`FeriadosTCU`** do PBIX
(cópia versionada em [`powerbi/FeriadosTCU.m`](powerbi/FeriadosTCU.m)). É o
calendário do TCU (Portarias do TCU de cada ano), o mesmo da Decision, A2B e
Protect4, mas cada PBIX tem a sua cópia. O calendário é texto simples, com duas seções: `## Feriados Fixos` (`DD-MM`, valem
todo ano) e `## Feriados móveis/diferenciados e pontos facultativos`
(`DD-MM-AAAA`, valem só no ano). Regras completas em
[`powerbi/powerbi-query.md`](powerbi/powerbi-query.md), seção 6.

Para incluir um feriado: no Power BI Desktop, Transformar dados > consulta
`FeriadosTCU` > Editor Avançado, acrescentar a data, Fechar e aplicar,
Atualizar e salvar o PBIX (no Service, a mudança só vale depois de publicar o
PBIX). Depois, copiar a consulta para `powerbi/FeriadosTCU.m`, rodar
`tools/atualizar_calendario_sql.ps1` e conferir com
`tools/verificar_feriados.ps1`. Repetir nos outros painéis que usam o
calendário (Decision, A2B, Protect4). Passo a passo na seção 6 de
[`powerbi/powerbi-query.md`](powerbi/powerbi-query.md).

## Como validar

1. Rode a referência com o período do mês, pelo `tools/executar_consulta.ps1`.
2. Confira, por SDM, os marcos (abertura, entrada na Virtual TI, início,
   resolução, fechamento) e as janelas de posse contra o `act_log` do chamado.
   A consulta `support/consulta_logs_chamados_listados.sql` lista todos os
   logs dos SDMs informados.
3. Para o Power BI, rode a referência com o mesmo período da janela do
   relatório: as linhas e os valores são os mesmos.
4. Rode `tools/verificar_feriados.ps1`: calendário válido, cópias iguais e `.m`
   em dia com a referência.
5. Para reconciliar com o relatório da Virtual TI, use
   `analysis/virtual-query-report-analysis.xlsx`.

O total de FAIA ou FARC de um período é a soma de `Indice FAIA` ou
`Indice FARC` do resultado, Horário TCU e 24x7 juntos (ver
`docs/virtual-calculation.md`, seção 9). A consulta não calcula abatimento
financeiro por item.

## Análise e conferência

A pasta `analysis/` guarda artefatos de validação: comparação dos resultados
das consultas com relatórios externos e reconciliação manual. Não contém SQL e
nada nela é lido pelas consultas.

| Arquivo | Uso |
|---|---|
| `analysis/virtual-query-report-analysis.xlsx` | compara, por período (uma aba por período), os SDMs do relatório da Virtual TI com os SDMs retornados pela consulta, nos dois sentidos: `Relatório` → `Retorna na consulta?` e `Consulta` → `Tem no relatório?`. A coluna `x` é só um separador |

A planilha é apoio de validação humana. Não é entrada do motor nem fonte
funcional: a população e os cálculos vêm só do SDM.

## Consultas de apoio

| Arquivo | Uso |
|---|---|
| `support/consulta_logs_chamados_listados.sql` | todos os logs dos chamados informados |
| `support/consulta_status_chamados.sql` | status cadastrados no SDM |
| `support/consulta_status_hold.sql` | status e flag `cr_stat.hold` |
| `support/consulta_tipos_chamado.sql` | tipos de chamado e quantidades |

Elas não calculam indicadores. Servem para investigar chamados e conferir códigos.

## Contexto de manutenção

Decisões técnicas, validações feitas e o histórico da engenharia reversa das
planilhas manuais ficam em
[`project-context/VIRTUAL-HISTORICO-CONTEXTO-MESTRE.md`](project-context/VIRTUAL-HISTORICO-CONTEXTO-MESTRE.md).
