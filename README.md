# Resta Um — Pendrives

Solitário lógico num único ficheiro HTML (`resta-um.html`), com tema de hub USB e pendrives, sem dependências externas nem passo de compilação[cite: 1].

## Como jogar

1. Abra o `resta-um.html` num navegador moderno e clique em **Conectar e jogar**[cite: 1].
2. Selecione um pendrive (por exemplo, `D3`) e clique numa porta destacada a duas casas na horizontal ou na vertical[cite: 1].
3. O pendrive intermédio é ejetado do hub[cite: 1].
4. O objetivo é terminar com **1 pendrive** — de preferência na porta central (`D4`)[cite: 1].

## Funcionalidades

* **Dois tabuleiros:** *Cruz clássica* (33 portas) e *Cruz europeia* (37 portas), ambos com o centro vazio no início[cite: 1].
* **Histórico e navegação temporal:** desfazer e refazer ilimitados, além de uma lista de jogadas clicável para regressar a qualquer estado[cite: 1].
* **Dicas com solver:** pesquisa em profundidade com memorização e limite de tempo (350 ms) para sugerir um salto válido ou avisar quando não há solução[cite: 1].
* **Áudio sintetizado via Web Audio API:** efeitos sonoros (seleção, salto, ejeção, erro, vitória/derrota) e música *chiptune* em Lá menor (108 BPM) em ciclo, sem ficheiros externos[cite: 1].
* **Persistência local:** recorde por tabuleiro, tabuleiro escolhido e estados de som/música guardados em `localStorage`[cite: 1].
* **Acessibilidade e movimento reduzido:** suporte a `prefers-reduced-motion`, navegação por teclado, `aria-live` para mensagens e `<noscript>`[cite: 1].

## Atalhos de teclado

| Tecla | Ação |
| :--- | :--- |
| `Z` / `Ctrl+Z` / `Cmd+Z` | Desfazer jogada |
| `Y` / `Ctrl+Y` / `Cmd+Y` / `Ctrl+Shift+Z` | Refazer jogada |
| `H` | Mostrar dica |
| `R` | Reiniciar (pede confirmação a meio da partida) |
| `M` | Alternar música |
| `S` | Alternar efeitos sonoros |
| `Esc` | Cancelar seleção / fechar janela final |[cite: 1]

## Estrutura técnica

* **HTML + SVG:** estrutura da interface e símbolo reutilizável `#pen` para os pendrives[cite: 1].
* **CSS:** variáveis para o tema escuro, grelha responsiva com `clamp()`, animações de salto/ejeção e estados de foco[cite: 1].
* **JavaScript (IIFE em `strict mode`):**
  * Estado do tabuleiro (`7×7` com `INVALID`, `EMPTY` e IDs de pendrives)[cite: 1].
  * Motor de movimentos, desfazer/refazer e `goTo(k)`[cite: 1].
  * Módulo `Snd` para síntese de áudio e pausa automática em `visibilitychange`[cite: 1].
  * Gancho de depuração/testes em `window.__restaUm` (`grid`, `hist`, `movesFor`, `allMoves`, `solve`, `undo`, `redo`, `goTo`, `onPeg`, `onPort`, `pegs`, `aliveCount`)[cite: 1].

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📄 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.
