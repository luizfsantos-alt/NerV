# Roadmap

Ideias para versões futuras do NerV. Cada item diz o que é, por que existe e
em que pé está. Quando um item sair, ele fica aqui riscado, com a versão.

**Status:** `ideia` → `planejada` → `em andamento` → `feita (x.y.z)`

---

## 1. Trocar exercício na hora (aparelho ocupado)

**Status:** `ideia`

### O que é

Durante o treino, qualquer exercício pode ser trocado por uma alternativa:
outro aparelho, peso livre, polia ou peso do corpo. Exemplo: o crucifixo na
máquina (voador) está ocupado, e você troca por crucifixo com halteres ali
mesmo, sem sair da sessão nem editar a ficha.

### Por quê

Academia cheia é a regra, não a exceção. Hoje, com o aparelho ocupado, você
espera, pula o exercício ou faz outro sem registrar. Nos três casos o
histórico fica errado ou incompleto.

### Pontos de arquitetura

O que existe hoje e pesa na decisão:

- **O exercício é só um nome.** Na ficha, cada exercício guarda nome, séries,
  reps, carga e intervalo (`js/state.js`). Não há catálogo, categoria nem id
  de exercício.
- **O histórico é ligado pelo nome.** Última vez, recorde e carga sugerida
  (`js/progress.js`) comparam nomes normalizados. Por isso a troca precisa
  decidir sob qual nome as séries são gravadas.

Proposta inicial, para discutir:

1. **A troca vale para a sessão, não para a ficha.** A ficha continua com o
   voador; só o treino de hoje registra o substituto. Ao final, o app pode
   perguntar se você quer deixar a troca fixa na ficha.
2. **O substituto tem histórico próprio.** As séries são gravadas com o nome
   do exercício feito de verdade. Carga de halter não se compara com carga de
   máquina, então misturar os dois estragaria a sugestão de carga e os
   recordes. A sessão guarda também de qual exercício ele veio (campo novo,
   por exemplo `substitui: 'Crucifixo na máquina (voador)'`), para o
   histórico mostrar a troca.
3. **De onde vêm as alternativas.** Três caminhos, do mais simples ao mais
   completo:
   - **a)** digitar o nome do substituto na hora (o app lembra os que você já
     usou para aquele exercício);
   - **b)** a ficha guarda alternativas por exercício (campo opcional
     `alternativas: [...]`), preenchidas por você ou pelos modelos;
   - **c)** um catálogo embutido, com cada exercício marcado por grupo
     muscular e equipamento (máquina, peso livre, polia, peso do corpo), que
     sugere trocas do mesmo grupo. É o mais útil, mas é o que mais dá
     trabalho de manter, e precisa caber offline.

   Começar por **a + b** resolve o caso da academia cheia sem catálogo; **c**
   pode vir depois sem quebrar nada.
4. **Séries, reps e descanso** do substituto herdam os do original, editáveis.
5. **Compatibilidade.** Os campos novos são opcionais: `migrate()` aceita
   dados antigos sem eles, e backups antigos continuam importando.

### Perguntas em aberto

- Trocar no meio do exercício (já fez 2 séries no voador) divide as séries
  entre os dois, ou só vale antes da primeira série?
- O substituto entra na mesma posição do treino, ou vai para o fim e o
  original fica pendente, caso o aparelho libere?
- Os modelos ABCD e FériaZ já devem vir com alternativas sugeridas?
