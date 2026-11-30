# Nação Tricolor — Página Temática do Joinville Esporte Clube (JEC)

Projeto desenvolvido para a Unidade Curricular de **Programação de Aplicativos** do Curso Técnico em Desenvolvimento de Sistemas (SENAI/SC — Joinville).

## Sobre o Projeto
A página apresenta a história, as cores e os principais títulos do **Joinville Esporte Clube (JEC)**. Conta também com a **Calculadora de Aproveitamento "Pé-Quente"**, um formulário interativo onde o torcedor informa quantos jogos acompanhou e quantas vitórias presenciou para calcular o percentual de aproveitamento e os pontos conquistados pelo time.

## Estrutura de Pastas
- `index.html`: Estrutura semântica da página e formulário.
- `css/style.css`: Estilização nas cores tricolores (vermelho, preto e branco) e layout responsivo para celular.
- `js/script.js`: Validação de entradas, tratamento de exceções (`try/catch/throw`) e cálculo matemático.
- `img/escudo-tricolor.svg`: Ilustração vetorial representando um escudo tricolor.

## Registro de Testes do Formulário

| Caso de Teste | Dados Informados | Comportamento Esperado | Resultado Obtido |
| :--- | :--- | :--- | :--- |
| **CT01 — Campos vazios** | Nome: `""`, Jogos: `""`, Vitórias: `""` | Recusar envio e solicitar o nome do torcedor. | Exibida mensagem de erro em vermelho na página. |
| **CT02 — Jogos fora do intervalo** | Nome: `"Lucas"`, Jogos: `0` ou `150`, Vitórias: `0` | Exibir erro orientando intervalo entre 1 e 100 jogos. | Exibida mensagem orientando o intervalo válido. |
| **CT03 — Vitórias maiores que jogos** | Nome: `"Lucas"`, Jogos: `5`, Vitórias: `8` | Recusar por incoerência lógica. | Exibida mensagem informando que vitórias não podem superar os jogos. |
| **CT04 — Vitórias negativas** | Nome: `"Lucas"`, Jogos: `5`, Vitórias: `-2` | Recusar número negativo. | Exibida mensagem exigindo número inteiro maior ou igual a zero. |
| **CT05 — Dados válidos** | Nome: `"Gabriel"`, Jogos: `10`, Vitórias: `7` | Calcular aproveitamento de `70.0%` e `21` pontos. | Exibida mensagem verde com o cálculo e perfil *Talismã da Arena*. |

## Créditos e Declaração Ética
- **Imagens:** todas pegas do google 
- **Informações históricas:** Dados baseados na história pública do Joinville Esporte Clube (fundação em 1976 e títulos oficiais).
- **Uso de Inteligência Artificial:** Foi utilizada na verificação de erros e tambem para auxiliar o trabalho de css