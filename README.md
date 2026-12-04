# Sistemas-Multitarefas-com-Threads

# Laboratório 1 - Sistemas Multitarefas com Threads

Laboratório 1 da disciplina de Programação de Aplicações de Alto Desempenho. O programa compara a execução sequencial com a concorrente, usando o módulo `threading` do Python, em tarefas limitadas por entrada e saída (E/S).

## Sobre o projeto

As operações de E/S são simuladas com `time.sleep()`. Cada tarefa roda de duas formas: uma após a outra na `MainThread` (sequencial) e uma thread por tarefa (concorrente). No final, o programa calcula o speedup (tempo sequencial dividido pelo tempo com threads).

## Resultados

| Cenário | Tarefas | Sequencial | Com threads | Speedup |
|---|---|---|---|---|
| 1 (original) | 3 | 4,50 s | 2,00 s | 2,25x |
| 2 (ampliado) | 5 | 9,70 s | 2,70 s | 3,59x |

## Como executar

```bash
python pratica1_multitarefas.py
```

Para alternar entre os cenários, edite a lista `TAREFAS`: use as 3 primeiras tarefas para o Cenário 1 e as 5 para o Cenário 2.

## Capturas de tela

Cenário 1 (3 tarefas):

![Cenário 1](imagens/figura1_cenario1.png)

Cenário 2 (5 tarefas):

![Cenário 2](imagens/figura2_cenario2.png)
