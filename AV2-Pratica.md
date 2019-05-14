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

`https://github.com/Insper/AV2-Embarcados`


Desenvolva um protótipo de um termostato digital. 

## Rubrica

- A (+ 2 itens)
- B (obrigatório +2 itens)
    - (**obrigatório**) utiliza *queue* para comunicação entre AFEC e tarefa
    - Adiciona um novo PWM para controle de velocidade do ventilador
        - LED2 OLED
        - Possibilita usuário definir potência do ventilador
    - Possibilita usuário selecionar cenários pré definidos
        - Pelo menos três (turbo frio / frio e circulação)
    - Modo soneca (touch screen)
        - Desliga ar condicionado após 3 minutos.
        - Exibe que modo está ativado
    - Exibe graficamente o valor da temperatura (não só numérico)
    - Exibe hora no display
    
-----------------------

- **C**
    - Faz uso de RTOS
         - Uma tarefa para o LCD
         - Semáforos para comunicação com a tarefa (não usar flags!!)
    - Coleta o valor da temperatura a cada 4 segundos
         - **Não deve usar TC/ RTT!**
         - Usar funcionalidades do RTOS para isso
    - Atua no ar condicionado via PWM (duty cicle)
        - LED1 OLED
        - Possibilita que o usuário controle a potência do ar condicionado (botões)
    - Interface
        - Cria interface pré definida.
        - Exibe numericamente o valor da temperatura
        - Exibe numericamente a potência do ar condicionado
        
-----------------------

- D
    - Um item de C faltando/errado
    
- I
    - Três ou mais itens de C faltando/errado

\newpage

## Descrição

Você deve projetar um protótipo de um termostato, nesse protótipo deve exibir de forma gráfica a temperatura do ambiente e permitir ao usuário controlar a potência do ar condicionado, usando um RTOS.

### Começando

1. Atualize os dois repositórios da disciplina
1. Crie um repositório no github
1. Preencha o forms a seguir:
    - [https://forms.gle/f38KWFzpjZkDwhpGA](https://forms.gle/f38KWFzpjZkDwhpGA)
1. Copie o projeto exemplo:
    - `RTOS-LCD-maXTouch` para seu repositório
1. `$ git commit -am comecando'`

### PWM 

Nessa APS iremos trabalhar com o periférico PWM, utilize de exemplo o projeto: 

- `SAME70-examples/perifericos-uc/PWM`. 

1. Abra o projeto
1. Rode o exemplo
1. Entenda o que está acontecendo

### Interface

Você deve implementar a interface a seguir:

1. Os icones e a fonte já foram convertidos e estão na pasta do exemplo `RTOS-LCD-maxTouch` 

![](imgs/AV2/interface.png){width=70%}

### Temperatura

A temperatura deve ser simulada por um potenciômetro conectado a placa, sendo o mínimo 0 graus célcios e o máximo 100.

\newpage

## Dicas

> Cada item deve ser testado e validado, não continue se não estiver funcionando!


1. Desenvolva a interface proposta
    - Vá inserindo os icones, um a um
    - Insira os textos (valor padrão)
1. Incorpore a leitura analógica no projeto (AFEC)
    - Leia a temperatura a cada 4s
        - **Cuidado com a rubrica! Você não deve usar TC ou RTT**
        - Crie uma tarefa no RTOS para isso!
    - Altere para ler o potenciômetro externo a placa
1. Atualize a interface para exibir a `temperatura real`
1. Incorpore o PWM ao projeto (use como referência o demo)
1. Configure dois botões com interrupção para servir de controle da potência
    - Comunique os callbacks com a tarefa do LCD via semáforos
1. Na tarefa do LCD controle o duty cycle 
1. Exiba o novo valor do duty cycle
    
