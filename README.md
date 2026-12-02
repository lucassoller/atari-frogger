# Frogger em C

Implementação do clássico jogo de arcade **Frogger** em modo texto (console), desenvolvida em linguagem **C** para a disciplina de **Algoritmos e Programação (INF01202)** da **UFRGS**.

## Sobre o Projeto

O objetivo do jogo é atravessar os sapos de um lado ao outro da tela desviando de diferentes tipos de veículos (Esporte, Sedan e Ônibus) que trafegam em quatro pistas com direções e velocidades variadas.

### Funcionalidades

- **Sistema de Fases:**
  - **Fase 1:** 6 sapos disponíveis (cor verde) para atravessar as pistas.
  - **Fase 2:** Desbloqueada ao salvar todos os sapos da primeira fase, aumentando o desafio com 8 sapos (cor magenta).
- **Persistência de Dados (Save/Load):** Permite pausar e salvar o estado completo da partida atual em um arquivo binário (`<nome_do_jogador>.bin`) para retomar posteriormente.
- **Sistema de Pontuação e Ranking:** Calcula a pontuação com base na quantidade de sapos salvos (`50 pontos` por sapo) e no tempo restante em relação ao tempo limite (`80 segundos`), armazenando os 10 melhores jogadores no arquivo `FROGGERJog.txt`.
- **Gráficos e Animações no Console:** Interface colorida utilizando caracteres ASCII, com animação de explosão em caso de colisão e painel lateral exibindo os sapos salvos e o cronômetro.

## Controles

| Tecla | Ação |
| :--- | :--- |
| **Setas Direcionais** (`↑` `↓` `←` `→`) | Movimenta o sapo pela tela |
| **Espaço** | Inicia o jogo e avança nas mensagens de alerta |
| **P** | Pausa a partida e salva o progresso atual em arquivo binário |
| **C** | Carrega uma partida salva anteriormente pelo nome do jogador |
| **R** | Exibe o ranking atual dos melhores jogadores |
| **ESC** | Encerra a partida atual e exibe a pontuação final |
| **J** | Reinicia o jogo na tela de *Game Over* |

## Estrutura do Projeto

- `main.c`: Loop principal do jogo, lógica de movimentação, detecção de colisão, renderização no console e controle de fases/ranking.
- `arquivos.c` / `arquivos.h`: Funções de manipulação de arquivos binários (salvar/carregar estado da partida) e arquivos de texto (leitura e gravação do ranking).
- `utilities.h`: Constantes de configuração (dimensões da tela, velocidades, pontuação, teclas) e definições das `structs` e `enums`.
- `frogger.cbp`: Arquivo de projeto do **Code::Blocks**.
- `FROGGERJog.txt`: Arquivo de texto gerado para persistência do ranking de jogadores.
- `arquivos-conio2/`: Pasta contendo os arquivos necessários e o tutorial de configuração da biblioteca `conio2`.
- `bin/Debug/`: Diretório onde o arquivo executável (`frogger.exe`) é gerado.

## Pré-requisitos e Como Executar

Este projeto foi desenvolvido exclusivamente para **Windows**, pois utiliza as bibliotecas nativas `<windows.h>` e `<conio2.h>`.

### 1. Executando Diretamente
Caso queira apenas jogar sem compilar o código-fonte, execute o arquivo já compilado localizado em:
```text
bin/Debug/frogger.exe
```

### 2. Compilando pelo Code::Blocks
1. Instale o **Code::Blocks** com o compilador **MinGW** (preferencialmente a versão 32-bit para compatibilidade direta com a biblioteca).
2. Siga o tutorial e utilize os arquivos disponíveis na pasta **`arquivos-conio2`** para configurar a biblioteca `conio2.h` no seu compilador (incluindo a flag `-lconio` nas configurações de *Linker* do Code::Blocks).
3. Abra o arquivo `frogger.cbp` no Code::Blocks.
4. Pressione **F9** (ou **Build > Build and Run**) para compilar e iniciar o jogo.

## Autores

- **Lucas Soller da Silva**
- **João Paulo**



https://github.com/user-attachments/assets/1ea1a313-3da3-464f-9345-b23306ae1090



