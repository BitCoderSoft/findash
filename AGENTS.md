# AGENTS.md — FinDash

Contexto técnico para qualquer agente (ou dev) que for continuar este projeto.

## O que é

**FinDash** é um sistema local de controle financeiro de investimentos, inspirado
nas plataformas Investidor10 e Smartfolio. O usuário registra manualmente suas
operações (compras, vendas, entradas, saídas, conversões, staking, proventos) e o
sistema calcula patrimônio, rentabilidade e comparações com índices — cruzando
com cotações reais via brapi.dev (B3) e Binance (cripto).

Uso é local e single-tenant: autenticação existe para separar contas na mesma
máquina, mas não há servidor nem deploy público.

## Stack

**O projeto migrou de Python/Django para uma aplicação web single-file.**

- **Arquivo principal: `index.html`** — HTML + CSS + JS puro, sem framework,
  sem bundler, sem servidor. Basta abrir no navegador.
- **"Banco de dados"**: `localStorage` do navegador, acessado via camada de
  abstração `armazem` (nunca usar `localStorage` diretamente no código — ver
  seção Armazenamento).
  Chave principal: `DASH_FINANCE_DB_V1`.
- **Autenticação**: client-side com hash simples de senha armazenado no
  `localStorage`. Não é segurança de produção — é só para separar dados de
  contas distintas na mesma máquina. Não reutilizar essas senhas em outros lugares.
- **Cotações B3 (Ação/FII/BDR)**: brapi.dev — token `BRAPI_TOKEN` hardcoded no
  arquivo (uso pessoal, nunca publicado). Cache de 30 minutos por símbolo via
  `armazem`.
- **Cotações cripto**: Binance REST API (endpoints públicos, sem chave) com
  fallback entre `data-api.binance.vision` e `api.binance.com`.
- **USD-BRL histórico**: BCB SGS série 1 (API pública, sem token) — mesma
  infraestrutura do CDI. Usado exclusivamente para preencher `cotacoesFechamento[mes]["USDBRL"]`.
- **Indicadores fundamentalistas**: bolsai.com.br — desativados
  (`INDICADORES_LIGADOS = false`) até resolver bloqueio de CORS no navegador.
- **Sem dependências de terceiros**: zero npm, zero pip. `index.html` + os
  arquivos em `js/` são suficientes (fontes via Google Fonts, tudo mais inline).
- **Não há `venv/`, `requirements.txt`, `manage.py` nem migrations** — tudo isso
  era da fase Django e não se aplica mais.
- **Refatoração em andamento** (`feat-refatoracao`): o JS está sendo extraído do
  `<script>` inline em arquivos separados em `js/`. Todos como scripts clássicos
  (sem ES modules / `import`/`export`) para manter compatibilidade com `file://`
  e GitHub Pages. Ordem de carregamento obrigatória — ver seção abaixo.

## Arquivos principais

```
index.html          ← FONTE DA VERDADE. ~7 400 linhas (HTML + CSS + IIFE JS).
                      Abrir direto no navegador, sem servidor.
js/constantes.js    ← extraído (Bloco 1): tokens, chaves, TTLs, classes, cores
js/armazem.js       ← extraído (Bloco 2): camada armazem (localStorage / memória)
js/data.js          ← extraído (Bloco 3): CRUD + motor de carteira + KPIs
js/utils.js         ← extraído (Bloco U): formatação, datas, escapeHtml
js/graficos.js      ← extraído (Bloco 4): Chart.js + SVG de evolução/alocação
js/market.js        ← extraído (Bloco 5): market data (brapi, Binance, BCB, bolsai)
js/engine.js        ← extraído (Bloco 6): engine de rentabilidade (Modified Dietz, fechamento mensal, MTD)
```

O restante da estrutura de diretórios (`investments/`, `dash_finance/`,
`manage.py`, `requirements.txt`, `venv/`) é legado da fase Django — pode ser
ignorado ou removido; não é mais mantido.

### Ordem de carregamento dos scripts (obrigatória)

```html
<script src="js/constantes.js"></script>   <!-- sem dependências -->
<script src="js/armazem.js"></script>       <!-- usa: CONSTANTES -->
<script src="js/data.js"></script>          <!-- usa: CONSTANTES, ARMAZEM -->
<script src="js/utils.js"></script>         <!-- usa: CONSTANTES (CLASSES_INTEIRAS) -->
<script src="js/graficos.js"></script>      <!-- usa: CONSTANTES, utils -->
<script src="js/market.js"></script>        <!-- usa: CONSTANTES, ARMAZEM, utils, data -->
<script src="js/engine.js"></script>        <!-- usa: CONSTANTES, ARMAZEM, data, utils, market -->
<script>                                    <!-- IIFE: usa tudo acima -->
(function () { 'use strict';
  /* ROTEAMENTO, COMPONENTES UI, PÁGINAS, BOOTSTRAP */
})();
</script>
```

Todos os arquivos `js/` declaram funções no escopo global (sem IIFE). O IIFE
em `index.html` acessa tudo via globals. Não introduzir `import`/`export` —
quebra `file://` e GitHub Pages.

## Estrutura interna de index.html

O arquivo segue esta ordem:

1. **Comentário de cabeçalho** — guia de manutenção com todas as mudanças
   marcadas por tag (`[MOTOR v2]`, `[CRIPTO v1]`, etc.) e pendências de porte
   para quem quiser ressuscitar o Django.
2. **`<style>`** — design system completo (~1 600 linhas de CSS).
3. **`<body>`** — contém apenas `<div id="app"></div>` + uma faixa de aviso de
   armazenamento. Todo o HTML das páginas é gerado por JS.
4. **`<script src="js/...">` tags** — 7 arquivos externos (ver acima).
5. **`<script>` (IIFE)** — JavaScript restante, organizado em blocos marcados
   com comentários `/* ===...=== */`.

### Blocos JS — estado da extração

| Bloco | Arquivo atual | Status |
|---|---|---|
| CONSTANTES | `js/constantes.js` | ✅ extraído |
| ARMAZENAMENTO | `js/armazem.js` | ✅ extraído |
| CAMADA DE DADOS + MOTOR | `js/data.js` | ✅ extraído |
| UTILITÁRIOS | `js/utils.js` | ✅ extraído |
| GRÁFICOS | `js/graficos.js` | ✅ extraído |
| MARKET DATA (brapi, Binance, BCB, bolsai) | `js/market.js` | ✅ extraído |
| ENGINE DE RENTABILIDADE (Modified Dietz, fechamento, MTD) | `js/engine.js` | ✅ extraído |
| ROTEAMENTO | `index.html` IIFE | pendente |
| COMPONENTES UI | `index.html` IIFE | pendente |
| PÁGINAS | `index.html` IIFE | pendente |
| BOOTSTRAP | `index.html` IIFE | pendente |

## Páginas / Rotas

| Rota | Função JS | Descrição |
|---|---|---|
| `/login` | `renderLogin()` | Tela de login (split-screen) |
| `/register` | `renderRegister()` | Cadastro de conta |
| `/` | `renderDashboard(user)` | Resumo: KPIs, gráfico de evolução, donut, rankings |
| `/posicoes` | `renderPosicoes(user)` | Posições por ativo e por classe, rentabilidade, destaques |
| `/proventos` | `renderProventos(user)` | Histórico de proventos, YoC |
| `/transacoes` | `renderTransacoes(user)` | CRUD de lançamentos (tabela + drawer) |
| `/ativo/:ticker` | `renderAtivoDetalhe(user, ticker)` | Detalhe do ativo: gráfico histórico, indicadores, lançamentos |
| `/balanceamento` | `renderBalanceamento(user)` | Alocação ideal por classe, notas por ativo, simulador de aporte |
| `/objetivos` | `renderObjetivos(user)` | Metas de patrimônio/renda; progresso e prazo estimado |
| `/backup` | `renderBackup(user)` | Export/import JSON da carteira + verificação de integridade |

A navegação é client-side via `data-rota="<rota>"` em links/botões — não há
`href` nos links internos (imposto pelo ambiente do preview do claude.ai, mas
mantido por consistência). A função `navegar(rota)` centraliza todo o roteamento.

## Modelo de dados (localStorage)

Tudo persiste em um único objeto JSON na chave `DASH_FINANCE_DB_V1`:

```js
{
  nextId: Number,          // contador global de IDs
  usuarios: [...],         // { id, username, email, passwordHash, criadoEm }
  ativos: [...],           // { id, ticker, classe, mercado, criadoEm }
  transacoes: [...]        // ver abaixo
}
```

### Ativo

- `ticker`: string maiúscula, trimada.
- `classe`: `'ACAO' | 'FII' | 'BDR' | 'ETF' | 'CRIPTO' | 'RENDA_FIXA'`.
- `mercado`: `'BOLSA' | 'CRIPTO'` — determina quais tipos de transação são
  permitidos e qual fonte de cotação usar.

### Transação

```js
{
  id, usuarioId, ativoId,
  tipo,              // ver abaixo
  data,              // 'YYYY-MM-DD'
  quantidade,        // Decimal simulado como Number (CLASSES_INTEIRAS bloqueia fração em Ação/FII/BDR)
  precoUnitario,     // null em ENTRADA/SAIDA/STAKE/PROVENTO/RENDIMENTO_RF
  taxas,             // 0 por padrão
  // Apenas CONVERSAO:
  ativoDestinoId,
  quantidadeDestino,
  criadoEm           // timestamp para desempate de ordenação
}
```

### Tipos de transação por mercado

| Mercado | Tipos permitidos |
|---|---|
| BOLSA (Ação/FII/BDR/ETF) | `COMPRA`, `VENDA`, `PROVENTO` |
| CRIPTO | `COMPRA`, `VENDA`, `ENTRADA`, `SAIDA`, `CONVERSAO`, `STAKE` |
| RENDA_FIXA | `APORTE`, `RENDIMENTO_RF`, `RESGATE` |

Semântica dos tipos:

- `COMPRA` / `APORTE` → soma quantidade **e** custo (qtd × preço + taxas).
- `ENTRADA` / `STAKE` → soma **só** quantidade; custo zero (ex.: airdrop, staking).
- `VENDA` / `SAIDA` → retira quantidade e o custo proporcional pelo PM vigente.
- `CONVERSAO` → retira da origem pelo PM e migra esse mesmo custo para o ativo
  destino (campo `ativoDestinoId` + `quantidadeDestino`).
- `PROVENTO` / `RENDIMENTO_RF` → não mexe na posição; vai para o total de proventos.
- `RESGATE` (RF) → subtrai do saldo líquido da posição RF (`saldo = Σ APORTE + Σ RENDIMENTO_RF − Σ RESGATE`). Fluxo negativo no Modified Dietz. Delta negativo na evolução mensal. Posição some da tela de Posições quando `saldo ≤ 0` (resgate total); com resgate parcial, coluna "Resgatado" aparece na tabela RF. `rfRendimentos` e `numPosicoes` excluem posições com `saldo ≤ 0`.

### Preço médio ponderado

`processarCarteira()` é a única fonte de verdade para posições. Algoritmo:

1. Ordenar transações por `(data, PRIORIDADE_NO_DIA[tipo], criadoEm, id)`.
   - Compras antes de vendas no mesmo dia é crucial: uma compra e uma venda
     no mesmo dia só é válida se a compra vier primeiro.
2. Processar cada transação acumulando `quantidade`, `custoTotal` e
   `qtdComCusto` (quantidade que tem custo — exclui ENTRADA/STAKE).
3. PM = `custoTotal / qtdComCusto` (não divide pela quantidade total, para
   que staking não diluir o PM das compras pagas).
4. Residuo `< QTD_EPSILON` (1e-9) é zerado para evitar artefatos de ponto
   flutuante (equivalente ao `Decimal` do Python, mas JS não tem Decimal nativo).

**Não reimplementar este cálculo em outro lugar.** Toda lógica derivada
(destaques, KPIs, balanceamento, objetivos) chama `processarCarteira()` e
usa seu resultado.

### Validação cronológica de venda

`verificarCronologia(transacoes, novaTransacao, ativoId)` verifica que a
venda/saída/conversão não vai deixar nenhuma transação posterior no negativo —
validação considerando a posição **na data** do lançamento, não a posição total
de hoje. Isso previne: "comprei 10 em jan, vendi 10 em fev, tentei editar a
compra de jan para 5 → a venda de fev ficaria inválida".

## Market data

### brapi.dev (B3 — Ação/FII/BDR)

- Uma requisição por símbolo (plano gratuito não aceita batch).
- **Todas** as chamadas à brapi passam por `brapiFetch()`, que serializa numa
  fila global — o plano em uso não aceita mais de 1 requisição em voo
  simultâneo para nenhum endpoint (testado: paralelo derruba a conexão).
- Cache de **6 horas** por símbolo (`CACHE_TTL_MS`), armazenado no
  `armazem` sob a chave `DASH_FINANCE_QUOTE_CACHE_V1`. O TTL é contado a partir
  do momento da busca e persiste no `localStorage` — sobrevive ao fechar/reabrir o
  app. Só expira se o usuário abrir o app após 6h da última busca daquele ticker.
- Falha individual (ticker inválido, rede) não quebra o resto — símbolo
  ausente vira `null` em todos os campos derivados.
- Quando uma cotação expira e é buscada de novo, o histórico do ticker (1mo/1d)
  é aquecido em segundo plano na mesma janela, para que a página de detalhe
  não precise esperar.

### Binance (Cripto)

- Tenta cotação em BRL primeiro (`<TICKER>BRL`). Se o par não existir ou estiver
  parado (preço < R$ 0,50 ou variação zerada), cai para `<TICKER>USDT × USDTBRL`.
- Dois base URLs com fallback: `data-api.binance.vision` → `api.binance.com`.
- Não passa pela fila `brapiFetch()` — são APIs independentes.

**`[CRIPTO v1.3]`** `buscarPrecosMensaisCripto(ticker, dataInicio)` sempre busca `USDTBRL`
klines de forma independente (não depende de ter USDT na carteira do usuário). Verifica
se o par BRL está "vivo" checando se há dado para `mesAtual` ou `mesPrev`; se morto
(ex.: ENABRL ativo apenas jan–mar/2026, ATOMBRL ativo apenas até 2023), usa fallback
USDT×USDTBRL automaticamente.

### BCB SGS (USD-BRL)

- Série 1 do BCB SGS — taxa de câmbio USD-BRL diária, pública, sem token.
- `buscarUsdBrlMensal(dataInicio)` — chunks implícitos via uma única chamada com
  `dataInicial/dataFinal`, agrega o último valor por mês (fechamento do último dia útil).
  Armazena em `USDBRL_HIST_KEY`. Meses fechados imutáveis; mês corrente e mesPrev atualizáveis.
- `completarUsdBrlFechamento(usuarioId)` — roda no boot independente de haver meses pendentes.
  Busca o histórico completo desde a primeira transação e preenche `cotacoesFechamento[mes]["USDBRL"]`
  em snapshots existentes que ainda não têm o campo.

### Rankings (widget do Resumo)

- Ações em alta, ações em queda, FIIs por liquidez, cripto (BTC/ETH/USDT) em
  reais — buscados via `buscarRankings()`, cache separado
  (`DASH_FINANCE_RANKING_CACHE_V1`), também **6 horas** (mesmo `CACHE_TTL_MS`).

### bolsai.com.br (indicadores fundamentalistas)

- Desativado (`INDICADORES_LIGADOS = false`) — CORS bloqueia chamadas do
  navegador com a chave no cabeçalho; tentativa de fallback com `?api_key=`
  na URL também bloqueada. Reativar quando houver solução de proxy ou CORS
  oficial.
- Cache diário (expira à meia-noite UTC) quando ativado.

## Rentabilidade mensal (RENT v4)

O cálculo de rentabilidade usa **Modified Dietz** e **patrimônio a valor de mercado**.

### Fórmula (meses fechados)

```
Numerador   = PatrimonioFim − PatrimonioInicio − AportesLiquidos + Proventos
Denominador = PatrimonioInicio + AportesLiquidos × 0.5   ← Modified Dietz
Rentabilidade = Numerador / Denominador × 100
```

- **PatrimonioInicio/Fim**: `patrimonioNaData(usuarioId, anoMes, precosMensaisPorTicker)`
  — reconstrói posições até o último dia do mês + aplica preços históricos.
  RF usa custo acumulado (sem cotação de mercado).
- **AportesLiquidos**: `aportesLiquidosNoMes` — COMPRA/APORTE menos VENDA/SAIDA.
  ENTRADA, STAKE, CONVERSÃO, PROVENTO e RENDIMENTO_RF não são fluxos de capital.
- **Proventos**: `proventosNoMes` — soma de PROVENTO + RENDIMENTO_RF do mês
  (necessário para não distorcer o retorno no efeito ex-dividendo).
- **Fallback de preço**: se não tiver histórico para um ticker, usa preço médio
  de custo da posição naquela data.

### Fonte de preços históricos

| Classe | Fonte | Persistência |
|---|---|---|
| Ação/FII/BDR | brapi `startDate/endDate&interval=1d` em chunks de 90 dias | `STOCK_HIST_KEY` (localStorage, permanente) |
| Cripto | Binance klines `interval=1M`, limit dinâmico desde `dataInicio` | em memória por sessão |
| Renda Fixa | Custo contábil (sem API) | — |

**`[EVOL v1]`** — Gráfico de barras "Evolução do patrimônio" em `renderDashboard`:
para meses fechados, `patrimonioNaData` era chamado só com `loadStockHist()` (B3).
Cripto não tem entrada em `stockHist`, caía no fallback de custo → zero delta.
Fix: antes de chamar `patrimonioNaData`, mescla `cotacoesFechamento` no mapa de
preços para fornecer os fechamentos reais de cripto (e B3, sem sobrescrever).
Tag adicionada em `renderDashboard` (index.html).

**`[HIST v1]`** — Plano free brapi suporta apenas `interval=1d`; `range=2y` e `interval=1mo`
retornam erro. A solução usa `startDate/endDate` com janelas ≤ 90 dias (chunks gerados por
`gerarChunks()`). Meses fechados gravados em `STOCK_HIST_KEY` nunca são sobrescritos;
só o mês corrente atualiza a cada abertura.

O campo `date` da brapi retorna timestamp Unix em **segundos**. `normalizarDataBrapi(ts)`
converte para `"YYYY-MM"`. Candles diários chegam em ordem **decrescente** — `_agregarMensalDescendente`
toma o primeiro candle por mês (= fechamento mais recente do mês).

Ver `docs/rentabilidade.md` para documentação detalhada da estratégia.

### MTD (mês corrente em andamento)

`obterMTD(usuarioId, cotacoes, cdiHoje)` calcula rentabilidade parcial do mês
atual usando cotações ao vivo (as mesmas já buscadas no dashboard). Resultado
marcado como `parcial: true` — aparece no heatmap com asterisco. Não é gravado
no `historicoRentabilidade`; existe só em `_mtdCache` (memória de sessão).

**`patrimonioInicio` no MTD**: calculado via `patrimonioNaData(usuarioId, anoMesAnterior, loadStockHist())`
— **não** usa `histPrev.patrimonioFim` do histórico fechado. Motivo: o snapshot
armazenado reflete o estado da carteira no momento do fechamento; transações
retroativas adicionadas depois (como um aporte de RF em mês já fechado) não
atualizam esse snapshot. O cálculo dinâmico inclui sempre o estado atual das
transações. Fallback para o valor histórico apenas se `patrimonioNaData` retornar 0.

### Fluxo de fechamento

`fecharMesAnteriorSeNecessario(usuarioId)` roda em background no boot, retorna
`Promise<number>` (meses novos fechados). Ao terminar com `novos > 0`, chama
`atualizarHeatmapDOM` que substitui o bloco `#rentab-bloco` completo (gráfico
acumulado + heatmap) sem re-renderizar a página.

**Sequência de boot (após login):**
1. `popularCotacoesFechamentoRetroativo(userId)` — síncrono, preenche snapshots com cache local (stockHist + ibovHist + usdBrlHist)
2. `fecharMesAnteriorSeNecessario(userId)` — busca preços + IBOV + USDBRL via APIs, fecha meses pendentes, atualiza IBOV/USDBRL em snapshots existentes
3. `.then`: `completarCotacoesFechamentoCripto(userId)` — preenche preços cripto faltantes em snapshots já existentes (pares BRL mortos → fallback USDT)
4. `.then`: `completarUsdBrlFechamento(userId)` — preenche USDBRL em snapshots existentes (roda mesmo sem meses pendentes)

### Migração de versão

Flag `db.historicoRentabilidadeVersao`. Versão atual: **8**. Ao subir para uma
versão nova, apagar `historicoRentabilidade` e incrementar o número — o
fechamento automático recalcula tudo no próximo boot. Nunca recalcular meses já
fechados automaticamente fora da migração de versão.
Histórico de versões: 4 = Modified Dietz base; 5 = preços reais via chunks B3;
6 = primeiro mês com rentabilidade real (PI=0) + gráfico acumulado estilo Investidor10;
7 = CDI do `primeiroMes` pro-rateado desde a data real do primeiro lançamento (não o mês inteiro);
8 = corrige dupla-contagem de `RENDIMENTO_RF` em `proventosNoMes` (já incluído em `patrimonioNaData`).

### Gráfico de linha acumulada

`dadosChartJsRentabAcumulada(usuarioId, mtd, ibovMapa, filtro)` gera séries acumuladas
(Carteira, CDI e IBOV) em % para Chart.js. Renderizado por `htmlChartJs`.
Exibido dentro de `secaoRentabilidadeHTML`, que agrupa título + subtítulo +
seletor de período + gráfico + heatmap.

**Seletor de período (`[PERIOD v1]`)**: `_periodoRentab` (estado de sessão, padrão `'tudo'`)
controla o filtro aplicado ao gráfico e ao heatmap. Valores: `'3m'`, `'6m'`, `'ytd'`, `'1a'`,
`'tudo'`. Botões `.periodo-btn` em `.periodo-selector` alternam o estado via `data-periodo-rentab`
e chamam `atualizarHeatmapDOM`. Quando um filtro está ativo, a série acumulada reinicia em 0%
no início do intervalo filtrado — semanticamente correto para "últimos N meses". `heatmapCelulasHTML`
recebe o mesmo `filtro` para exibir apenas as células do período selecionado.

**Origem no zero**: a função prepende um ponto `(origemLabel, 0, 0, 0)` antes do
primeiro mês calculado. O label vem do `primeiroMes` (mês de formação) quando
existe; caso contrário é derivado do mês anterior ao primeiro ponto. As três
linhas partem do mesmo 0% — a divergência visual reflete apenas retorno
incremental, nunca artefato de base diferente.

**Linha IBOV**: terceira série, vermelha tracejada (`#dc2626`, `borderDash: [4,3]`).
O retorno acumulado usa `ibovMapa[mes] / ibovMapa[mesAnterior] - 1` para cada
ponto. Se o mapa não tiver o par de meses necessário, aquele ponto fica em 0
(não quebra a série).

**IBOV — fonte e persistência** (`buscarPrecosMensaisIBOV(dataInicio)`):

- **`[HIST v1]`** Mesma arquitetura de chunks de 90 dias que `buscarPrecosMensaisB3`.
  Reutiliza `_fetchChunksB3('%5EBVSP', ...)` internamente.
- `dataInicio`: data do lançamento mais antigo de qualquer ativo de bolsa do usuário
  (passada por `renderDashboard` e `fecharMesAnteriorSeNecessario`). Garante cobertura
  total do histórico da carteira.
- O histórico acumulado fica em `IBOV_HIST_KEY = 'DASH_FINANCE_IBOV_HIST_V1'`
  no `armazem`. Meses fechados nunca são sobrescritos; mês corrente atualiza sempre.
- Helpers: `loadIBOVHist()` / `saveIBOVHist(mapa)` — leitura/gravação via `armazem`.
- `_ibovMapaCache` — cache de sessão em memória (evita refetch na mesma abertura).
- `renderDashboard` passa `ibovMapa` para `secaoRentabilidadeHTML`; se o mapa
  vier vazio (falha de rede, primeira abertura sem histórico), a linha IBOV
  simplesmente não é adicionada ao gráfico — nenhum erro.

### Heatmap (mês a mês)

Células renderizadas por `heatmapCelulasHTML`. Dimensões atuais: `72px` de
largura, `padding: 4px 5px` (compacto). Cores:
- **Acima do CDI**: verde claro.
- **Abaixo do CDI**: vermelho claro.
- **Formação** (`primeiroMes`): neutro com texto "formação / sem base".
- **Mês corrente** (`parcial: true`): fundo azul claro + borda tracejada + fontes
  em azul `#2563eb` — identidade visual própria, separada das células fechadas.

Ver `docs/heatmap.md` para documentação detalhada do processo de fechamento,
MTD, sequência de boot e atualização cirúrgica do DOM.

### Card "Resultado vs custo" (dashboard)

O quarto KPI do Resumo exibe:
- Valor principal: `(saldo + proventos − custo) / custo` em %.
- Linha secundária: CDI estimado do mês atual (`cdiHoje.cdiMesEst`), vindo da
  busca de CDI (BCB SGS 12) — substitui o chip de acumulado que existia antes.
- Botão `?` que abre `#drawer-info-resultado-custo`: gaveta com os valores reais
  do momento (resultado %, CDI/mês, acumulado carteira vs CDI, delta p.p.) e 4
  parágrafos explicativos em linguagem leiga.

### Card "Lucro/Prejuízo" no KPI de Resumo

O terceiro KPI do Resumo foi redesenhado com dois sub-blocos:
- **Lucro total** (topo): `lucroTotal + provTotal` — valorização + dividendos recebidos. Se
  há proventos, exibe "incluindo dividendos" abaixo.
- **Lucro/Prejuízo** (base): `lucroTotal` (só valorização) com percentual `lucroTotal / valorInvestido`.
- Ambos em `font-size: 1.2rem` (menor que o `kpi-value` padrão) para compactar o card.

## Armazenamento (`armazem`)

**Nunca usar `localStorage` diretamente.** Toda leitura/escrita passa por:

```js
armazem.get(chave)        // retorna string | null
armazem.set(chave, valor) // valor sempre string
armazem.remove(chave)
```

Internamente `armazem` escolhe o backend:
- `'local'` → `localStorage` (arquivo aberto direto no navegador — caso normal).
- `'memory'` → objeto JS em memória (preview do claude.ai bloqueia
  `localStorage`; uma faixa amarela avisa o usuário).

Chaves do sistema:

| Chave | Conteúdo |
|---|---|
| `DASH_FINANCE_DB_V1` | JSON principal (usuários, ativos, transações) |
| `DASH_FINANCE_SESSION_V1` | Sessão ativa `{ userId }` |
| `DASH_FINANCE_QUOTE_CACHE_V1` | Cache de cotações B3 |
| `DASH_FINANCE_HIST_CACHE_V1` | Cache de histórico de preço (detalhe do ativo) |
| `DASH_FINANCE_RANKING_CACHE_V1` | Cache de rankings de mercado |
| `DASH_FINANCE_IBOV_HIST_V1` | Histórico acumulado mensal do IBOV (`{ "YYYY-MM": close, "_mesPrevOk": "YYYY-MM" }`) |
| `DASH_FINANCE_IFIX_HIST_V1` | Histórico acumulado mensal do IFIX (`{ "YYYY-MM": close, "_mesPrevOk": "YYYY-MM" }`) |
| `DASH_FINANCE_STOCK_HIST_V1` | Histórico acumulado mensal por ticker B3 (`{ "ITSA4": { "YYYY-MM": close } }`) |
| `DASH_FINANCE_USDBRL_HIST_V1` | Histórico acumulado mensal USD-BRL via BCB SGS 1 (`{ "YYYY-MM": close }`) |
| `DASH_FINANCE_FECHAMENTOS_V1` | Snapshot de cotações no fechamento (`{ "YYYY-MM": { "TICKER": price, "IBOV": price, "USDBRL": price } }`) |

## Design system (CSS)

Princípios — manter consistência em telas novas:

- **Acento grafite/quase-preto** (`--color-primary: #201c1a`), não indigo como
  na fase Django. Verde/vermelho semânticos só para ganho/perda.
- **Tipografia compacta**: `--text-xs` (12px) a `--text-3xl` (36px). Nada de
  fonte gigante em card financeiro.
- **Superfícies planas**: bordas hairline, sombra só como reforço sutil.
  Exceção: drawer usa sombra mais presente (camada flutuante).
- **Raio contido**: 8–14px. Nada de 20px+ em card financeiro.
- **Paleta de classes** (`CORES_CLASSE`): azul/Ação `#2a78d6`, laranja/FII
  `#eb6834`, roxo/BDR `#8a5cd6`, verde/Cripto `#1baf7a`, amarelo/Renda fixa
  `#eda100`. Ordem fixa nas legendas — não muda conforme a carteira muda.
- **App shell**: topbar horizontal em desktop, menu sanduíche em mobile.
- **Drawer**: slide-over lateral direito (`min(520px, 92vw)`). Mesmo padrão
  da fase Django, portado para JS puro.
- **Mobile/PWA**: `@media (max-width: 768px)` ativa layout de cartões
  para tabelas, botão flutuante `+` para novo lançamento, menu sanduíche,
  tela cheia no formulário de lançamento.
- Todo CSS novo vai no `<style>` do próprio arquivo, não em arquivo externo.

## Convenções de manutenção

- **Tags de mudança**: toda divergência do comportamento original Django fica
  marcada com uma tag no código: `// [MOTOR v2 · 28/09/2026]`, `// [CRIPTO v1]`,
  etc. Procurar pela tag para achar todos os pontos afetados.
- **`APP_VERSAO`**: incrementar ao entregar uma versão com mudança relevante.
  Só alterar `var APP_VERSAO` (linha ~2471) e `var CACHE` em `service-worker.js` — o rodapé usa essa variável.
- **`BRAPI_TOKEN` / `BRAPI_TOKEN_2`**: hardcoded em `js/constantes.js`. Dois tokens
  alternados via `getBrapiToken()` (janela de 6h). Arquivo é de uso pessoal;
  **nunca versionar/publicar com os tokens reais**.
- **Novo ativo ou tipo de transação**: atualizar `CLASSES`, `CLASSES_ORDEM`,
  `CLASSES_LANCAVEIS`, `CLASSES_BOLSA`, `CLASSES_INTEIRAS`, `CORES_CLASSE` e `TIPOS_POR_MERCADO`.
- **Nova página**: criar `renderNovaPagina(user)`, registrar em
  `renderCurrentRoute()`, adicionar item no topbar/menu mobile.

## Débitos técnicos conhecidos

- `BRAPI_TOKEN` / `BRAPI_TOKEN_2` hardcoded em `js/constantes.js` — aceitável para uso pessoal, jamais subir ao git.
- Hash de senha simples — não é segurança real; adequado para separar contas
  na mesma máquina, não para proteger dado sensível contra atacante local.
- `INDICADORES_LIGADOS = false` — indicadores da bolsai desativados por CORS.
- `localStorage` não é compartilhado entre navegadores/dispositivos — backup
  manual (página Backup) é o único mecanismo de persistência fora do browser.
- Sem testes automatizados.
- Renda Fixa parcialmente implementada (APORTE/RENDIMENTO_RF/RESGATE existem; UI de aporte ainda básica).
- Formulário não impede quantidade fracionada em Ação/FII/BDR no campo de
  quantidade (a validação `CLASSES_INTEIRAS` bloqueia, mas a mensagem de erro
  pode ser melhorada).

## Roadmap (atualizado)

1. ✅ Design system e fluxo de autenticação.
2. ✅ Modelo de dados (ativos, transações, proventos).
3. ✅ CRUD de lançamentos via drawer.
4. ✅ Dashboard com KPIs reais (sem cotação).
5. ✅ Tela de Posições com preço médio.
6. ✅ Integração brapi (cotação B3, rentabilidade, logos).
7. ✅ Motor de carteira v2: 5 tipos de transação + STAKE, validação cronológica,
      BDR como nova classe, preço médio de compra separado de quantidade com custo.
8. ✅ Cripto via Binance com fallback BRL → USDT×USDTBRL.
9. ✅ Proventos implementados (lançamento manual, YoC, retorno total).
10. ✅ Tela de Ativo (histórico de preço, indicadores, lançamentos do ativo).
11. ✅ Balanceamento (alocação ideal, simulador de aporte).
12. ✅ Objetivos (metas de patrimônio/renda, prazo estimado).
13. ✅ Backup (export/import JSON, verificação de integridade).
14. ✅ Mobile/PWA (menu sanduíche, botão flutuante, tabelas em cartão).
15. ✅ Rankings de mercado no Resumo.
16. **Pendente**: reativar indicadores bolsai (resolver CORS ou criar proxy).
17. **Pendente**: suporte multi-dispositivo (hoje cada browser tem sua própria
      carteira — export/import é o workaround atual).
18. ✅ Modo escuro (`[DARK v1]`): variáveis CSS em `@media (prefers-color-scheme: dark)` e `[data-theme="dark"]`; `--color-hero-bg` separa o fundo do KPI hero de `--color-primary`; botão `◑`/`☀` no topbar; `aplicarTema()` + `alternarTema()` com persistência em `DASH_FINANCE_THEME_V1`; cores de grade do Chart.js adaptadas por tema (`rgba(255,255,255,0.09)` no escuro); `color-scheme: dark` para inputs/selects nativos.
19. ✅ Comparação com índices (CDI, IBOV, IFIX) no gráfico acumulado de rentabilidade.
20. ✅ Histórico de preços mensais via chunks de 90 dias (`[HIST v1]`) — corrige
      rentabilidade 0% em carteiras antigas; estratégia `startDate/endDate` no
      plano free brapi; fechamentos acumulados em localStorage permanente;
      backup v2 exporta/importa `stockHist` e `ibovHist`.
21. ✅ Primeiro mês com rentabilidade real via Modified Dietz (PI=0); gráfico
      acumulado no estilo Investidor10 (origin = primeiro mês real, sem ponto
      sintético pré-carteira); gráfico de barras evolutivo a valor de mercado
      mês a mês com split custo/ganho por barra.
22. ✅ Gráfico de barras com dados dinâmicos via `patrimonioNaData + stockHist`
      (corrige exibição quando RF ou outros ativos são lançados retroativamente após
      meses já fechados). MTD também usa `patrimonioNaData` para `patrimonioInicio`
      pelo mesmo motivo. Sombra da gaveta corrigida (só aparece com `.drawer.open`).
23. ✅ Dashboard — KPI "Lucro/Prejuízo" redesenhado: dois sub-blocos (Lucro total c/
      dividendos + Lucro/Prejuízo s/ dividendos com %). Card Proventos: removido
      texto "s/ custo" do YoC.
24. ✅ Proventos — filtro por ativo, YoC individual por lançamento, cards de resumo
      aprimorados (YoC acumulado, total últimos 12 meses, gaveta "ver detalhe" com
      totais por ativo pagante, ativo + data no maior provento).
25. ✅ Posições — ordenação clicável por Quantidade, Rentabilidade e Saldo atual em
      todos os grupos (Ação, FII, BDR, Cripto). Estado `_ordemPosicoes` reseta ao
      sair da página. Primeiro clique: decrescente (maior primeiro).
26. ✅ `cotacoesFechamento` — snapshot de cotações por mês fechado (`[FECH v1]`), com
      `_mesPrevOk` para corrigir IBOV mid-month, `completarCotacoesFechamentoCripto` para
      pares BRL mortos (ENA/ATOM), e `completarUsdBrlFechamento` + BCB SGS 1 para USDBRL.
      Backup v3 exporta `cotacoesFechamento`, `usdBrlHist`, `mesAtual`; ibovHist exportado
      sem chaves de controle (prefixo `_`).
27. ✅ Import com IDs estáveis — transações preservam ID original do backup; ativos e
      objetivos novos usam ID original quando não há colisão; `nextId` recalculado como
      `max(todos os IDs) + 1` após import. `APP_VERSAO` 1.2.0.
28. ✅ Corrige dupla-contagem de `RENDIMENTO_RF` no Modified Dietz — `proventosNoMes` passa
      a incluir apenas `PROVENTO` (dividendos distribuídos); `RENDIMENTO_RF` já está em
      `patrimonioNaData` (saldo RF real). Migração v8 limpa e recalcula o histórico.
      `APP_VERSAO` 1.2.1.
29. ✅ Campo `descricao` (nota opcional) em todas as transações exceto Renda Fixa (`[CONV v1]`).
      Aparece no formulário de lançamento para BOLSA, CRIPTO e PROVENTO; exibido como linha
      secundária itálica na tabela de Lançamentos e na tabela de Proventos. Campo não armazenado
      quando vazio; editar sem nota remove a nota existente.
30. ✅ CONVERSAO com realização fiscal (`[CONV v1]`). Cotação do token de origem é buscada
      automaticamente na data da conversão via Binance (`buscarPrecoConversaoNaData`: ao vivo ou
      klines diários). `processarCarteira` recebe nova chave `realizado` por ID de transação.
      Com `precoUnitario`: destino entra pelo valor de mercado; ganho/perda registrado em
      `realizado[t.id]`. Sem cotação: comportamento legado (custo migra sem realização).
      Tabela de Lançamentos mostra preço/un. no campo Valor total para CONVERSÃOs com cotação.
      `APP_VERSAO` 1.3.0.
31. ✅ Lançamentos — filtros por ativo, classe e tipo de transação (`[TRANS v1]`). Três selects
      na barra superior da página; filtros combinados em AND; estado (`_filtroTransAtivo`,
      `_filtroTransClasse`, `_filtroTransTipo`) reseta ao sair da rota `/transacoes`. Mudar
      qualquer filtro reseta a página para 1.
32. ✅ Lançamentos — paginação com 25 linhas por página (`TRANS_POR_PAGINA = 25`). Controles
      "← Anterior / Próxima →" + indicador "Página X de Y · N lançamentos" no topo (alinhado
      à direita na barra de filtros) e no rodapé da tabela (centralizado). Controles ocultados
      quando há uma única página. Scroll suave ao topo ao trocar de página. Estado
      `_paginaTransacoes` reseta ao sair da rota ou ao mudar qualquer filtro. `APP_VERSAO` 1.4.0.
33. ✅ Modo escuro (`[DARK v1]`). Ver item 18 do roadmap.
34. ✅ Seletor de período no gráfico de rentabilidade acumulada (`[PERIOD v1]`): botões 3M / 6M /
      YTD / 1A / Tudo na barra do gráfico. Gráfico e heatmap filtrados em sincronia. Série
      reinicia em 0% no início do intervalo — semanticamente correto para "últimos N meses".
      Estado `_periodoRentab` reseta ao sair da página (junto com outros estados de sessão).
35. ✅ YoC na página Proventos corrigido — base de custo restrita a ACAO e FII quando filtro =
      "todos" (igual ao cálculo do Dashboard). Quando filtrado a um ativo específico, usa o custo
      daquele ativo independente da classe.
36. ✅ Página Análise — etapa 1 (`[ANAL v1]`): rota `/analise`, topbar e menu mobile. Fluxo em
      3 estados: intro (texto + botão "Analisar agora") → loading simulado (2,8 s, spinner +
      lista de passos) → resultado (4 abas). Engine `calcularAnalise()` lê `historicoRentabilidade`,
      posições e ibovMapa; calcula benchmarks por período, consistência, concentração e saúde.
      Footer sticky em páginas com pouco conteúdo via `#app { display:flex; flex-direction:column;
      min-height:100vh }` + `#app > main { width:100% }` + `.rodape-app { margin-top:auto }`.
37. ✅ Página Análise — etapa 2: resumo textual determinístico no topo da aba Benchmarks
      ("Sua carteira rendeu X% nos últimos 12 meses, superando/abaixo do CDI por N p.p.");
      semáforos visuais nos cards (dot colorido + seta + label CDI/IBOV substituem ✓/✗ texto);
      bloco "Alocação por classe" na aba Consistência com atual vs ideal (lê `calcularBalanceamento`
      + `lerBalanceamento`) e desvio em p.p. com cor — mostra aviso se ideais não definidos.
40. ✅ IFIX no gráfico acumulado de rentabilidade (`[IFIX v1]`): `buscarPrecosMensaisIFIX` via `XFIX11` na brapi (ETF B3
      que replica o IFIX — brapi não expõe `^IFIX` como índice direto). Mesma
      arquitetura de chunks de 90 dias do IBOV). Sempre buscado independente de haver FII na carteira — serve como
      referência comparativa de diversificação. Série verde (`#16a34a`), tracejada curta (`[2,2]`), oculta por padrão.
      `ifixHist` persistido em `DASH_FINANCE_IFIX_HIST_V1`; exportado/importado no backup. `IFIX` gravado nos
      snapshots `cotacoesFechamento` junto com `IBOV`. `_ifixMapaCache` para reutilização na sessão.
39. ✅ Classe ETF (`[ETF v1]`): nova classe `'ETF'` (cyan `#0891b2`) no mercado BOLSA. Mesmas
      colunas de Posições que Ação (Quantidade, Preço médio, Preço atual, Rentabilidade, Total
      investido, Saldo atual, Proventos, % da carteira). ETF aparece em: Balanceamento, Simulador
      de aporte, donut de alocação, heatmap/rentabilidade (via CLASSES_ORDEM), Análise (YoC inclui
      ETF na base). `tipoIndicador` retorna `null` para ETF (sem indicadores fundamentalistas).
      `CLASSES_INTEIRAS` inclui ETF (cotas inteiras na B3). Cotação via brapi.dev (mesmo endpoint
      de ACAO/FII/BDR).
38. ✅ Página Análise — etapas 3 e 4: aba Proventos com cards Total recebido, Últimos 12 meses,
      YoC acumulado, YoC 12m e Meses sem provento; grid "Por classe" quando há mais de uma classe
      pagadora. `calcularAnalise` inclui `RENDIMENTO_RF` no total de proventos (além de `PROVENTO`);
      YoC calculado separadamente só sobre proventos de renda variável (ACAO+FII). Aba Saúde com
      alertas de posição negativa (< −20% do PM, depois ajustado para −15% no item 55) e quantidade residual — residual restrito a classes
      BOLSA (ACAO/FII/BDR), excluindo CRIPTO onde frações pequenas são normais. Corrigido HTML
      malformado na aba Concentração (`<div>` → `<ul>` na mensagem "dentro dos limites") que causava
      as abas Proventos e Saúde ficarem aninhadas dentro do div de Concentração e invisíveis.
41. ✅ Multi-carteira (`[MULTI v1]`) — `APP_VERSAO` 1.5.0. Cada usuário pode ter N carteiras
      independentes. Dados migrados automaticamente: `migrarParaMultiCarteira()` no boot tagueia
      todas as transações/objetivos/historicoRentabilidade existentes com uma carteira "Principal"
      criada on-the-fly. Novas transações, objetivos e histórico de rentabilidade recebem
      `carteiraId` ao ser criados. `balanceamentos` reindexado por `carteiraId` (era `usuarioId`).
      Session agora armazena `{ userId, carteiraId }`. `carteiraIdAtual()` lê o ID da carteira ativa.
      Seletor no topbar: clique no nome do usuário abre dropdown com a lista de carteiras; checkmark
      na carteira ativa; botão de edição abre gaveta de renomear; "Nova carteira" cria uma nova e
      troca para ela imediatamente. Isolamento completo: mesma ticker em carteiras distintas = posições
      independentes. `stockHist`/`ibovHist`/`ifixHist`/`usdBrlHist` são globais (market data compartilhado).
      Backup exporta/importa apenas a carteira ativa. Corrigido bug: `verificarPosicaoEncerrada` usava
      `processarCarteira(usuarioId)` (inválido) → corrigido para `custoMedioPorAtivo(usuarioId)`.

42. ✅ Refatoração JS modular (`feat-refatoracao`) — extração progressiva do JS inline em
      arquivos `js/` independentes (scripts clássicos, sem ES modules). Blocos extraídos:
      `js/constantes.js` (Bloco 1), `js/armazem.js` (Bloco 2), `js/data.js` (Bloco 3),
      `js/utils.js` (Bloco U), `js/graficos.js` (Bloco 4), `js/market.js` (Bloco 5),
      `js/engine.js` (Bloco 6).
      Ver `docs/migracao.md` para histórico completo e decisões de design.
43. ✅ Corrige lucro fantasma no gráfico de barras "Evolução do patrimônio":
      (a) `evolucaoMensal` limitada dedução do RESGATE RF ao APORTE acumulado —
      impede custo negativo quando resgate inclui rendimentos que nunca entraram no custo;
      (b) `renderDashboard` mescla `cotacoesFechamento` no mapa de preços históricos antes
      de chamar `patrimonioNaData`, fornecendo fechamentos reais de cripto para meses
      fechados (antes caíam no fallback de custo → zero delta de mercado). `[EVOL v1]`.
44. ✅ Gráfico "Consolidação de aportes" na página Posições (`[FLUXO v1]`): barras agrupadas
      lado a lado (Compras verde / Vendas vermelho) acima da lista de posições, mostrando
      o fluxo de capital mês a mês. `fluxoMensalAportes(usuarioId)` em `js/data.js` agrega
      COMPRA+APORTE como entradas e VENDA+RESGATE como saídas. `dadosChartJsFluxo` e suporte
      a `isGrouped: true` em `inicializarCharts` adicionados em `js/graficos.js`. Botão "?"
      abre gaveta com explicação detalhada do que está e não está no gráfico. Roteador
      `/posicoes` corrigido para chamar `inicializarCharts()` após montar o HTML (mesma
      correção que já existia em `/dashboard` e `/proventos`).
45. ✅ Bloco 5 — `js/market.js` extraído do IIFE (`feat-refatoracao`). Contém todo o
      market data: brapi.dev (B3), Binance (cripto), BCB SGS (USDBRL), bolsai (indicadores),
      CDI, IBOV, IFIX, histórico mensal, cache de cotações/rankings, `gerarChunks`,
      `_agregarMensalDescendente`, `_fetchChunksB3`. `buscarAtivoPorTicker` movida para
      `js/data.js` (global) e `hojeISO` para `js/utils.js` (global), pois são chamadas por
      market.js. `_ibovMapaCache`/`_ifixMapaCache` removidas do IIFE — agora são globals
      em `market.js` (o IIFE lia os valores null locais em vez dos reais). `atualizarCotacaoConversao`
      mantida no IIFE (acessa DOM). `index.html` caiu de ~9 600 para ~8 000 linhas.
46. ✅ Bloco 6 — `js/engine.js` extraído do IIFE (`feat-refatoracao`). Contém o engine de
      rentabilidade mensal (Modified Dietz): `_ultimoDiaDoMes`, `patrimonioNaData`,
      `proventosNoMes`, `aportesLiquidosNoMes`, `rentabilidadeCarteiraMes`, `obterMTD`,
      `patrimonioMercadoAtual`, `fecharMesAnteriorSeNecessario`, `completarCotacoesFechamentoCripto`,
      `completarUsdBrlFechamento`, `popularCotacoesFechamentoRetroativo`. Cache de sessão
      `_mtdCache` declarado como global em engine.js. `atualizarHeatmapDOM`, `heatmapCelulasHTML`
      e `secaoRentabilidadeHTML` mantidos no IIFE (geram HTML / tocam DOM). `index.html`
      caiu de ~8 000 para ~7 400 linhas.
47. ✅ Menu mobile redesenhado (`[MOBILE v2]`): gaveta lateral direita (slide da direita,
      `translateX`) em vez de tela inteira de cima (`translateY`). Largura `min(300px, 85vw)`,
      fonte `--text-md`, `overflow-y: auto`. Overlay dedicado `#menu-mobile-overlay` com fade;
      toque fora fecha o menu. `APP_VERSAO` 1.6.0.
48. ✅ Bug corrigido — sombra da gaveta travada no mobile: lógica de fechamento de drawer
      checava `nextElementSibling` primeiro para encontrar o overlay, mas no dashboard o
      `drawer-transacao` tem um `drawer-overlay` como `nextSibling` (pertencente ao
      `drawer-info-resultado-custo`). Overlay errado era limpo; overlay real permanecia
      bloqueando a tela. Corrigido invertendo prioridade: `previousElementSibling` primeiro
      (onde todos os overlays ficam posicionados no HTML do app).
49. ✅ Bug corrigido — data mal formatada em "Objetivos concluídos": `concluidoEm` vindo do
      Supabase chega como ISO datetime completo (`2026-10-11T00:00:00+00:00`); `formatDataBR`
      (em `js/utils.js`) adicionou `.substring(0, 10)` para truncar ao `YYYY-MM-DD` antes de
      formatar.
50. ✅ PWA instalável (`[PWA v1]`): `manifest.json` (nome, ícones, `display: "standalone"`,
      `start_url: "."`), `service-worker.js` (cache-first, `REDE_DIRETA` para APIs externas),
      ícones `icons/icon-192.png` e `icons/icon-512.png` (logo centralizada no fundo `#201c1a`).
      Para novo deploy: incrementar `var CACHE` no SW e `APP_VERSAO` juntos.
      Banner de atualização (`[PWA v2]`, modelo KoinFinance): banner fixo full-width na
      base da tela — `border-top: 2px solid --color-primary`, "Nova versão disponível" +
      "Atualize para ter as últimas melhorias." + botões "Atualizar" (primary) e "✕" (fechar).
      HTML estático (`#pwa-banner-atualizacao[hidden]`) — sem criação dinâmica. Trigger via
      `reg.addEventListener('updatefound', ...)` + `novoSW.state === 'activated'` (não
      `postMessage`). Substituiu toast auto-oculto e dialog modal anteriores.
      `APP_VERSAO` 1.7.1, `CACHE = findash-v1.7.1`. (bumped para 2.0.0 junto com itens 53–56 abaixo)
51. ✅ Sincronização bidirecional Supabase (`[SUP v1.1]`) — `APP_VERSAO` 1.6.0.
      `carregarBancoSupabase` / `_sincronizarBancoSupabase`: (1) busca IDs na nuvem; (2) detecta
      itens criados offline (local sem ID na nuvem) e faz upload; (3) chama `_baixarBancoSupabase`
      que mescla nuvem→local. `_baixarBancoSupabase` conta `novosItens` e retorna `true` só
      quando algo mudou (evita re-render desnecessário). Fonte da verdade: Supabase; local =
      cache de leitura rápida.
52. ✅ Sincronização a cada abertura do app (`[SUP v2]`) — `APP_VERSAO` 1.7.0.
      **Problema raiz**: `carregarBancoSupabase` só era chamado no handler do formulário de login,
      nunca ao reabrir o PWA/browser com sessão existente. Uma tentativa anterior via
      `_bootAuthPronto` / `onAuthStateChange` falhou porque o Supabase v2 pode disparar
      `onAuthStateChange` com `sessao = null` como PRIMEIRO evento em contexto PWA/mobile
      (token sendo verificado em background), fazendo `_usuarioSupabase = null` e bloqueando o sync.
      **Fix (padrão KoinFinance)**: no boot, após `renderCurrentRoute()`, chama
      `supabaseClient.auth.getUser()` diretamente (chamada HTTP à API, não listener de evento) →
      se autenticado, localiza usuário local por e-mail, chama `carregarBancoSupabase(localUser.id)`
      → se `resultado === true`, re-renderiza. Sem rede: silencioso, app roda offline do cache.
      Lançamentos feitos em outro dispositivo aparecem ao abrir o app, sem necessidade de logout/login.
53. ✅ Proventos — filtro por classe de ativo (`[PROV v4]`): segundo `<select>` ao lado do filtro de
      ativo existente. Estado `_filtroProventoClasse = 'todas'` reseta ao sair de `/proventos` junto
      com `_filtroProvento`. Classes disponíveis derivadas dos ativos com proventos registrados, ordenadas
      via `CLASSES[c]`. Filtros combinados em AND. YoC respeita hierarquia: ativo específico → classe →
      padrão (ACAO+FII+ETF). Listener unificado para ambos os selects (`select-filtro-provento` e
      `select-filtro-provento-classe`).
54. ✅ Proventos — donut "Por classe de ativo" nos cards de resumo (`[PROV v4]`): quarto card na
      `summary-grid` entre "Pagamentos registrados" e "Maior provento individual". Reutiliza
      `montarGraficoAlocacao()` com 80×80px CSS; legenda compacta em `--text-xs` ao lado.
      Dados computados de `provs` (respeita filtros ativos); card omitido quando não há proventos.
55. ✅ Análise — aba Saúde ajustada (`[ANAL v2]`): limiar de posição negativa reduzido de 20% para
      **15%** (qualquer classe). Diversificação por classe em vez de RV total: ACAO/FII/CRIPTO alertam
      se < 3 ativos, BDR/ETF se < 2 ativos — alerta nomeia a classe. Estado `MIN_DIVERSIF` hardcoded
      em `calcularAnalise`.
56. ✅ Análise — nova aba Exportar + `gerarRelatorioPDF(user)`: abre janela com relatório print-ready
      (capa escura `#201c1a`, seções em branco). Capa contém portfólio, usuário, e-mail, data.
      Seções: Desempenho vs benchmarks, Consistência, Concentração, Renda Passiva, Saúde.
      Botão fixo "Imprimir / Salvar PDF" some no `@media print`. Sem dependências CDN adicionais.
      `APP_VERSAO` 2.0.0, `CACHE = findash-v2.0.0`.
57. ✅ Posições — colunas enriquecidas (`[SMART v1]`) — `APP_VERSAO` 2.1.0. Inspirado no Smartfolio
      (Meus Dividendos). Novas colunas para BOLSA (Ação/FII/BDR/ETF):
      **P.M.D** (Preço Médio Descontado = `(Investido − Proventos) ÷ Qtd`) mostra o custo efetivo
      após descontar dividendos recebidos por cota;
      **R.D.%** (Retorno Total com Dividendos = `(Saldo − Investido + Proventos) ÷ Investido`)
      complementa o Rent.% de preço com o impacto dos proventos;
      **Lucro Real R$** = `(Saldo − Investido) + Proventos` — resultado absoluto em R$ incluindo
      dividendos (para CRIPTO: só variação de preço, sem proventos).
      Cabeçalhos renomeados para versões compactas: Quantidade→Qtd, Preço médio→P.M., Preço atual→Preço,
      Rentabilidade→Rent.%, Total investido→Investido, Saldo atual→Saldo, % da carteira→% Cart.
      Todos os cabeçalhos recebem ícone `ⓘ` com tooltip explicativo (`.th-info`).
      P.M.D e R.D.% omitidos em CRIPTO (sem dividendos); Lucro Real presente em todos os grupos.
      `CACHE = findash-v2.1.0`.
58. ✅ Rotação de chaves brapi.dev (`[BRAPI-KEY v1]`) — `APP_VERSAO` 2.2.0. `getBrapiToken()`
      em `js/constantes.js` alterna entre `BRAPI_TOKEN` e `BRAPI_TOKEN_2` a cada janela de 6h
      (`Math.floor(Date.now() / 6h) % 2`), coincidindo com o TTL do cache de cotações.
      Dobra a quota mensal efetiva de 1.000 para ~2.000 req/mês sem alterar a lógica de cache
      ou de fila (`brapiFetch`). Todas as 5 chamadas à brapi em `js/market.js` usam
      `getBrapiToken()` em vez do token fixo. Ambas as chaves hardcoded em `constantes.js`
      (uso pessoal; nunca versionar/publicar). `CACHE = findash-v2.2.0`.

## Preferências de trabalho

- Comunicação e conteúdo de UI em português (pt-BR).
- Design "clean" de verdade — sem sombras pesadas, cantos muito arredondados,
  fontes grandes ou cards genéricos "de IA". Antes de entregar mudança visual,
  verificar se foge desses clichês.
- Mudanças de UI devem ser verificadas no navegador (abrir o arquivo), não só
  lidas no código.
- Este arquivo (`AGENTS.md`) deve refletir o estado real dos arquivos do projeto,
  inclusive o que ainda não foi commitado. Ao fechar um bloco do roadmap ou
  concluir uma etapa de migração, atualizar `AGENTS.md` e `docs/migracao.md`
  **antes** de o usuário commitar — o commit deve incluir a documentação atualizada.
- Ao usar a skill `dataviz` do ambiente, manter consistência com a paleta e
  os princípios acima.
