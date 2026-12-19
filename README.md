# RESTA_UM — Solitário de Pendrives

Um jogo de estratégia inspirado no clássico **Resta Um**, com uma temática tecnológica: em vez de peças tradicionais, o jogador movimenta pendrives por um hub USB.

O objetivo é eliminar os pendrives por meio de saltos até restar apenas um no tabuleiro.

## 🎮 Como jogar

1. Selecione um pendrive clicando ou tocando nele.
2. As portas disponíveis para movimento serão destacadas.
3. Selecione uma porta destacada para realizar o salto.
4. O pendrive pulado será ejetado do hub.
5. Continue realizando movimentos até não haver mais saltos possíveis.

**Objetivo:** terminar com apenas um pendrive, preferencialmente na porta central.

## ✨ Funcionalidades

- Dois formatos de tabuleiro:
  - Cruz clássica (33 portas).
  - Cruz europeia (37 portas).
- Movimentos horizontais e verticais.
- Animações para os saltos e ejeção dos pendrives.
- Sistema de desfazer e refazer jogadas ilimitadamente.
- Histórico completo de movimentos, com possibilidade de retornar a qualquer posição.
- Sistema de dicas que procura caminhos para alcançar a vitória.
- Contagem de pendrives restantes e jogadas.
- Registro de melhor resultado para cada tabuleiro.
- Efeitos sonoros e música eletrônica sintetizados.
- Opções para ativar e desativar áudio.
- Interface responsiva para computadores e dispositivos móveis.
- Suporte à navegação por teclado.

## 🕹️ Controles

| Tecla | Ação |
|---|---|
| `Z` | Desfazer jogada |
| `Y` | Refazer jogada |
| `H` | Solicitar uma dica |
| `R` | Reiniciar partida |
| `M` | Ativar/desativar música |
| `S` | Ativar/desativar efeitos sonoros |
| `Esc` | Cancelar seleção ou fechar tela final |
| `Ctrl + Z` | Desfazer |
| `Ctrl + Y` | Refazer |
| `Ctrl + Shift + Z` | Refazer |

Também é possível jogar utilizando o mouse ou a tela sensível ao toque.

## 🧩 Regras

- Um pendrive só pode saltar sobre outro pendrive.
- O salto deve acontecer em linha reta, horizontal ou vertical.
- O destino precisa ser uma porta vazia.
- O movimento deve avançar exatamente duas posições.
- Não são permitidos movimentos diagonais.
- O pendrive que foi pulado é removido do tabuleiro.
- A partida termina quando não existem mais movimentos possíveis.

## 💡 Sistema de dicas

O botão **Dica** utiliza uma busca em profundidade com memória para tentar encontrar uma sequência de movimentos que termine com apenas um pendrive.

- Se encontrar uma solução, destaca o próximo movimento.
- Se comprovar que não existe solução a partir da posição atual, informa o jogador.
- Se a busca ultrapassar o limite de tempo, apresenta uma sugestão sem garantia de vitória.

## 🏆 Classificação

Ao terminar a partida, o jogo apresenta uma classificação de acordo com a quantidade de pendrives restantes:

| Resultado | Classificação |
|---|---|
| 1 no centro | Root supremo |
| 1 em qualquer posição | Sysadmin |
| 2 | Dev sênior |
| 3 a 4 | Dev pleno |
| 5 a 7 | Estagiário |
| Mais de 7 | Hora de formatar o HD e tentar de novo |

O jogo também registra o melhor resultado alcançado em cada modalidade.

## 🔊 Áudio

O jogo possui efeitos sonoros e música no estilo chiptune.

Todo o áudio é gerado diretamente pelo navegador utilizando a API **Web Audio**, sem precisar carregar arquivos de áudio externos.

As configurações de som e música são armazenadas localmente.

## 🛠️ Tecnologias utilizadas

- **HTML5:** estrutura da aplicação.
- **CSS3:** interface, layout responsivo, animações e efeitos visuais.
- **JavaScript:** lógica do jogo, movimentação, histórico e sistema de dicas.
- **Web Audio API:** geração de música e efeitos sonoros.
- **LocalStorage:** armazenamento de configurações e recordes.

## 🚀 Como executar

O jogo não precisa de instalação de dependências ou ferramentas adicionais.

### Opção 1 — Abrir diretamente

1. Baixe ou clone o projeto.
2. Localize o arquivo `index.html`.
3. Abra o arquivo em um navegador moderno.
4. Clique em **Conectar e jogar**.

### Opção 2 — Utilizar servidor local

Caso prefira executar por um servidor local, utilize Python:

```bash
python -m http.server 8000
```

Depois, acesse:

```text
http://localhost:8000
```

## 📁 Estrutura do projeto

```text
resta-um/
└── index.html
```

Toda a aplicação está concentrada em um único arquivo HTML, incluindo estilos CSS, estrutura da interface e código JavaScript.

## 💾 Dados salvos

O jogo utiliza o `localStorage` do navegador para guardar:

- Melhor resultado no tabuleiro clássico.
- Melhor resultado no tabuleiro europeu.
- Tipo de tabuleiro selecionado.
- Preferência de efeitos sonoros.
- Preferência de música.

Os dados permanecem disponíveis no mesmo navegador enquanto o armazenamento local não for apagado.

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📄 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.

---

**RESTA_UM** — conecte, salte, ejete e deixe apenas um!
