O firmware disponível no repositório de exemplos chamado de `TC-RTC-IRQ` [url](https://github.com/Insper/SAME70-examples/tree/master/TC-RTC-IRQ/TC-RTC-IRQ) configura o TimerCounter (TC) e o RTC do mircontrolador. O TC0 canal 1 é configurado para gerar uma interrupção (**TC1_Handler**) a cada 250ms (f=1/T -> de 4Hz) já o RTC é configurado para operar em modo de alarme, gerando uma interrupção (**RTC_Handler**) em um determinado momento. Inicialmente o RTC está configurado para gerar uma interrupção um minuto após o início do microcontrolador.

O TimerCounter faz com o o led pisque na frequência de 4Hz enquanto não ocorrer o alarme do RTC, após o acontecimento do alarme (interrupção do RTC) o piscar do led é desligado.

## Entrega

| Pasta              |
|--------------------|
| `Labs/TC-RTC-IRQ/` |

- Parte 1: 
    - [ ] Entra em sleep mode
    - [ ] Led pisca mais rápido
    - [ ] Pisca Pisca 
- Parte 2:
    - [ ] Corrigido uso de flag para parar o pisca pisca
    - [ ] Usar placa OLED
    - [ ] Para cada LED um TC diferente
    - [ ] Cada LED é controlado por um botão
    - [ ] Exibir hora atual no OLED1 

# Entenda o código

Analise o código recebido, entenda porque os periféricos listados a seguir estão em uso. O que o firmware faz? Discuta com os colegas. Embarque e verifique o seu funcionamento.

> Quantas interrupções são usada, quais são elas ?

Periféricos envolvidos :

 - Power Managment Controller (PMC)
 - Parallel Input/Output Controller (PIO)
 - Real Time Clock (RTC)
 - Timer Counter (TC)

![](imgs/TC/overview.png)

## Main

A função main desse programa é responsável por inicializar todos os periféricos envolvidos no projeto (PIO para os LEDs e botões, RTC e TC). Note que nenhuma lógica é implementada no código (while(1) é vazio), toda lógica desse projeto está contido nas interrupções.

```c
int main(void){
  /* Initialize the SAM system */
  sysclk_init();

  /* Disable the watchdog */
  WDT->WDT_MR = WDT_MR_WDDIS;
 
  /* Configura Leds */
  LED_init(0);

  /* Configura os botões */
  BUT_init();

  /** Configura timer TC0, canal 1 com 4Hz */
  TC_init(4, TC0, ID_TC1, 1);

  /** Configura RTC */
  RTC_init();

  /* configura alarme do RTC */
  rtc_set_date_alarm(RTC, 1, MOUNTH, 1, DAY);
  rtc_set_time_alarm(RTC, 1, HOUR, 1, MINUTE+1, 1, SECOND);

  while (1) {
		/* Entrar em modo sleep */
	}
}
```

## Timer Counter - TC

O TC é um periférico de contagem de pulsos, esses pulsos podem ser provenientes do mundo externo (abrir e fechar de portas, encoder de um motor, pulsos de um PWM) ou interno ao próprio microcontrolador, utilizando o clock como sinal de entrada.
Esse contador é formado por 16 bits, limitando o valor máximo que pode contar em : 2^16 -1 = 65535.

![Timer Counter](imgs/TC/cnt.png)

No modo de contagem de clocks, o TC operar como um cronometro utilizando o clock do microcontrolador como sua base de tempo, ou seja, a cada pulso de clock o valor do contador é incrementado de um. 

Se usarmos o clock base do sistema (300 Mhz) na entrada do TC, ou seja, 300 milhões de pulsos em um segundo, poderíamos contar até
no máximo 218us (x = 65535/300M). Para possibilitar uma maior flexibilidade ao TC, podemos optar por divir o clock de entrada (300Mhz)
em alguns prescales : 1/1, 1/8, 1/32, 1/128. Possibilitando que o TC conte por períodos mais longos.

A cada vez que o contador é reiniciado (quando atinge o seu valor máximo) uma interrupção (TCx_Handler) é gerada:

![Timer Counter](imgs/TC/cntIRQ.png)

Cada canal possui um registrador chamado de RC que possibilita o reset do contador em um valor diferente que o máximo. Esse registrador
é utilizado para gerar a frequência desejada.

![Timer Counter](imgs/TC/cntRC.png)

Cada TC possui três canais (canal 0, canal 1, canal 2), podendo cada canal operar de maneira independente, porém com a mesma
configuração de prescale, conforme ilustração a seguir :

![Timer Counter](imgs/TC/tc.png)

A função a seguir configura o TC para operar com uma frequência **freq**:

```C
/**
* Configura TimerCounter (TC) para gerar uma interrupcao no canal (ID_TC e TC_CHANNEL)
* na taxa de especificada em freq.
*/
void TC_init(Tc * TC, int ID_TC, int TC_CHANNEL, int freq){
	uint32_t ul_div;
	uint32_t ul_tcclks;
	uint32_t ul_sysclk = sysclk_get_cpu_hz();

	uint32_t channel = 1;

	/* Configura o PMC */
	/* O TimerCounter é meio confuso
	o uC possui 3 TCs, cada TC possui 3 canais
	TC0 : ID_TC0, ID_TC1, ID_TC2
	TC1 : ID_TC3, ID_TC4, ID_TC5
	TC2 : ID_TC6, ID_TC7, ID_TC8
	*/
	pmc_enable_periph_clk(ID_TC);

	/** Configura o TC para operar em  4Mhz e interrupçcão no RC compare */
	tc_find_mck_divisor(freq, ul_sysclk, &ul_div, &ul_tcclks, ul_sysclk);
	tc_init(TC, TC_CHANNEL, ul_tcclks | TC_CMR_CPCTRG);
	tc_write_rc(TC, TC_CHANNEL, (ul_sysclk / ul_div) / freq);

	/* Configura e ativa interrupçcão no TC canal 0 */
	/* Interrupção no C */
	NVIC_EnableIRQ((IRQn_Type) ID_TC);
	tc_enable_interrupt(TC, TC_CHANNEL, TC_IER_CPCS);

	/* Inicializa o canal 0 do TC */
	tc_start(TC, TC_CHANNEL);
}
```

### Interrupção

Sempre que houver um reset no contador do TC, a interrupção referente ao canal é chamada, nessa interrupção fazemos a mudança no status do led.

```C
/**
 *  Interrupt handler for TC1 interrupt. 
 */
  void TC1_Handler(void){
  volatile uint32_t ul_dummy;
  
  /****************************************************************
  * Devemos indicar ao TC que a interrupção foi satisfeita.
  ******************************************************************/
  ul_dummy = tc_get_status(TC0, 1);
  
  /* Avoid compiler warning */
  UNUSED(ul_dummy);
  
  /** Muda o estado do LED */
  if(flag_led0)
      pin_toggle(LED_PIO, LED_PIN_MASK);
}
```

Note que ao chamarmos a função `tc_get_status(TC0, 1)` estamos automaticamente realizando o **ACK** da interrupção.

## Real Time Clock - RTC

O RTC é um periférico do uC que serve para contar tempo com resolução de segundos, ele possui toda a lógica interna de um relógio, contando anos, meses, dias, horas, minutos e segundos (para ai!). 

O RTC é configurado na função `RTC_init()`:

```C
void RTC_init(){
    /* Configura o PMC */
    pmc_enable_periph_clk(ID_RTC);
        
    /* Default RTC configuration, 24-hour mode */
    rtc_set_hour_mode(RTC, 0);

    /* Configura data e hora manualmente */
    rtc_set_date(RTC, YEAR, MOUNTH, DAY, WEEK);
    rtc_set_time(RTC, HOUR, MINUTE, SECOND);

    /* Configure RTC interrupts */
    NVIC_DisableIRQ(RTC_IRQn);
    NVIC_ClearPendingIRQ(RTC_IRQn);
    NVIC_SetPriority(RTC_IRQn, 0);
    NVIC_EnableIRQ(RTC_IRQn);
    
    /* Ativa interrupcao via alarme */
    rtc_enable_interrupt(RTC,  RTC_IER_ALREN);   
}
```
 
### Alarme

O alarme é uma maneira de configurarmos o RTC para gerar uma interrupção em uma determinada data, no nosso caso, para um minuto após a inicialização do microcontrolador. 

```C
  main(){
  ...
  
  /* configura alarme do RTC */    
  rtc_set_date_alarm(RTC, 1, MOUNTH, 1, DAY);
  rtc_set_time_alarm(RTC, 1, HOUR, 1, MINUTE+1, 1, SECOND);
  
  }
```

### Interrupção

Sempre que a situação do alarme for satisfeita, a função `RTC_Handler` será chamada. Na interrupção configura a variável global `flag_led0` para 0.

```C
/**
 * \brief Interrupt handler for the RTC. 
 */
void RTC_Handler(void)
{
  /* Qual parte do RTC gerou interrupção ? */
  /* IRQ */
  uint32_t ul_status = rtc_get_status(RTC);
  
  /* seta led para parar de piscar */
  flag_led0 = 0;
  
  /* Informa que interrupção foi tratada */
  rtc_clear_status(RTC, RTC_SCCR_ALRCLR);
}
```

Note que ao chamarmos a função `rtc_get_status(RTC)` estamos automaticamente realizando o `ACK` da interrupção.

# Desafios

#### 1. Sleep 

- Faça o uC entrar em modo sleep enquanto estiver ocioso.

Para isso utilize a função `pmc_sleep(..)`: 

```c
// trecho de codigo a ser executado antes de dormir
// ...

// entra em sleep
pmc_sleep(SAM_PM_SMODE_SLEEP_WFI);

// trecho de codigo a ser executado depois de acordar
// ...
```

O modo **Wait for Interrupt** WFI é um dos modos de powersave mais básicos e menos eficientes do SAME70. Nele o CORE ainda é mantido energizado porém sem clock. A grande vantagem desse modo é que qualquer interrupção pode acordar o core, diferente de outros modos mais agressivos que desabilita complemente o CORE implicando em um menor gasto energético.

Toda vez que essa função for chamada o CORE entrará em modo sleep e ficará "bloqueada" esperando por alguma interrupção. Após detectada a interrupção, o CORE irá acordar e resolver todas as interrupções que estão pendentes e então irá liberar essa função, ou seja, continuará a executar o código.

#### 2. Mais rápido !

Faça com que o LED pisque ainda mais rápido! Escolha uma frequência que achar adequado.

#### 3. Piscar durante 1 minuto e parar durante 1 minuto - cíclico

Faça com que o led pisque durante um minuto e fique um minuto sem piscar eternamente, faça isso de forma cíclica como na ilustração a baixo:

![Led da placa](imgs/TC/led.png)

- Use o alarme do RTC para isso!
- Cuidado ao mudar de Hora/ Dia/ Mês

#### 4. Flag é a melhor maneira ?

A tomada de decisão se o LED está em modo "pisca pisca" é feita por uma variável global `flag_led0`:

``` c
/************************************************************************/
/* VAR globais                                                          */
/************************************************************************/
uint8_t flag_led0 = 1;
```

Dentro da interrupção do TC1 verificamos a flag:

``` c
void TC1_Handler(void){
    ....

	/** Muda o estado do LED */
    if(flag_led0)
        pin_toggle(LED_PIO, LED_PIN_MASK);
```

O problema aqui é que a interrupção do TC1 continua ocorrendo mesmo com o piscar do LED desativado, o que pode ter um impacto no consumo e performance do projeto.

> Proponha e implemente uma solução para essa questão.


#### 5. Várias frequências

Utilizando a placa OLED1 conectada ao kit de desenvolvimento, faça com que cada LED pisque nas frequências determinadas na tabela a baixo, utilize para cada LED um TC diferente.

| LED OLED1 | Frequência  (Hz) |
|-----------|------------------|
| LED 1     | 8                |
| LED 2     | 11               |
| LED 3     | 17               |


#### 6. Botões

Faça com que os botões (relacionados a cada LED) pare ou inicialize o piscar dos LEDs, utilize para isso interrupção do PIO.

- Não use flags para isso!

#### 7. OLED1 - Exibir hora

Utilize o `OLED1` para exibir a hora atual no display!

- Dica: 
    - Ative a interrupção de segundos do RTC (além da de alarme)
    - No handler, verifique o motivo de entrar na interrupção
    - Trabalhe com flags, atualize o LCD no `while(1){}`
