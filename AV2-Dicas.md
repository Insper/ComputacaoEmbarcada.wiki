## IRQ e freeRTOS

Tem uma questão que não foi tratada em sala de aula e que acabou dando problema para vocês quando foram inserir o AFEC e as interrupções de I/O no exemplo que eu tinha dado. No freeRTOS a interrupção de maior prioridade tem que necessariamente ser a do *scheduler*, essa prioridade é definida no arquivo de configuração: `FreeRTOSConfig.h`, especificamente na linha:

```c
/* The highest interrupt priority that can be used by any interrupt service
routine that makes calls to interrupt safe FreeRTOS API functions.  DO NOT CALL
INTERRUPT SAFE FREERTOS API FUNCTIONS FROM ANY INTERRUPT THAT HAS A HIGHER
PRIORITY THAN THIS! (higher priorities are lower numeric values. */
#define configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY	 4
```

### AFEC

A função exemplo de inicialização do *AFEC* está configurando a prioridade para **1**:

```c
/* configura call back */
- afec_set_callback(AFEC0, AFEC_INTERRUPT_EOC_11, AFEC_Temp_callback, 1);
+                                                                     ^
+                                                                     |
+                                                                 prioridade
```

O que não pode, já que a prioridade está maior que a do `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY`. **Lembre, no ARM quanto menor o valor maior a prioridade!**

Solução:

```c
afec_set_callback(AFEC0, AFEC_INTERRUPT_EOC_11,	AFEC_Temp_callback, 5);
```

### PIO

Mesma coisa para o PIO, precisamos na hora de configurar uma interrupção no pino colocar a prioridade maior que a do `SYSCALL`, nas funções de inicialização dos pinos como entrada:

```diff
  // Configura PIO para lidar com o pino do botão como entrada
  // com pull-up
	pio_configure(BUT_PIO, PIO_INPUT, BUT_IDX_MASK, PIO_PULLUP);

  // Configura interrupção no pino referente ao botao e associa
  // função de callback caso uma interrupção for gerada
  // a função de callback é a: but_callback()
  pio_handler_set(BUT_PIO,
                  BUT_PIO_ID,
                  BUT_IDX_MASK,
                  PIO_IT_FALL_EDGE,
                  but_callback);

  // Ativa interrupção
  pio_enable_interrupt(BUT_PIO, BUT_IDX_MASK);

  // Configura NVIC para receber interrupcoes do PIO do botao
  // com prioridade 4 (quanto mais próximo de 0 maior)
  NVIC_EnableIRQ(BUT_PIO_ID);
- NVIC_SetPriority(BUT_PIO_ID, 4); // Prioridade 4
+                              ^
+                              | 
+                         PRIORIDADE!
```

Dois problemas com esse código:
1. A prioridade tem que ser maior que 4
1. Configuramos a prioridade no NVIC após configurarmos a interrupção no pino
    - Isso é ruim pois pode acontecer uma interrupção com a prioridade errada

Solução é alterar a prioridade e configurar o NVIC antes de ativarmos a interrupção no pino.

```c
  NVIC_EnableIRQ(BUT_PIO_ID);
  NVIC_SetPriority(BUT_PIO_ID, 5); 

  pio_enable_interrupt(BUT_PIO, BUT_IDX_MASK);
```

## Semáforo 

Você deve criar o semáforo antes de ser possível utilizar-lo (como escrita), o exemplo a seguir está errado:

- Errado:
```c
  config_ADC_TEMP();
  xQueue1 = xQueueCreate( 10, sizeof( uint ) ); 
```

- Certo:
```c
  xQueue1 = xQueueCreate( 10, sizeof( uint ) ); 
  config_ADC_TEMP();
```