---
title: Embarcados - Quiz = 1 << 1
author: Rafael Corsi - rafael.corsi@insper.edu.br
date: 13 de Maio de 2019
---


```
========================================================================
NOME:
DATA:
========================================================================
```

Ao final da disciplina o estudante será capaz de:

1.	Criar softwares para microcontroladores utilizando suas especificidades;
2.	Avaliar e melhorar soluções embarcadas integrando hardware/software levando em conta adequação a uma aplicação;
3.	Integrar em um protótipo hardware, software básico, sistema operacional de tempo real e módulos de interfaceamento com usuários, de comunicação e de alimentação.

Secundários: 

4.	Compreender as limitações de microcontroladores e seus periféricos;
5.	Buscar e analisar documentação (datasheet) e extrair informações relevantes.

# Avaliação Embarcados = 1 << 1

Essa avaliação é composta de duas partes: `Quiz` e `Prática`. Sendo reservados 40min para o `Quiz` e mais 3h00 para a parte `Prática`. 

- Sem consulta livre
- Realizar a caneta para poder ter revisão

## Critérios de avaliação

Para um aluno ser aprovado no curso, é necessário que:

- Autoavaliação:
    1. Atingir no mínimo C em todos os objetivos de aprendizagem com consenso do professor.

- APS
    1. Todas as APS menos uma com conceito igual ou superior a C.

- Avaliação Prática `Quiz`:
    1. Ter média 5 na parte referente ao `Quiz`.

- Avaliação Prática `Implementação`:
    1. Ter no mínimo dois C na parte referente a `Implementação`, ou
    1. Ter B na ultima avaliação prática referente a `Implementação`.

- Projetos:
    1. Todos os projetos com nota igual ou superior a C.

\newpage

### 1. (4.0) Conceitos (obj. 4)

1. (1.0) Quais as vantagens da utilização de interrupções vs pooling? 
1. (1.0) Explique o diagrama a seguir extraído do livro *uC/OS-II 2nd Edition*

![](imgs/AV2/ucosII-interrupt-nesting.png)

2. (1.0) Explique como funciona e para que serve o semáforo no RTOS.
3. (1.0) Faça um diagrama explicativo (Periférico, NVIC, CORE, ROM, Handler, Ack).

### 2. (6.0) Termostato  (obj. 2/ obj. 3)

Você foi contratado para especificar um protótipo de um termostato automático (malha fechada) com **bluetooth**. Esse sistema inteligente lê a temperatura do ambiente (sensor analógico) e atua em um ar condicionado com inversor de frequência (da para controlar a potência do aparelho via um PWM) para manter na temperatura especificada pelo usuário (sinal de referência). O Termostato possui a interface a seguir:


![](imgs/AV2/termostato.png)

Especifique:

1. (1.5) Quais são as entradas/ saídas do sistema
1. (1.5) Quais periféricos do uC devem ser utilizados? Explique!
    - Liste os periféricos e como eles seriam utilizados.
1. (2.0) Explique como usaria o RTOS (tarefas/ comunicação/ ...) para desenvolver o firmware.
1. (2.0) Faça um diagrama de blocos explicativo desse sistema (detalhe internamente o uC e seus periféricos).

### (Extra) (1.0) Driver (obj. 5)
Implemente as funções a seguir:

```c
void _pio_set_output(Pio *p_pio, const uint32_t ul_mask,
                     const uint32_t ul_default_level,
		             const uint32_t ul_multidrive_enable,
		             const uint32_t ul_pull_up_enable){
}
```

