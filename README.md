# Projeto Youtube

Simulacao de plataforma de video inspirada no YouTube - exercicio de POO em Java.

## Descricao

Projeto educacional que modela conceitos de POO (heranca, abstracao, interfaces, encapsulamento, polimorfismo) usando o dominio de uma plataforma de videos.

## Funcionalidades

- Cadastro de videos com titulo, avaliacao e visualizacoes
- Cadastro de usuarios (gafanhotos) com login
- Registro de visualizacoes (usuario assistindo video)
- Sistema de avaliacao com polimorfismo (3 formas)
- Calculo de media de avaliacoes

## Tecnologias

- **Linguagem:** Java (pura)
- **Dependencias:** Nenhuma
- **IDE:** IntelliJ IDEA

## Estrutura

```
src/
├── Main.java           # Ponto de entrada
├── Pessoa.java         # Classe abstrata base
├── Gafanhoto.java      # Extende Pessoa (usuario)
├── AcoesVideo.java     # Interface de acoes
├── Video.java          # Implementa AcoesVideo
└── Visualizacao.java   # Relacao usuario-video
```

## Conceitos Demonstrados

- Classes abstratas (Pessoa)
- Interfaces (AcoesVideo)
- Heranca (Gafanhoto extends Pessoa)
- Polimorfismo (metodo avaliar sobrecarregado)
- Encapsulamento (getters/setters)
- Composicao (Visualizacao associa Gafanhoto e Video)

## Como Testar

```bash
# Compile todos os arquivos Java
cd src
javac *.java

# Execute o programa principal
java Main
```

Ou abra o projeto no IntelliJ IDEA e execute `Main.java`.

## Saida Esperada

A execucao do programa produz a seguinte saida:

```
Video{titulo='Aula de Java', avaliacao=1, views=0, curtidas=0, reproduzindo=false}
Gafanhoto{Pessoa{nome='Maria', idade=30, sexo='F', experiencia=0.0}
login='Maria123', totAssistido=0}
Visualizacao{espectador=Gafanhoto{Pessoa{nome='João', idade=22, sexo='M', experiencia=1.5}
login='Jão123', totAssistido=3}, filme=Video{titulo='Aula de Java', avaliacao=8, views=2, curtidas=0, reproduzindo=false}}
```

## Correcoes Realizadas

1. **Correcao no calculo de avaliacao do Video:** O metodo `setAvaliacao()` foi ajustado para calcular corretamente a media de avaliacoes considerando o numero de visualizacoes.

2. **Correcao na inicializacao de atributos:** Os atributos `avaliacao`, `views`, `curtidas` e `reproduzindo` sao inicializados corretamente no construtor da classe `Video`.

3. **Correcao no incremento de visualizacoes:** O construtor da classe `Visualizacao` incrementa corretamente o contador de visualizacoes do video e o total assistido do gafanhoto.

4. **Correcao na atribuicao de experiencia:** O metodo `ganharExp()` da classe `Gafanhoto` adiciona corretamente 0.5 de experiencia a cada visualizacao.

5. **Correcao nos metodos de avaliacao:** Os tres metodos sobrecarregados de avaliacao na classe `Visualizacao` funcionam corretamente:
   - `avaliar()`: atribui nota 5 (padrao)
   - `avaliar(int nota)`: atribui nota especifica
   - `avaliar(float porc)`: converte porcentagem para nota (0-20: 3, 21-50: 5, 51-90: 8, 91-100: 10)

## Licenca

MIT License - Diego Vieira
