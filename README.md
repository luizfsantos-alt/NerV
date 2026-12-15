# NerV — Neural Engine Routine

Diário de treino e cardio para levar para a academia. PWA instalável,
**funciona 100% offline**, sem back-end, sem conta, sem telemetria e sem
nenhuma dependência externa em tempo de execução.

<p align="center">
  <img src="assets/icon-192-v7.png" alt="NerV" width="96" height="96">
</p>

O cenário que dita todas as decisões deste repositório é concreto: uma academia
no subsolo, sem sinal, com o celular na mão entre uma série e outra. Nada pode
depender da rede, nada pode exigir digitação a mais e nada pode sumir.

---

## Índice

- [Começando](#começando)
- [O que o app faz](#o-que-o-app-faz)
- [Como o app se atualiza](#como-o-app-se-atualiza)
- [Seus dados](#seus-dados)
- [Importar fichas](#importar-fichas)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Decisões de projeto](#decisões-de-projeto)
- [Publicar](#publicar)
- [Checklist de release](#checklist-de-release)
- [Solução de problemas](#solução-de-problemas)
- [Suporte de navegadores](#suporte-de-navegadores)
- [Privacidade](#privacidade)

Ideias para o futuro ficam no [ROADMAP.md](ROADMAP.md).

---

## Começando

Não há build step: os arquivos **são** o app. Mas ele precisa ser servido por
HTTP — abrir `index.html` com duplo clique (`file://`) não funciona, porque
módulos ES e service workers exigem `https://` ou `localhost`.

```bash
git clone https://github.com/luizfsantos-alt/nerv.git
cd nerv
python3 -m http.server 8000
# abra http://localhost:8000
```

Qualquer servidor estático serve: `npx serve`, `php -S localhost:8000`, nginx.

**Instalar no celular:** abra a URL publicada no Chrome (Android) ou Safari
(iOS) e use "Adicionar à tela de início". No Android o próprio app oferece o
banner "INSTALAR". Instalado, ele abre em tela cheia, sem barra de navegador, e
funciona no modo avião.

---

## O que o app faz

**Fichas → Treinos → Execução.** Uma ficha agrupa treinos (A, B, C); cada
treino tem seus exercícios com séries, faixa de reps, carga e intervalo.

**Ficha ABCD pronta.** Na primeira abertura o app já vem com a divisão ABCD
completa — A peito/tríceps, B costas/bíceps, C pernas/panturrilha, D
ombros/abdômen, 25 exercícios com séries, reps e descanso definidos. A carga
vai zerada de propósito: é o que você registra treinando, e a partir da segunda
sessão o app sugere sozinho. Quem já usa o app pode criá-la de novo em
**Nova Ficha → Começar com → Modelo ABCD**.

**Execução.** Cronômetro da sessão, termômetro de volume, uma linha por série
com carga e reps, e uma célula para fechar a série: tocar divide a célula em
duas, e uma faísca desce até a próxima série, que fica acesa pulsando.

- **Descanso** só começa quando você pede, no botão do card: fechar a série
  não dispara nada. Ele aparece numa barra fixa no rodapé, visível de qualquer
  ponto da tela, com um eletro correndo no ritmo do coração, `+30s` e `PULAR`.
  O eletro mostra a condição, como em Resident Evil: **ESTÁVEL** (verde) com
  folga, **ATENÇÃO** (âmbar) nos últimos 10 s e **PERIGO** (vermelho) ao estourar.
  Estourou o tempo, um único som (lub-dub, o único som do app), a barra conta o atraso para cima e
  as veias crescem das bordas da tela, pulsando cada vez mais rápido. Depois
  disso a cobrança é **só vibração**, para não brigar com a música de quem
  treina.
- **Reps em branco assumem o alvo da ficha** ao fechar a série. Ninguém quer
  digitar duas vezes o que já está escrito.
- **A tela não apaga** durante o treino (Wake Lock, onde o navegador suporta).
- **Exercício concluído encista**: o card contrai numa fenda, a fenda brilha em
  vermelho e sela numa cápsula com o nome, as séries fechadas e o volume. Toque na
  cápsula para reabrir; o botão `ENCISTAR` guarda de novo.
- **Sair com séries não salvas pede confirmação**, inclusive pelo botão físico
  de voltar do Android.

**Carga sugerida.** Toda série começa com a **maior carga que você já fez
naquele exercício**, e nunca mais do que ela. Sem histórico, vale a carga
escrita na ficha. O card mostra o que você fez da última vez, para referência;
subir a carga é decisão sua, e a Mutação registra quando você sobe.

**Recordes de verdade.** Ao concluir, a célula se divide na tela (`+1`). Só
quando você bate um recorde real, comparado com o histórico **anterior** à
sessão, vem a **Mutação**: a tela esquenta até o branco e as conquistas entram
uma a uma, cada uma com um toque de vibração, sem som. Contam como recorde:

- no treino, carga absoluta ou 1RM estimado (fórmula de Epley) por exercício;
- no cardio, o **melhor pace** (só corridas de 1 km ou mais) e a **maior
  distância** numa corrida.

A primeira sessão de cada coisa não é recorde: não há com o que comparar. Os
recordes de corrida aparecem na tela de Cardio e em Stats.

**Cardio com GPS.** Distância e pace por `watchPosition`, com descarte de
leituras ruins. Sem sinal ou na esteira, você informa a distância no fim e a
sessão fica marcada como manual.

**Stats.** Sessões, tempo total, volume, repetições, km, sequência de semanas,
atividade das últimas 8 semanas, treino favorito e ranking de recordes.

**Histórico.** Toda sessão gravada, com o que foi feito série a série.

---

## Como o app se atualiza

Esta é a parte que mais deu trabalho, então vale explicar em detalhe.

### A estratégia de cache

O service worker (`sw.js`) trata dois grupos de arquivos de formas diferentes:

| Grupo | Estratégia | Por quê |
|---|---|---|
| `index.html`, `.js`, `.css`, `.webmanifest` | **network-first**, timeout de 2,5 s, queda para o cache | é o código do app: precisa poder mudar sem depender de um service worker novo |
| fontes, ícones, imagens | **cache-first** | são grandes, mudam junto com a versão e não vale gastar rede |

O timeout é o detalhe que faz isso funcionar na academia: se a rede não
responder em 2,5 s — offline, DNS travado, wifi que conecta mas não navega —
o cache assume e o app abre inteiro do mesmo jeito.

### Quando ele procura versão nova

- ao carregar;
- ao voltar do segundo plano (`visibilitychange`), no máximo a cada 15 min;
- ao reconectar (`online`);
- no botão `PROCURAR ATUALIZAÇÃO`, em Ajustes.

O registro usa `updateViaCache: 'none'`, então o próprio `sw.js` nunca vem do
cache HTTP.

Achou versão nova, aparece o aviso **"Nova versão disponível — toque para
atualizar"**. O toque aplica a troca na hora, sem precisar fechar o app. O
service worker novo nunca assume sozinho no meio de um treino.

### As três saídas de emergência

Se ainda assim o app ficar preso numa versão antiga, há três saídas — e
**nenhuma delas apaga suas fichas ou seu histórico**. Todas limpam só os
arquivos do programa (cache + service worker); os dados moram no
`localStorage`, que não é tocado.

1. **`FORÇAR ATUALIZAÇÃO`** — em Ajustes, no card "Atualização".
2. **`#/reset` no endereço** — abra `.../index.html#/reset`. Limpa tudo antes
   de qualquer módulo carregar. É a saída quando nem a tela de Ajustes abre.
3. **Painel de resgate automático** — se o app não terminar de subir em 6 s,
   ele aparece sozinho oferecendo a limpeza.

As saídas 2 e 3 vivem em script clássico dentro do `index.html`, de propósito:
como o shell é servido network-first, esse trecho é sempre o mais novo que o
aparelho conseguiu buscar, e funciona mesmo com todo o `js/` desatualizado.

### Diagnóstico

O card "Atualização" em Ajustes mostra **a versão do app e a do cache lado a
lado**:

```
app 2.2.0
cache nerv2-v2.2.0
```

Se os dois números divergirem, aparece um aviso em vermelho — é o sintoma exato
do cache preso, e a hora de usar `FORÇAR ATUALIZAÇÃO`.

---

## Seus dados

Tudo fica em `localStorage`, só no aparelho. Três chaves:

| Chave | Conteúdo |
|---|---|
| `nerv2_data_v1` | o estado atual (fichas, histórico de treino, histórico de cardio) |
| `nerv2_data_backup` | a última versão íntegra, promovida a cada gravação |
| `nerv2_fx` | preferência do botão SEDAR (desliga os efeitos de ambiente) |

Toda leitura valida o formato e cai para o backup se o principal estiver
corrompido, então uma gravação ruim nunca fica sendo a única cópia. Toda
gravação passa por uma migração de schema, então backups antigos continuam
abrindo.

### Backup

`Ajustes → EXPORTAR BACKUP` gera um `nerv-backup-AAAA-MM-DD.json`:

```json
{
  "app": "NERv2",
  "schema": 2,
  "exportedAt": "2026-09-05T12:00:00.000Z",
  "data": {
    "fichas": [],
    "workoutHistory": [],
    "cardioHistory": []
  }
}
```

`RESTAURAR BACKUP` oferece dois modos:

- **JUNTAR** — mantém o que já existe e só acrescenta o que falta (por `id`);
- **SUBSTITUIR TUDO** — apaga o que está no aparelho e usa apenas o backup.

> **Exporte de vez em quando.** Limpar os dados do navegador (o botão do
> sistema, não o do app) apaga o histórico e não tem volta.

---

## Importar fichas

Três caminhos, todos em `Nova Ficha` / `Importar Texto`.

Modelos prontos (planilha, CSV e texto) estão em [`modelos/`](modelos/) —
baixe, preencha e importe.

### Texto colado

Uma linha por exercício. O parser aceita formato livre ou com separadores:

```
Ficha: Hipertrofia
Treino A — Peito/Costas
Supino reto 4x8-12 60kg 90s
Remada curvada | 4 | 8-12 | 40 | 90
Crucifixo, 3, 12, 14, 60
Desenvolvimento 3x10
```

- linhas iniciadas por `Ficha`, `Plano`, `Programa` ou `Rotina` nomeiam a ficha;
- linhas como `Treino A:`, `Dia 2 — Pernas` ou `A - Peito` abrem um treino;
- o resto vira exercício. A checagem de exercício vem **antes** da de
  cabeçalho, então uma linha com `:` que também é exercício não vira treino.

Faltou algum campo, entram os padrões: 3 séries, 10 reps, 60 s de intervalo.

### CSV

Detecta o separador (`,`, `;` ou tab — o Excel em pt-BR exporta com `;`) e
respeita aspas. Colunas na ordem: nome, séries, reps, carga, intervalo.

### XLSX

Lê a primeira planilha do arquivo. O módulo do leitor só é carregado quando
você escolhe um arquivo, então não pesa na abertura do app.

---

## Estrutura do projeto

```
index.html              shell da aplicação + resgate de emergência
manifest.webmanifest    identidade do PWA (ícones, atalhos, standalone)
sw.js                   service worker: network-first no código, cache nos assets
css/
  styles.css            estilos, safe-area, animações, prefers-reduced-motion
  fonts.css             @font-face apontando para as fontes locais
js/
  app.js                entrada: rotas, ciclo de vida do PWA, atualização
  router.js             navegação por hash + History API
  state.js              persistência, migração de schema, backup
  progress.js           última sessão, recordes (carga, 1RM, pace, distância), sugestão
  timers.js             cronômetros por timestamp, descanso, Wake Lock
  fx.js                 coração (--beat), varredura, leitura, som do descanso, Mutação
  cells.js              células de série: imagens, pose por semente, divisão
  veins.js              veias que crescem quando o descanso estoura
  ui.js                 modais, toasts, ícones (substituem alert/confirm/prompt)
  importers.js          parsers de texto, CSV e planilha
  modelos.js            ficha ABCD pronta (semente e modelo do "Nova Ficha")
  xlsx-lite.js          leitor .xlsx próprio (~180 linhas, sem dependências)
  util.js               formatação, ids, 1RM, arredondamento para anilha
  screens/
    fichas.js           tela inicial: lista de fichas
    treinos.js          treinos de uma ficha
    workout.js          execução do treino
    cardio.js           corrida/caminhada com GPS
    historico.js        sessões gravadas
    stats.js            números, gráfico de 8 semanas, recordes
    ajustes.js          backup, atualização, zona de risco
assets/
  tex/                  texturas e células (WebP), geradas a partir de
                        docs/redesign/texturas/fontes por processar.py
  fonts/                Anybody e Martian Mono, variáveis, .woff2
  icon-*.png            ícones do PWA (a mitose)
docs/redesign/          maquete de referência, decisões e texturas
```

Cada tela é uma função `screenX(params, el)` que recebe o elemento raiz e o
preenche. O router monta o elemento e chama a função; não há framework.

---

## Decisões de projeto

**Nada vem da rede em tempo de execução.** As fontes são `.woff2` locais e o
leitor de planilha é próprio. Qualquer CDN no caminho crítico quebraria o app
justamente no subsolo onde ele mais precisa funcionar.

**Sem SheetJS.** Um `.xlsx` é um ZIP de XMLs e o navegador já descomprime via
`DecompressionStream`. `js/xlsx-lite.js` lê a primeira planilha em ~180 linhas,
contra ~900 KB da biblioteca — que, na única versão ainda publicada no npm,
carrega CVEs abertas.

**Cronômetros por timestamp.** `setInterval` como fonte da verdade atrasa
minutos quando o celular bloqueia. O tempo vem sempre de `Date.now()`; o
intervalo só redesenha.

**Navegação por hash, não por função.** Antes, trocar de tela era chamar uma
função que reescrevia o `<main>`: o botão físico de voltar do Android fechava o
app, e não dava para recarregar numa tela específica. Agora cada tela tem
endereço.

**Modais próprios, não `alert`/`confirm`/`prompt`.** Os nativos bloqueiam a
thread, são feios no PWA instalado e no iOS quebram a identidade visual.

**A carga sugerida é o seu recorde, e para ali.** A versão 2 sugeria a carga
da última sessão e somava um incremento sozinha (`+CARGA`). Na 3.2 a sugestão
voltou a ser o recorde do exercício como teto: o app não inventa progressão.

**Um coração só.** Um único `requestAnimationFrame` escreve `--beat` no
`<html>`, e tudo o que respira lê essa variável no CSS. O laço para quando o
app vai para segundo plano, quando você seda o organismo (`SEDAR`) ou quando
não há nada pulsando. Com `prefers-reduced-motion`, o ambiente para e o
feedback fica; nenhum estado depende só de cor ou de movimento.

**Texturas como imagem, não como filtro.** Grão, membrana e fibras são WebP
pequenos em repetição: um filtro SVG equivalente custaria processamento a cada
quadro.

---

## Publicar

Qualquer host estático. No GitHub Pages:

1. *Settings → Pages → Deploy from branch*, escolha a branch e a raiz (`/`);
2. o app fica em `https://<usuário>.github.io/<repo>/`.

Todos os caminhos do projeto são relativos (`./`), então ele funciona tanto na
raiz de um domínio quanto num subdiretório. O `scope` do service worker também
é `./`, o que mantém o cache confinado ao subdiretório do app.

---

## Checklist de release

Esquecer estes passos é o que já causou o app preso em versão antiga. Antes de
publicar uma mudança:

1. **Bumpe as duas versões**, sempre juntas:
   - `VERSION` em `js/app.js` (ex.: `'2.2.0'`);
   - `VERSION` em `sw.js` (ex.: `'nerv2-v2.2.0'`).

   O sufixo do cache tem que **terminar** com a versão do app — é assim que a
   tela de Ajustes detecta divergência.

2. **Arquivo novo em `js/` ou `assets/`?** Acrescente ao `PRECACHE` do `sw.js`,
   senão ele não fica disponível offline.

   **Ícone novo?** Troque também o **nome** dos arquivos (o sufixo `-v7` vira
   `-v8`) no manifesto, no `index.html` e no `sw.js`. O Android só atualiza o
   ícone do app instalado quando o endereço no manifesto muda; trocar só a
   imagem mantém o ícone antigo na tela inicial.

3. **Teste offline:** DevTools → Application → Service Workers → *Offline*, e
   recarregue. O app tem que abrir inteiro.

4. **Teste a atualização:** com o app aberto, publique, espere o aviso "Nova
   versão disponível" e toque nele.

---

## Solução de problemas

**O app não atualiza / continuo vendo a versão antiga.**
Ajustes → `FORÇAR ATUALIZAÇÃO`. Se a tela de Ajustes não abrir, use o endereço
`#/reset`. Nenhum dos dois apaga fichas ou histórico. Veja
[Como o app se atualiza](#como-o-app-se-atualiza).

**O app abre em branco.**
Espere 6 s: o painel de resgate aparece sozinho com o botão de limpeza.

**O cardio não mede distância.**
O GPS precisa de permissão de localização e de sinal — dentro de um prédio ele
não pega. Na esteira, use o campo manual no fim da sessão.

**A tela apaga durante o treino.**
Wake Lock não existe em todos os navegadores (notadamente Safari mais antigo).
Sem ele, aumente o tempo de bloqueio automático nos ajustes do sistema.

**Não aparece o banner de instalação.**
Só o Chrome/Edge no Android dispara `beforeinstallprompt`. No iOS, use
"Compartilhar → Adicionar à Tela de Início" no Safari.

**Perdi meus dados.**
Se você limpou os dados do site pelo navegador, só um backup exportado
recupera. Se foi uma gravação corrompida, o app já cai sozinho para
`nerv2_data_backup` na próxima abertura.

**"O navegador recusou a gravação".**
`localStorage` cheio ou modo privado. Exporte um backup e apague sessões
antigas, ou saia do modo privado.

---

## Suporte de navegadores

Chrome/Edge 103+, Safari 16.4+, Firefox 113+.

O piso vem do `DecompressionStream`, usado **só** na importação de `.xlsx` — o
resto do app funciona em navegadores mais antigos. Wake Lock, o banner de
instalação e a vibração dependem do navegador; ausentes, o app funciona sem
eles.

O layout é pensado para o celular na vertical, com `safe-area` respeitada em
aparelhos com notch. Em telas largas o conteúdo é limitado a 680 px.

---

## Privacidade

Não há servidor, conta, analytics ou requisição de rede em tempo de execução.
Os únicos dados que saem do aparelho são os que **você** exporta, para onde
você escolher. Nem os desenvolvedores nem terceiros veem seus treinos.
