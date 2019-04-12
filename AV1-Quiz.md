---
title: Embarcados - Quiz = 1 << 0 
author: Rafael Corsi - rafael.corsi@insper.edu.br
date: 8 de Abril de 2019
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

# Avaliação Embarcados = 1 << 0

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

### 1. (2.0) PC15 (obj. 3)

Explique o que deve ser feito e quais periféricos configurados para fazer o PC15 funcionar em modo saída (digital)? Qual é o papel do CORE e do firmware?

\newpage

### 2. (2.0) Driver (obj. 5)
Implemente as funções a seguir:

```c
void _pio_pull_up(Pio *p_pio, const uint32_t ul_mask,
		const uint32_t ul_pull_up_enable){
 
 
 
 
 
 
 
 






 }
```

```c
void _pio_set_output(Pio *p_pio, const uint32_t ul_mask,
                     const uint32_t ul_default_level,
		             const uint32_t ul_multidrive_enable,
		             const uint32_t ul_pull_up_enable){























}
```

\newpage

### 2. (3.0) Interrupção (obj. 4)

1. (1.0) Qual a diferença entre `interrupção` e `callback`
1. (2.0) Explique o que acontece no hardware quando uma interrupção é gerada, faça um diagrama explicativo (Periférico, NVIC, CORE, ROM, Handler, Ack).

\newpage

### 4. (3.0) Computador bike (obj. 2/ obj. 3)

Você foi contratado para especificar um protótipo de um computador de bicicleta, esse computador lê um sensor magnético instalado na roda da frente da bicicleta que gera pulsos referentes a rotação da roda da bicicleta (um pulso por rotação) e deve exibir ao ciclista os seguintes dados: Velocidade instantânea, distância percorrida, tempo total de funcionamento.

Especifique:

1. (0.5) Quais são as entradas/ saídas do sistema
1. (1.0) Quais periféricos do uC devem ser utilizados, explique
1. (0.5) Explique um pouco o firmware
1. (1.0) Faça um diagrama de blocos explicativo desse sistema (detalhe internamente o uC e seus periféricos)
