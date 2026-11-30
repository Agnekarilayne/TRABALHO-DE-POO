# Mini jogo 2D em Java

Trabalho em grupo da disciplina de Programação Orientada a Objetos: um mini jogo inspirado em Minecraft, feito com Java Swing, em que um avatar anda por uma grade e coloca blocos.

## O que o projeto faz

- Grade de 20 x 20 blocos em uma janela de 640 x 640
- Movimentação do avatar pelo teclado, sem sair dos limites da grade
- Colocação de diferentes tipos de bloco na posição do avatar

## Controles

| Tecla | Ação |
|---|---|
| Setas | Mover o avatar |
| 1 | Colocar grama |
| 2 | Colocar tijolo |
| 3 | Colocar flor |
| 4 | Colocar o bloco de fundo |
| Espaço | Voltar ao bloco de terra |

## Como executar

Com o JDK instalado, extraia `Trabalho_3-POO-main.zip` e rode:

```bash
cd Trabalho_3-POO-main/src
javac *.java
java JanelaPrincipal
```

## Estrutura

- `JanelaPrincipal.java`: janela, grade e comandos do teclado
- `MyPanel.java`: painel que desenha cada bloco
- `BlocoTipo.java`: identificadores dos tipos de bloco
