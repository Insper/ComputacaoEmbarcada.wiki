#### variável global = perigo!!

Só usar variável global quando REALMENTE necessário! 

Se a variável é utilizada somente no escopo de uma função (por exemplo no `main()`) ela não deveria ser definida como global (definida fora de função).

Leia para entender! https://betterembsw.blogspot.com/2014/06/minimize-use-of-global-variables.html"
	
------------------

#### = funções!

Trechos de códigos similares ou que fazem uma coisa específica devem virar funções para:

   1. reaproveitamento de código / portabilidade
   1. deixar o código mais fácil de entender!
   1. modularização"

------------------

#### .h é vida

Exemplo:

```c
#define NOTE_B0  31
#define NOTE_C1  33
#define NOTE_CS1 35
#define NOTE_D1 37
.....
```

Tudo isso poderia ter ido para um `.h` e você daria `#include` depois! no `main.c`. O código ficaria muito mais 'limpo'

https://www.quora.com/What-is-include-lib-h

------------------

#### switch case

Exemplo:

```c
 if(music ==0){}
 else if(musica ==1) {}
 else if(musica == 2) {}
```

Em C temos [switch case](https://www.programiz.com/c-programming/c-switch-case-statement) que cabe perfeito nesse caso!
	
```c
switch (musica)
{
   case 0:
     ...
   break;

   case 1:
     ...
   break;

   default:
     ...
}
```
------------------

#### Usar #defines

Tente sempre usar os `#defines`, eles facilitam a portabilidade do código. Nesse caso se você quiser mudar o pino que controla os LEDs vai precisar mudar no código também (um desavisado como eu iria mudar só o  `#define`).

Exemplo:

```c
    pio_set(PIOA, 1<<8);      // Coloca 1 no pino BUZZER
```

Mudar para:

```c
    pio_set(BUZZER_PIO, BUZZER_PIO_IDX_MASK);      // Coloca 1 no pino BUZZER
```
	
------------------

#### volatile

variáveis alteradas de interrupções devem receber o pragma de volatile. Exe:

```c
volatile int play;
```

#### Passar PINO e PIO

Essa função poderia ficar "melhor" se fosse independente do pino, poderia receber como parâmetro o PIO e a MASK. 

Exemplo: 

```c
void buzz(long frequency, long length) {
  long delayValue = 1000000 / frequency / 2; // calculate the delay value between transitions
  long numCycles = frequency * length / 1000; // calculate the number of cycles for proper timing	
  for (long i = 0; i < numCycles; i++) {     
    pio_set(PIOA, BUZZER_PIO_IDX_MASK);      // Coloca 1 no pino BUZZER
    delay_us(delayValue);                    // wait for the calculated delay value
    pio_clear(PIOA, BUZZER_PIO_IDX_MASK);    // Coloca 0 no pino do BUZZER
    delay_us(delayValue);                    // wait again or the calculated delay value
   }
}
```

Poderia virar algo como:

```c
void buzz(long frequency, long length, PIO *pio, int mask) {
 ...
 for (long i = 0; i < numCycles; i++) {     
    pio_set(pio, mask);      // Coloca 1 no pino BUZZER
    ...
```
------------------

#### comentários ajudam!

Um pouco de comentário no código é bom. Exemplo:

```c			
if(!(pio_get(PAUSE_PIO, PIO_INPUT, PAUSE_PIO_IDX_MASK))){
   while(!(pio_get(PAUSE_PIO, PIO_INPUT, PAUSE_PIO_IDX_MASK))){
	delay_ms(100);
   }
   note_paused = note + 1; 
   pause_flag = 1; 
   pio_clear(GREEN_PIO, GREEN_PIO_IDX_MASK);
   break;
}
```

Difícil saber o que isso faz!

------------------

#### magic number

Exemplo:

```c
delay_us(500000/melodyMario[i]); 
```

[Magic numbers](https://en.wikipedia.org/wiki/Magic_number_(programming)) devem preferencialmente serem atribuidos a um #define/ const e bem comentados.

------------------

#### organização

Organize o código! Minimiza erros e deixa mais fácil para outra pessoa entender.

Aglomere: funções / defines/ variáveis/ em secções 

------------------	

#### Autoria musical 

Colocar no código a autoria das músicas (se não for sua).

 - [ ] link de onde tirou a música"

------------------
	
#### música = constant

```
int mario[] = {123, 234, ....}
```

Se a música é um vetor constante, ele deve ser declarado como `constant`:

`const int musica[] = {...};`

Isso faz com que o GCC aloque espaço na memória ROM e não na RAM. Nos  uC temos  geralmente muito mais ROM que RAM. 

No nosso caso são 2M de FLASH (ROM)  e apenas 300k de SRAM (RAM)"

------------------

#### sizeof

```c
int size = sizeof(melodymario) / 4;
```

```c
int size = sizeof(melodymario) / sizeof(int);
```


Fica mais genérico se:         

```c
int size = sizeof(melodymario) / sizeof(melodymario[0]);
```

agora se mudar o tipo do vetor melodymario o seu código irá se adequar sozinho...
