# MemoMath - Memorização Matemática

Aplicativo minimalista para treinar a memorização matemática em alta velocidade.

Inspirado na arquitetura e simplicidade do [AbsolutePitch](https://github.com/BielXYZ/AbsolutePitch).

## Modos e Mecânicas

- **Timer Proporcional ao Tamanho da Resposta**:
  - O tempo disponível é `1.5 segundo × número de dígitos da resposta`, com mínimo de 1.5 segundo.
  - Ex.: `144` → 4.5s, `14159` → 7.5s, `1307674368000` → 19.5s.
  - Nos treinos de primos e π, a revisão dura **0,5 segundo por dígito**, com mínimo de **5 segundos**. A contagem inclui os acertos e a próxima resposta correta. Nos demais módulos, a correção dura 5 segundos.
- **Números Primos (Em Ordem Sequencial)**:
  - O cronômetro mostra o primo atual seguido de uma seta, como em `2 ->`, `3 ->` e `5 ->`. Digite um primo por vez.
  - Ao errar ou esgotar o tempo, a tela de correção mostra a sequência desde o 2, com espaços entre os primos e quebras de linha conforme necessário. O próximo primo correto aparece em destaque logo abaixo.
  - Por exemplo, se você acertar até o 17, a revisão mostra `2 3 5 7 11 13 17` e destaca **19**. São 9 dígitos acertados e mais 2 do próximo primo, o que dá **5,5 segundos** de revisão. O 2 inicial é uma pista e fica fora da contagem.
  - Continua infinitamente até errar, registrando seu recorde de sequência.
- **Dígitos de Pi (Em Ordem Sequencial)**:
  - O cronômetro começa em `3,` e passa a mostrar o último bloco acertado, como em `3,14159`, `...26535` e `...89793`.
  - Digite os próximos **5 dígitos** em até **7,5 segundos** a cada rodada.
  - Ao errar ou esgotar o tempo, a tela de correção mostra todos os blocos acertados, como em `3,14159 26535 89793 23846`, e destaca o próximo bloco correto logo abaixo. A sequência ocupa a largura da tela e continua em novas linhas conforme necessário.
  - O `3,` inicial fica fora da contagem. Por exemplo, 20 dígitos acertados mais os 5 do próximo bloco dão 12,5 segundos de revisão.
  - Continua infinitamente até errar, registrando seu recorde de blocos.
  - Os dígitos são calculados com o algoritmo de Machin usando `BigInt` (precisão exata) e ficam em cache em memória, que é expandido sob demanda conforme a sequência avança.
- **Todos os Outros Módulos em Modo Aleatório**:
  - **Tabuada (1×1 até 12×12)**: Fases de cada número de 1 a 12 e Desafio Completo, com todas as multiplicações sorteadas sem repetição.
  - **Fatoriais (1! até 9!)**: Todos os 9 fatoriais até 362880 em ordem aleatória.
  - **Quadrados Perfeitos (1² até 32²)**: Todos os 32 quadrados até 1024 em ordem aleatória.
  - **Cubos Perfeitos (1³ até 16³)**: Todos os 16 cubos até 4096 em ordem aleatória.
  - **Potências**:
    - Potências de 2 ($2^1$ até $2^{16} = 65536$).
    - Potências de 3 ($3^1$ até $3^9 = 19683$).
    - Potências de 5 ($5^1$ até $5^5 = 3125$).
    - Potências de 7 ($7^1$ até $7^7 = 823543$).
    - Potências de 13 ($13^1$ até $13^5 = 371293$).
- **Precisão de 100%**:
  - Para concluir qualquer fase aleatória, é necessário acertar 100% das questões.

## Ordem dos Módulos

`Tabuada` → `Primos` → `π` → `Fatoriais` → `Quadrados` → `Cubos` → `Potências`

O módulo **Fatoriais** fica imediatamente abaixo do módulo de **π**.

## Fases Personalizadas (Limite Digitável)

Os módulos **Quadrados** e **Cubos** possuem uma fase extra chamada **"Personalizado (defina o limite)"**.

- O campo **Limite** aparece **somente** nessa fase; nas demais fases ele fica oculto.
- A sequência sempre começa em `1` (1², 1³) e segue até o limite digitado.
- O valor digitado é validado automaticamente e nunca ultrapassa o máximo do módulo:

| Módulo | Limite inicial | Limite máximo |
|---|---|---|
| Quadrados | `1` | `100` (100² = 10000) |
| Cubos | `1` | `100` (100³ = 1000000) |

Os módulos **Fatoriais** e **Potências** não possuem fase personalizada: trabalham apenas com as
fases aleatórias descritas acima.

### Compatibilidade com saves existentes

O progresso é salvo por **id** do módulo (`memomath_progress_<id>`), e não por índice, portanto a
reordenação dos módulos não invalida o progresso de nenhum usuário. Fases removidas deixam de
existir apenas em fases posteriores à última fase válida — o índice salvo é ajustado **em memória**
(sem reescrever o `localStorage`), e índices fora da faixa nunca são gravados.

## Configurações

As constantes de configuração ficam no início do bloco `<script>` em `MemoMath.html`:

| Constante | Valor padrão | Descrição |
|---|---|---|
| `SECONDS_PER_DIGIT` | `1.5` | Segundos por dígito da resposta. |
| `MIN_RESPONSE_TIME` | `1500` | Tempo mínimo de resposta em ms (teto inferior). |
| `MAX_INPUT_DIGITS` | `20` | Máximo de dígitos aceitos na entrada numérica. |
| `PI_CHUNK_DIGITS` | `5` | Dígitos de π pedidos por questão. |
| `REVIEW_SECONDS_PER_DIGIT` | `0.5` | Segundos por dígito na revisão de primos e π, incluindo a próxima resposta. |
| `PI_TOTAL_DIGITS` | `1000` | Tamanho inicial do cache de dígitos de π (expande sob demanda). |
| `MAX_SQUARE_BASE` | `100` | Maior base de quadrado (fase personalizada). |
| `MAX_CUBE_BASE` | `100` | Maior base de cubo (fase personalizada). |
| `CORRECTION_TIME` | `5000` | Duração padrão da correção e tempo mínimo de revisão de primos e π, em ms. |
| `TICK_SOUND_SECONDS` | `3` | Últimos segundos com som de contagem regressiva. |

## Execução

O projeto é estático e offline:

```bash
python3 -m http.server 8000
```

Abra [http://localhost:8000/MemoMath.html](http://localhost:8000/MemoMath.html) no navegador.

### Atalhos de teclado

| Ação | Atalhos |
|---|---|
| Iniciar treino | `F` ou `Enter` |
| Digitar resposta | Teclas `0` a `9` |
| Enviar resposta | Tecla `Enter` (ou auto-avanço ao acertar) |
| Continuar após correção | Automático ao fim do tempo de revisão |
| Apagar dígito | Tecla `Backspace` |
| Sair da fase | `Esc` |

## Licença

MIT.
