# Consulta do Power BI — Virtual TI

Fonte de dados do painel de FAIA e FARC da Virtual TI. A regra de cálculo está
em [`docs/virtual-calculation.md`](../docs/virtual-calculation.md): metas,
fatores e Contagem do Edital PE 90028/2025, Anexo VII (fonte oficial:
<https://comprasnet.gov.br/ConsultaLicitacoes/download/download_editais_detalhe.asp?coduasg=30001&modprp=5&numprp=900282025>);
Primeiro Atendimento, Tempo Primeiro Atendimento e Tempo de Atendimento pela
mecânica operacional preservada. Versão resumida, para o visual HTML Content:
[`documentacao-powerbi-virtual.html`](documentacao-powerbi-virtual.html).

---

## 1. Arquivos

| Arquivo | Papel |
|---|---|
| [`powerbi/consulta_virtual_ti_power_bi.m`](consulta_virtual_ti_power_bi.m) | **a consulta do Power BI** (a única): Power Query M que lê o calendário da consulta `FeriadosTCU` do PBIX, valida, monta `@Feriados` e executa o SQL. É o arquivo que se cola no Editor Avançado |
| [`queries/consulta_virtual_ti_faia_farc.sql`](../queries/consulta_virtual_ti_faia_farc.sql) | **consulta de referência** e fonte do `.m`. Executada pelo `tools/executar_consulta.ps1` para testes e conferências; não se cola no Power BI |
| [`powerbi/documentacao-powerbi-virtual.html`](documentacao-powerbi-virtual.html) | documentação resumida para o visual HTML Content |

Não existe mais um SQL separado para o Power BI. O `.m` é gerado a partir da
consulta de referência:

```text
queries/consulta_virtual_ti_faia_farc.sql   (referência: período fixo + período do Power BI comentado)
        │  tools/gerar_powerbi_m.ps1
        ▼
powerbi/consulta_virtual_ti_power_bi.m      (Power BI: período móvel, feriados da consulta FeriadosTCU)
```

O gerador tira do SQL o bloco `PERIODO REFERENCIA` (datas digitadas) e ativa o
bloco `PERIODO POWER BI` (janela móvel, comentado na referência). O resto — o
bloco de cálculo `MOTOR VIRTUAL_TI` e o `SELECT` final — é o mesmo texto nos
dois usos, então referência e Power BI não podem divergir. O
`tools/verificar_feriados.ps1` acusa `.m` desatualizado.

Para gerar de novo (depois de qualquer mudança no SQL):

```powershell
.\tools\gerar_powerbi_m.ps1 -Consulta .\queries\consulta_virtual_ti_faia_farc.sql -Saida .\powerbi\consulta_virtual_ti_power_bi.m
```

SHA256 do bloco `MOTOR VIRTUAL_TI` (fim de linha LF), para conferência:
`ebfe93195566769054c2f9d0ede8cdd44f374db5b2936a2bf0196c1551ef958a`.

## 2. Como usar no Power BI

0. Antes de colar: crie a consulta do calendário. *Nova Fonte → Consulta Nula →
   Editor Avançado*, cole `powerbi/FeriadosTCU.m`, renomeie para `FeriadosTCU`
   e desmarque *Habilitar carga* (seção 6). Não há parâmetros `RangeStart` e
   `RangeEnd` (seção 9).
1. *Página Inicial → Nova Fonte → Consulta Nula → Editor Avançado*.
2. Colar `powerbi/consulta_virtual_ti_power_bi.m` **inteiro**.
3. Não há link nem arquivo a configurar: o `.m` lê `FeriadosTCU`.
4. Credenciais: só o SQL Server, como hoje.

É uma consulta só no modelo, com um resultado (as duas Contagens juntas). Para
separar as Contagens no relatório, filtre pela coluna `Contagem`.

## 3. Período

No bloco `PERIODO POWER BI` (no `.m`, no início do texto `SqlTexto`):

```sql
DECLARE @CoberturaMeses int = 12;
DECLARE @DataReferencia nvarchar(20) = N'FECHAMENTO';
```

| `@DataReferencia` | Data que define o período | Coluna usada |
|---|---|---|
| `N'FECHAMENTO'` (padrão) | fechamento | `Data/Hora Fechamento` (`call_req.close_date`) |
| `N'RESOLUCAO'` | resolução | `Data/Hora Resolução` (`call_req.resolve_date`) |

Com `FECHAMENTO`, entram chamados fechados no período e encerrados na Virtual
TI. Com `RESOLUCAO`, entram chamados resolvidos no período dentro de uma janela
de posse da Virtual TI, mesmo que ainda não tenham fechamento. Trocar só essa
linha muda quais chamados entram; nenhum cálculo muda. Regra completa em
[`docs/virtual-calculation.md`, seção 2](../docs/virtual-calculation.md#2-escopo-e-período).

A janela vai do **dia 1 do mês (corrente − `@CoberturaMeses`)** até o fim do dia
de hoje. Com `12`, traz os doze meses anteriores, inteiros, e o mês corrente
até hoje (ex.: atualizado em 15/10/2026, traz de 01/10/2025 a 15/10/2026). Para
outra cobertura, troque só esse número (no repositório, no bloco
`PERIODO POWER BI` da referência, gerando o `.m` de novo).

Volume de referência (janela de 01/10/2025 a 07/10/2026): 282 chamados com
`FECHAMENTO`; com `RESOLUCAO` a consulta é mais lenta, porque lê o `act_log` de
todos os chamados resolvidos na janela.

## 4. Saída

42 colunas, uma linha por chamado:

| # | Coluna | Conteúdo |
|---|---|---|
| 1 | ID Chamado | texto |
| 2 | Resumo | `call_req.summary` |
| 3 | Tipo (Incidente/Solicitação) | texto |
| 4 | Prioridade | número e nome: `1 - Máxima`, `2 - Alta`, `3 - Média`, `4 - Baixa`, `5 - Mínima` (Tabela 4 do Anexo VII); texto, ordena de 1 a 5. Só apresentação: metas, fatores e `Chave` usam o número. Valor fora de 1 a 5 sai só com o número; vazio continua vazio |
| 5 | Contagem | `24x7` / `Horário TCU` / `N/A` (a "Cobertura" da Tabela 1) |
| 6 | Data/Hora Abertura | data e hora (Brasil) |
| 7 | Data/Hora Início Atendimento | Primeiro Atendimento (congelado) |
| 8 | Data/Hora Resolução | data e hora (Brasil) |
| 9 | Data/Hora Fechamento | data e hora (Brasil) |
| 10 | Tini (h) | Tempo Primeiro Atendimento, `[h]:mm:ss`: soma das janelas de posse até o Início, menos o tempo em `Agendado` nessa posse (desde 2026-12-08); o tempo em outro grupo não conta |
| 11 | Tsol (h) | Tempo de Atendimento, `[h]:mm:ss` (posse em status ativo) |
| 12 | Horas Horário TCU Resposta (h) | `[h]:mm:ss` |
| 13 | Horas Fora Horário TCU Resposta (h) | `[h]:mm:ss` |
| 14 | Horas Horário TCU Resolução (h) | `[h]:mm:ss` |
| 15 | Horas Fora Horário TCU Resolução (h) | `[h]:mm:ss` |
| 16 | Meta Resposta (h) | `[h]:mm:ss` |
| 17 | Meta Resolução (h) | `[h]:mm:ss` |
| 18 | Excesso Resposta (h) | `[h]:mm:ss` |
| 19 | Excesso Resolução (h) | `[h]:mm:ss` |
| 20 | Chave | `Tipo\|Prioridade\|Contagem`, com a prioridade em número (ex.: `Solicitação\|3\|Horário TCU`) |
| 21 | Fator FARC | decimal |
| 22 | Indice FARC | pontos percentuais |
| 23 | Fator FAIA | decimal |
| 24 | Indice FAIA | pontos percentuais |
| 25 | Status | texto |
| 26 | Categoria | `prob_ctg.sym` da categoria do chamado |
| 27 | Responsável Abertura | texto |
| 28 | Responsável Atendimento | texto |
| 29 | Item de Configuração | texto |
| 30 | Data Entrada Grupo Virtual TI | data e hora (Brasil) da **primeira** entrada na Virtual TI. Informativa: se o chamado sai e volta antes do Início, o intervalo até o Início é maior que o `Tini (h)` (ex.: 1731379, `docs/virtual-calculation.md`, 7.1) |
| 31 | Tempo Parada Contagem NMS (h) | `[h]:mm:ss`: posse até a resolução em status que pausam |
| 32 | Meta Primeiro Atendimento | `Atende` / `Não Atende` / `N/A` |
| 33 | Indicador Reabertura | `Sim` / `Não` |
| 34 | Acordo Prazo | `-` |
| 35 | Acordo Qualidade | `-` |
| 36 | Justificativa | `-` |
| 37 | Situação Meta Resolução | `Atende` / `Não Atende` / `N/A` |
| 38 | Grupo | grupo no instante de referência (valor do SDM, ex.: `Fornecedores - Virtual`) |
| 39 | Agendamento na posse da Virtual TI | `Sim` / `Não`: o chamado foi posto em `Agendado` enquanto estava com a Virtual TI (transição gravada dentro da posse); quem já chega agendado e não é reagendado fica `Não` |
| 40 | Transferido à Virtual TI em Agendado | `Sim` / `Não`: entrou ao menos uma vez na Virtual TI, vindo de outro grupo, já em `Agendado` num segundo anterior ao da transferência (agendamento gravado no mesmo segundo da entrada conta na coluna 39, não aqui); independe de saídas, retornos e de quem agendou (`docs/virtual-calculation.md`, 7.6). Independente da coluna 39 |
| 41 | Data de Encerramento Virtual TI | último encerramento da Virtual TI na posse (entrada em `Em homologação` ou `SOLN`); vazia se não houver |
| 42 | Tempo Total Virtual TI | `[h]:mm:ss`: posse até a resolução, em qualquer status, somando todas as janelas = `Tsol (h)` + `Tempo Parada Contagem NMS (h)`; informativo |

Origem de cada coluna:
[`docs/virtual-calculation.md`, seção 8](../docs/virtual-calculation.md#8-mapa-das-colunas).
As durações saem como texto `[h]:mm:ss`; os totais de FAIA e FARC vêm das
colunas numéricas `Indice FAIA` e `Indice FARC`. Para o total de um mês, some
esses índices filtrando o mês da data escolhida em `@DataReferencia`. O
abatimento financeiro por item contratual (itens 2, 3 e 4) está fora do
escopo.

## 5. Conferência

Com o mesmo período, o `.m` e a consulta de referência têm as mesmas linhas e
os mesmos valores. Para conferir, rode a referência com as datas da janela do
Power BI (`tools/executar_consulta.ps1`). Validado em 2026-10-08: 289 chamados,
41 colunas, 0 diferenças entre a referência com a janela do Power BI e o `.m`
executado no motor do Power BI Desktop.

A planilha `analysis/virtual-query-report-analysis.xlsx` pode ser usada para
reconciliar os SDMs do resultado com os relatórios da Virtual TI. Ela não
interfere nos cálculos nem na população.

## 6. Feriados no painel (FeriadosTCU)

Desde 15/12/2026 o calendário de feriados e pontos facultativos do TCU fica
**dentro do PBIX**, numa consulta do Power Query chamada **`FeriadosTCU`**
(Consulta Nula, não carregada no modelo). Ela devolve o texto do calendário, no
mesmo formato do antigo `feriados.txt`. Nenhuma consulta do painel lê arquivo,
pasta, SharePoint ou endereço web; não há credencial nem fonte de nuvem para o
calendário. A leitura antiga pelo SharePoint está registrada em
[`docs/historico/feriados-sharepoint-ate-2026-12-14.md`](../docs/historico/feriados-sharepoint-ate-2026-12-14.md).

### Onde fica o calendário

| Cópia | Quem usa |
|---|---|
| consulta `FeriadosTCU` do PBIX da Virtual TI | **o painel**: a consulta do relatório lê esse texto a cada atualização |
| [`powerbi/FeriadosTCU.m`](FeriadosTCU.m) | cópia versionada da consulta; `tools/executar_consulta.ps1` e `tools/verificar_feriados.ps1` leem dela |
| bloco `-- >>> CALENDARIO PADRAO` … `-- <<< CALENDARIO PADRAO` dos SQL de `queries/` | só o SQL executado sozinho (SSMS); gerado de `powerbi/FeriadosTCU.m` por `tools/atualizar_calendario_sql.ps1` |

Cada PBIX tem a **sua** cópia (Virtual TI, Decision, A2B e Protect4; o COI não usa calendário).
Alterar um painel não altera os outros.

### Para que serve

- **Horário TCU:** conta de segunda a sexta, das 08:00 às 20:00. Cada data do
  calendário sai **inteira** do Horário TCU (não existe meio expediente).
  Sábado e domingo já ficam de fora sem cadastro; por isso a Páscoa, que é
  sempre num domingo, não aparece no arquivo.
- **24x7:** soma todas as horas, inclusive fins de semana, feriados e pontos
  facultativos. O calendário não altera a contagem 24x7.
- **Fonte das datas:** só a Portaria do TCU que "divulga os feriados nacionais e
  define os dias de ponto facultativo" do ano, publicada no Boletim do TCU, e
  todas as Portarias que a alterarem (`pesquisa.apps.tcu.gov.br`, base
  **Normas**; a ficha da Portaria anual lista as alterações em "Alterada por").
  Não entram feriados estaduais, municipais ou de outros órgãos.

### As seções e a classificação das datas

O arquivo tem **duas seções**:

| Seção (título literal no arquivo) | O que guarda | Formato | Vale |
|---|---|---|---|
| `## Feriados Fixos` | só os feriados nacionais que caem sempre no mesmo dia | `DD-MM` | todo ano |
| `## Feriados móveis/diferenciados e pontos facultativos` | todas as datas de um ano específico, agrupadas sob `Ano de AAAA.` | `DD-MM-AAAA` | só naquele dia |

A segunda seção junta duas classificações da Portaria porque, no cálculo, as
duas têm o mesmo efeito: o dia inteiro sai do Horário TCU (a contagem 24x7 não
muda). A classificação oficial continua existindo e é a que se confere na
Portaria:

| Classificação na Portaria | Exemplos | Onde fica no arquivo |
|---|---|---|
| feriado nacional de data fixa | Natal, Tiradentes, Finados | `## Feriados Fixos` |
| feriado nacional de data variável | Paixão de Cristo (Sexta-feira da Paixão) | segunda seção |
| ponto facultativo | Carnaval, Quarta-Feira de Cinzas, Corpus Christi, emendas, vésperas, Dia do Servidor Público, datas extraordinárias | segunda seção |

Carnaval e Corpus Christi também mudam de data, mas a Portaria-TCU nº 1/2026,
por exemplo, os define como ponto facultativo; a Paixão de Cristo é feriado
nacional. A Páscoa cai sempre num domingo e não é cadastrada.

### Formato do arquivo (contrato de leitura)

O `.m` do Power BI (sobre o texto da consulta `FeriadosTCU`) e o
`tools/feriados.ps1` (usado pelo `verificar_feriados.ps1`, pelo
`executar_consulta.ps1` e pelo `atualizar_calendario_sql.ps1`, sobre
`powerbi/FeriadosTCU.m`) aplicam as mesmas regras e dão o mesmo resultado para
o mesmo calendário. Cada linha, sem os espaços
das pontas, é classificada assim:

| Linha (exemplo) | Como é lida |
|---|---|
| `## Feriados Fixos` | título de uma das seções aceitas; maiúsculas, acentos e espaços a mais no nome não importam |
| `## Observações`, `### Notas` | qualquer linha que comece com `##` é título: se o nome não for o de uma seção aceita, **erro**; uma seção repetida também é **erro** |
| `25-12` | feriado fixo, só em `## Feriados Fixos`; vale para o mesmo dia e mês de todos os anos |
| `04-06-2026` | data com ano, só em `## Feriados móveis/diferenciados e pontos facultativos` (ou nas duas seções do formato antigo); vale só nesse dia |
| `Ano de 2026.`, linha vazia, frase de texto | ignorada |
| `04-06-2026 Corpus Christi` | **ignorada sem erro**: a data fica fora do calendário sem aviso |
| `2026.`, `04/06/2026`, `4-6-2026`, `2026-06-04` | só números e sinais, fora do formato: **erro** |
| `31-04-2026`; data repetida, mesmo em outra seção; data na seção errada | **erro** |

Por isso:

- **escreva cada data sozinha na linha**; um comentário vai na linha de cima;
- **o rótulo de ano começa com a palavra "Ano"** (`Ano de 2027.`). A linha
  `2027.` sozinha interrompe a atualização;
- não renomeie, traduza nem crie títulos de seção;
- `powerbi/FeriadosTCU.m` fica em **UTF-8**; dentro do PBIX o texto é da
  própria consulta. Quebras de linha CRLF ou LF funcionam igual;
- o calendário precisa ter pelo menos uma data;
- um feriado fixo em `29-02` só valeria nos anos bissextos.

Um ano sem nenhuma data com ano cadastrada **não** dá erro: nesse ano só os
feriados fixos saem do Horário TCU, e a Paixão de Cristo e os pontos
facultativos contam como dias úteis. Por isso o ano novo precisa ser cadastrado
assim que a Portaria for publicada.

### Como o Power BI usa o calendário

1. `FeriadosTCU` devolve o texto do calendário, entre aspas.
2. A consulta do relatório (`.m`) lê esse texto e valida linha a linha com as
   regras acima. Qualquer erro interrompe a atualização com
   `Calendario FeriadosTCU invalido: ...` e a linha do problema; o SQL nem é
   executado.
3. A lista vai ao SQL no **parâmetro** `@Feriados`, em JSON (`DD-MM` → `MM-DD`,
   `DD-MM-AAAA` → `AAAA-MM-DD`), por `Value.NativeQuery`. Antes de enviar, o
   `.m` retira do SQL o bloco `CALENDARIO PADRAO` (o calendário embutido para o
   SSMS). Nada do calendário é concatenado no texto SQL.
4. O SQL confere o formato de novo e monta as duas listas: dias e meses que
   valem todo ano e datas que valem uma vez.

`FeriadosTCU` não acessa nenhuma fonte de dados: não há credencial nem nível de
privacidade a configurar para ela, e a única fonte da consulta continua sendo o
SQL Server (`bdados-14r`, `mdb`).

**O SQL executado sozinho.** Os arquivos de `queries/` rodam no SSMS sem
preparo: o bloco `CALENDARIO PADRAO` declara `@Feriados` com o calendário de
`powerbi/FeriadosTCU.m`. Quando o Power BI ou o `tools/executar_consulta.ps1`
executam o SQL, o bloco é retirado e o calendário chega como parâmetro. As três
formas (SQL antigo com o `feriados.txt`, parâmetro `FeriadosTCU` e bloco
embutido) deram o mesmo resultado, linha a linha e coluna a coluna, em
15/12/2026 (auditoria em `Documentos e Relatórios/Auditorias/2026-12-15/`).

### Alterar datas ou cadastrar um ano novo

1. Confirme as datas na Portaria do ano (e nas que a alterarem). Só fonte
   oficial do TCU; não cadastre ano futuro antes da Portaria e não apague anos
   anteriores.
2. No Power BI Desktop, abra o PBIX: **Página Inicial → Transformar dados →**
   consulta **`FeriadosTCU`** **→ Editor Avançado**.
3. Edite o texto entre as aspas de `Calendario`: inclua, corrija ou apague a
   linha da data. Datas com ano vão sob `Ano de AAAA.` da seção
   `## Feriados móveis/diferenciados e pontos facultativos`; feriado fixo
   (`DD-MM`) só se a Portaria criar um feriado nacional fixo novo. Não use aspas
   duplas nem a sequência `#(` no texto.
4. **Concluído → Fechar e aplicar → Atualizar.** Um erro de digitação
   interrompe a atualização com a linha do problema; o painel não é calculado
   com o calendário pela metade.
5. Salve o PBIX **com nome novo** (não sobrescreva a versão anterior).
6. Repita nos outros painéis que usam o calendário, se a alteração valer para
   eles.
7. No repositório: copie a consulta para `powerbi/FeriadosTCU.m`, rode
   `.\tools\atualizar_calendario_sql.ps1` (atualiza o bloco embutido dos SQL) e
   `.\tools\verificar_feriados.ps1` (valida o calendário e confere `.m` e
   blocos em dia).
8. Registre a Portaria (número e código de autenticidade) no histórico do
   projeto (`project-context/`).
9. Para o Power BI Service, republique o PBIX (roteiro na seção "Carga completa
   (sem atualização incremental)"). O calendário viaja dentro do PBIX: não há
   arquivo a substituir nem credencial nova.

### Falhas que interrompem a atualização

Com a mensagem e, quando for o caso, a linha do calendário:

- consulta `FeriadosTCU` ausente, renomeada ou que não devolve texto;
- texto vazio, sem nenhuma data ou com caracteres inválidos;
- título de seção desconhecido ou repetido, ou seções do formato novo e do
  antigo no mesmo texto;
- data fora do formato, inexistente, repetida ou na seção errada;
- linha só com números e sinais que não seja uma data válida.

O relatório nunca é calculado com zero feriados nem volta sozinho a um
calendário padrão. Atenção: uma data com texto na mesma linha **não** interrompe
a atualização; ela é ignorada (ver o formato, acima).

### Onde o calendário pesa neste projeto

A Contagem de cada chamado (24x7 ou Horário TCU) vem do Anexo VII, por Tipo e Prioridade; só os chamados em Horário TCU perdem os dias cadastrados ([`docs/virtual-calculation.md`](../docs/virtual-calculation.md), seções 5 e 6).

**Conferência do calendário (14/12/2026).** 2025 e 2026 estão completos pelas Portarias-TCU publicadas. Para 2027 não havia portaria publicada até 14/12/2026, e nada foi cadastrado: só entram datas com fonte oficial do TCU. A Portaria-TCU nº 152, de 30/09/2026 (BTCU Administrativo nº 182, de 01/10/2026), transferiu o Dia do Servidor de 28/10 para 30/10/2026; o calendário ainda tem 28/10/2026. Efeito medido, sem aplicar: 3 chamados de 10 a 12/2026 mudariam só as horas em Horário TCU; FAIA, FARC e a quantidade de excedidos não mudariam. Outubro de 2026 está entre os 3 meses atualizados pela política até 31/12/2026; depois disso, a correção só chega ao painel com reconciliação ou atualização completa. A correção do calendário aguarda decisão do usuário.

## 7. Histórico de nomes de coluna (para atualizar o PBIX)

| Data | Antes | Depois |
|---|---|---|
| 2026-10-06 | `Chamados_TCU` e `Chamados_24x7` (duas consultas) | uma consulta, com a coluna de Contagem |
| 2026-10-06 | `Descrição do Chamado` | `Resumo` |
| 2026-10-07 | `Severidade` (`3 - Média`) | `Prioridade` (`3`) |
| 2026-10-08 | `Prioridade` (`3`, número) | `Prioridade` (`3 - Média`, texto; mesmo nome de coluna) |
| 2026-10-08 | `chave` | `Chave` (mesma posição e mesmos valores) |
| 2026-10-08 | — | nova coluna 41: `Tempo Total Virtual TI` |
| 2026-10-08 | `Indicador de Agendamento` | `Houve Agendamento` (mesma posição e mesmos valores) |
| 2026-12-09 | `Houve Agendamento` | `Agendado pela Virtual TI` (mesma posição e mesmos valores) |
| 2026-12-09 | — | nova coluna 40: `Agendamento Prévio com Reentrada`; `Data de Encerramento Virtual TI` e `Tempo Total Virtual TI` passam a 41 e 42 |
| 2026-12-09 (3ª) | `Agendado pela Virtual TI` | `Agendado na Virtual TI` (mesma posição e mesmos valores) |
| 2026-12-09 (3ª) | `Agendamento Prévio com Reentrada` | `Retorno após agendamento de outro grupo` (mesma posição e mesmos valores) |
| 2026-12-09 (4ª) | `Agendado na Virtual TI` | `Agendamento durante a posse da Virtual TI` (mesma posição e mesmos valores) |
| 2026-12-09 (4ª) | `Retorno após agendamento de outro grupo` | `Houve transferência para a Virtual TI com status Agendado` (mesma posição e mesmos valores) |
| 2026-12-10 | `Agendamento durante a posse da Virtual TI` | `Agendamento na posse da Virtual TI` (mesma posição, mesma regra e mesmos valores) |
| 2026-12-10 | `Houve transferência para a Virtual TI com status Agendado` | `Transferido à Virtual TI em Agendado` (mesma posição; regra revista para corresponder ao nome: 1731978 passa a `Sim`) |
| 2026-12-10 (complementar) | — | mesmos nomes e posições; empate no mesmo segundo atribuído ao grupo de destino: 1731978 passa a `Sim` na 39 e `Não` na 40 |
| 2026-10-07 | `Tipo SLA` (`Corrida` / `Comercial`) | `Contagem` (`24x7` / `Horário TCU`) |
| 2026-10-07 | `Horas Comerciais ...` / `Horas Não Comerciais ...` | `Horas Horário TCU ...` / `Horas Fora Horário TCU ...` |
| 2026-10-07 | `Tempo suspenso` | `Tempo Parada Contagem NMS (h)` |
| 2026-10-07 | `Meta Atendimento` | `Situação Meta Resolução` |
| 2026-10-07 | `Data Entrada Grupo Virtual` | `Data Entrada Grupo Virtual TI` |
| 2026-10-07 | `Data de Encerramento Virtual` | `Data de Encerramento Virtual TI` |
| 2026-10-07 | `powerbi/consulta_virtual_chamados_power_bi.m` (e `.sql`) | `powerbi/consulta_virtual_ti_power_bi.m` (sem `.sql` separado) |

Os valores não mudaram (só os nomes), salvo as horas dentro/fora do Horário TCU
dos chamados 24x7, que passaram a mostrar a divisão real em 2026-10-07.

## 8. Cuidados

- A consulta cria só tabelas temporárias (`#Virt_*`). Não grava nada no banco.
- As datas com ano (Paixão de Cristo e pontos facultativos) de cada ano novo
  precisam ser cadastradas na consulta `FeriadosTCU` do PBIX (e copiadas para
  `powerbi/FeriadosTCU.m`); os feriados fixos já valem todo ano. Não é preciso
  mudar o SQL; o serviço recebe a alteração com a republicação do PBIX.
- Com `FECHAMENTO`, só entram chamados já fechados: um chamado resolvido e
  ainda não fechado aparece no mês em que for fechado. Com `RESOLUCAO`, ele
  aparece no mês da resolução.

## 9. Carga completa (sem atualização incremental)

Desde 15/12/2026 o modelo **não tem atualização incremental**: sem política de
atualização, sem os parâmetros `RangeStart` e `RangeEnd` e sem partições
mensais. A tabela `Consulta` tem uma única partição de importação (o `.m` desta
pasta), e **cada atualização executa a consulta inteira**: do **dia 1** do mês
(corrente − `@CoberturaMeses`) até o fim de hoje, pela data de fechamento
(seção 3; o fim exclusivo é amanhã às 00:00, horário de Brasília).

**Por quê.** Com política incremental, o Power BI Service não deixa baixar o
PBIX completo do modelo publicado. A carga completa devolve essa possibilidade
e elimina as diferenças de partições arquivadas (chamado reaberto, correção
retroativa, exclusão).

**O que não mudou.** Páginas, visuais, medidas, relacionamentos, colunas e seus
IDs, formatos e indicadores. Saíram só a política e os parâmetros
`RangeStart`/`RangeEnd`; o `.m` não recebe mais limites de partição.

**PBIX.** `painel-virtual-carga-completa-sem-incremental-2026-12-15.pbix` (ver
`Painéis/Virtual TI`). O texto do incremental, como estava, está em
[`docs/historico/atualizacao-incremental-ate-2026-12-15.md`](../docs/historico/atualizacao-incremental-ate-2026-12-15.md).

### Conferência (15/12/2026)

- **Sem política.** No PBIX salvo e reaberto: nenhuma política de atualização, uma partição de importação por tabela, sem `RangeStart`/`RangeEnd`; única expressão compartilhada: `FeriadosTCU`.
- **Atualização convencional no Desktop** (botão Atualizar, sem XMLA/TMSL): 464 s de relógio, medidos com outros dois painéis atualizando ao mesmo tempo e consultas de conferência no mesmo servidor; não é o tempo de uma atualização isolada.
- **Modelo × SQL:** `Consulta` com 310 linhas, fechamentos de 01/12/2025 14:13 a 15/12/2026 08:10. A consulta de `queries/` com o bloco PERIODO POWER BI ativado devolveu as mesmas 310 linhas; as 42 colunas comuns são iguais, exceto maiúsculas/minúsculas de `Resumo` em 2 chamados (o Power BI compara texto sem diferenciar caixa e guarda uma grafia por valor).
- **Calendário (FeriadosTCU), cópias de teste fora do repositório:** acrescentar um dia útil alterou só as horas no Horário TCU (13 chamados, todos da contagem Horário TCU; nenhum 24x7 mudou; `Tini (h)` e `Tsol (h)` iguais); retirar um dia alterou 2 chamados, também só no Horário TCU; data inválida, data repetida, seção desconhecida, calendário sem datas e arquivo ausente param a execução com a linha do problema. Num PBIP de teste, data inválida em `FeriadosTCU` fez a atualização falhar ("Calendario FeriadosTCU invalido: linha 50: data invalida '31-02-2026'") antes de qualquer consulta ao banco. Nenhuma data de teste ficou nos PBIX, no SQL ou no repositório.
- **PBIX:** `Painéis/Virtual TI/painel-virtual-carga-completa-sem-incremental-2026-12-15.pbix`. O `painel-virtual.pbix` anterior não foi alterado.

### Republicação no Power BI Service (roteiro; não executado)

Nenhuma publicação foi feita nesta etapa. Roteiro para a equipe que publica:

1. No Power BI Desktop, abra o PBIX de carga completa, **Atualizar** e confira
   os números (seção de conferência deste documento).
2. **Página Inicial → Publicar** no workspace do painel, **substituindo** o
   modelo semântico existente. O modelo publicado deixa de ter política
   incremental; as partições antigas do serviço são descartadas.
3. No serviço, *modelo semântico → Configurações → Credenciais da fonte de
   dados*: só o SQL Server (`bdados-14r`, `mdb`), pelo gateway, como hoje. Não há
   fonte SharePoint nem fonte de nuvem (se ainda aparecer uma credencial antiga
   de SharePoint, ela não é usada).
4. *Atualizar agora* e conferir o *Histórico de atualização* (*Concluído*). A
   primeira atualização já é a carga completa; o tempo esperado é o da medição
   abaixo, mais a latência do gateway.
5. Conferir que *Baixar este arquivo* (PBIX completo) está disponível.
6. Reativar o agendamento existente, se tiver sido pausado, e conferir o
   histórico depois da primeira execução agendada.

Validação no Service: **pendente** (só uma atualização real no serviço
confirma).

