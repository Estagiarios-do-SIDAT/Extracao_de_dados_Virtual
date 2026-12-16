# Histórico — atualização incremental (14/12/2026 a 15/12/2026)

> **Não vale mais.** Em 15/12/2026 a atualização incremental foi retirada do
> modelo (política, `RangeStart`/`RangeEnd` e partições), para o PBIX completo
> poder ser baixado do Power BI Service. O painel volta a fazer carga completa a
> cada atualização (ver `powerbi/powerbi-query.md`, seção "Carga completa (sem
> atualização incremental)"). O texto abaixo é a seção como estava antes da
> retirada, guardada só como registro. O script `tools/reconciliar_particoes.ps1`
> foi movido para `tools/historico/`.

## 9. Atualização incremental

A partir do painel `v8-incremental` (14/12/2026), a tabela `Consulta` é carregada
em **partições mensais**. A janela não mudou: começa no **dia 1** do mês
(corrente − `@CoberturaMeses`) e vai até o fim de hoje (seção 3). Como ela começa
sempre no dia 1, cada partição mensal fica inteira dentro ou inteira fora dela.
Não é preciso tabela de janela no modelo.

| Item | Valor | Por quê |
|---|---|---|
| Grão e chave | um chamado por linha (`ID Chamado`) | Não muda |
| Coluna da partição | `Data/Hora Fechamento` (`close_date` no horário do Brasil, ao segundo) | É a data que seleciona o chamado com `FECHAMENTO`. O chamado inteiro fica numa partição só, e os tempos continuam calculados sobre a vida inteira |
| Granularidade | mês | Igual ao passo da janela |
| Arquivar | 12 meses antes do mês corrente | A janela tem 12 meses inteiros + o mês corrente |
| Atualizar | 3 meses (corrente e dois anteriores) | Cobre o fechamento recente e o ajuste logo depois dele |
| Detectar alterações | não | Não vê exclusão nem chamado que sai da partição |

**Como o SQL recebe os limites.** O `.m` passa `RangeStart` e `RangeEnd` como
parâmetros de `Value.NativeQuery` (`@RangeStart` e `@RangeEnd`), sem concatenar
texto. O bloco `PERIODO POWER BI` faz a interseção da partição com a janela
(`@DataInicio` e `@DataFim`). O filtro em `close_date` continua em epoch inteiro,
com `OPTION (RECOMPILE)`.

Partição fora da janela sai vazia, inclusive além de 2038, sem estourar o epoch.
No Desktop, com 01/01/2020 e 01/01/2100, a interseção carrega exatamente a janela.
O `.m` repete o filtro semiaberto na coluna da partição. A consulta de referência
(bloco `PERIODO REFERENCIA`) não mudou.

**Só `FECHAMENTO`.** As partições são pela data de fechamento. Com
`@DataReferencia = N'RESOLUCAO'`, a consulta do Power BI para com erro 50010, em
vez de carregar o período errado. Para usar `RESOLUCAO` com atualização
incremental, a coluna da partição (`-- COLUNA DA PARTICAO:`) e a política precisam
mudar juntas.

**Fuso do Service.** O Service decide quais meses existem pela data do fuso da
atualização agendada. Com o fuso em *(UTC-03:00) Brasília*, os meses coincidem
com os da janela.

Com o fuso padrão (UTC), ou por XMLA (sempre UTC), uma atualização entre 21h e
24h do último dia do mês já está no mês seguinte e descarta o mês mais antigo
com 3 horas de antecedência. Até a próxima atualização, o painel mostra 11 meses
inteiros + o corrente, **nunca mais** que a janela. Configure o fuso, ou não
agende atualização nesse horário.

**Mudar a cobertura.** Altere `@CoberturaMeses` e, junto, o "Arquivar" da
política (mesmo número).

**Dados que mudam depois de carregados.** Partição com mais de 3 meses não é
relida. Ficam desatualizados, até a próxima carga completa:

- o chamado reaberto, que fica com a linha antiga e, se fechar de novo, ganha
  outra linha no mês novo;
- a correção retroativa de grupo, status, prioridade, log ou parada que altere
  FAIA ou FARC;
- a exclusão.

`DISTINCTCOUNT` não resolve. Tratamento: **atualização completa mensal**, depois
do fechamento do mês, e sempre que houver correção conhecida. No Premium ou PPU,
use XMLA `refresh full`, ou a reconciliação por partição
(`tools/reconciliar_particoes.ps1 -ArquivoM .\powerbi\consulta_virtual_ti_power_bi.m -Tabela Consulta
-ColunaParticao 'Data/Hora Fechamento'`, que compara cada mês do SQL com o modelo
e imprime, sem executar, o TMSL das partições divergentes). No Pro, republique e
atualize: a publicação recria as partições. A validação no Service ainda está
**pendente**; nenhum agendamento foi criado.

**Conferência** (14/12/2026, banco de produção, só leitura):

- A referência (bloco de período fixo) é idêntica à versão anterior.
- A consulta do Power BI sem partição é idêntica à anterior.
- A união das partições mensais é igual à carga completa, por multiconjunto de
  todas as colunas: sem chamado fora da partição e sem chamado duplicado.
- Partições de 11/2025, 01/2027 e 2100 saem vazias.
- **Desktop** (PBIX `painel-virtual-atualizado-2026-12-14-v8-incremental.pbix`,
  fora do Git):
  - consulta nativa idêntica à do `.m`; atualização em 160 s;
  - 307 linhas, iguais ao SQL linha a linha nas 42 colunas;
  - PA excedido 0, TA excedido 19 e FARC 1 306,86.
- **Simulação sintética**, 151 dias, sem mudança no SDM: o modelo incremental foi
  igual à carga completa em todos os dias. Com mudanças em chamados já
  arquivados, ficou diferente até a reconciliação.
- **Reconciliação** (14/12/2026, PBIX v8, coluna `Data/Hora Fechamento`, 12/2025
  a 12/2026, 44 s): os 13 meses iguais, 307 linhas, 42 colunas comparadas
  (`Status das Metas` é calculada e fica fora). Controle negativo, com um
  calendário sem os feriados de 2026: DIVERGENTE em 02, 04, 06 e 11/2026, com o
  comando TMSL impresso.
