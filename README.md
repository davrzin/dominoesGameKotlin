# Dominó — Jogo de dominó para desktop em Kotlin

Jogo de dominó para desktop, feito em Kotlin com JavaFX, onde você joga contra a máquina. O jogo tem níveis de dificuldade, animações, histórico de partidas e ranking geral salvo em banco local.

## O que tem no jogo

- Partida contra a IA, com 3 níveis de dificuldade (fácil, médio e difícil)
- Regras clássicas: 7 peças por jogador, compra do monte, bloqueio e desempate por soma
- Mesa com as peças jogadas, mão do jogador e HUD com o andamento da partida
- Histórico de partidas e ranking geral persistidos em SQLite
- Telas de início, jogo, fim de jogo, histórico e ranking, com CSS próprio

## Tecnologias

- Kotlin 2.2 (JVM 21)
- JavaFX 21 (controls e FXML)
- SQLite (ranking e histórico)
- Gradle

## Como rodar

```bash
./gradlew run
```

É preciso ter JDK 21 instalado. O jogo abre em tela cheia.

## Estrutura

```
src/main/kotlin/
├── app/         # ponto de entrada e orquestração das telas (Main.kt, DominoApp)
├── domain/      # regras do jogo (Jogo, Peca, Dificuldade)
├── ui/          # telas e renderização da mesa
├── ranking/     # modelo e repositório do ranking
└── services/    # animações, imagens e peças
```

A documentação de cada método está em [DOCUMENTACAO_METODOS.md](DOCUMENTACAO_METODOS.md).
