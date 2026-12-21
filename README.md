# Plataforma de vídeos em Java

Exercício de orientação a objetos que simula, em memória, a relação entre vídeos e espectadores. A execução é no console; não há player, upload, autenticação ou banco de dados.

## O que o exemplo demonstra

| Código | Aplica |
| --- | --- |
| [Pessoa](src/Pessoa.java) e [Gafanhoto](src/Gafanhoto.java) | Classe abstrata, herança e progresso do espectador. |
| [AcoesVideo](src/AcoesVideo.java) e [Video](src/Video.java) | Interface e alterações de estado para reproduzir, pausar e curtir, sem reproduzir mídia real. |
| [Visualizacao](src/Visualizacao.java) | Associação entre espectador e vídeo. Ao criar uma visualização, o programa incrementa os contadores e a experiência. |
| [Main](src/Main.java) | Dados fictícios e chamadas de avaliação por nota padrão, inteiro e percentual, via sobrecarga. |

## Como executar

Com um JDK, rode na raiz:

```bash
javac -encoding UTF-8 -d out src/*.java
java -cp out Main
```

Na saída final, o vídeo **Aula de Java** aparece com duas visualizações e avaliação 8 no cenário demonstrado. A avaliação atual usa divisão inteira e o total de visualizações como divisor; é uma regra didática, não uma média acumulada de avaliações.
