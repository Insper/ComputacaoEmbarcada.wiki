#### variável global = perigo!!

Só usar variável global quando REALMENTE necessário! essa variável poderia estar no main().

Leia para entender! https://betterembsw.blogspot.com/2014/06/minimize-use-of-global-variables.html"
	
#### = funções!

Trechos de códigos similares ou que fazem uma coisa específica devem virar funções para:

   1. reaproveitamento de código / portabilidade
   1. deixar o código mais fácil de entender!
   1. modularização"
	
#### .h é vida

Tudo isso poderia ter ido para um .h e você daria `#include` depois! no main.c. O código ficaria muito mais 'limpo'

https://www.quora.com/What-is-include-lib-h
	
#### switch case

Em C temos [switch case](https://www.programiz.com/c-programming/c-switch-case-statement) que cabe perfeito nesse caso!
	
#### Usar #defines

Tente sempre usar os #defines, eles facilitam a portabilidade do código. Nesse caso se você quiser mudar o pino que controla os LEDs vai precisar mudar no código também (um desavisado como eu iria mudar só o #define)
	
#### volatile

variáveis alteradas de interrupções devem receber o pragma de volatile. Exe:

```c
volatile int play
```

Passar pino e pio	Essa função poderia ficar "melhor" se fosse independente do pino, poderia receber como parâmetro o PIO e a MASK. 
	
#### comentários ajudam!

Um pouco de comentário no código é bom
	
#### magic number

[Magic numbers](https://en.wikipedia.org/wiki/Magic_number_(programming)) devem preferencialmente serem atribuidos a um #define/ const e bem comentados.
	
#### organização

Organize o código! Minimiza erros e deixa mais fácil para outra pessoa entender.

Aglomere: funções / defines/ variáveis/ em secções 
	
#### Autoria musical 

Colocar no código a autoria das músicas (se não for sua).

 - [ ] link de onde tirou a música"
	
#### música = constant

Se a música é um vetor constante, ele deve ser declarado como `constant`:

`const int musica[] = {...};`

Isso faz com que o GCC aloque espaço na memória ROM e não na RAM. Nos  uC temos  geralmente muito mais ROM que RAM. 

No nosso caso são 2M de FLASH (ROM)  e apenas 300k de SRAM (RAM)"
	
#### sizeof

Fica mais genérico se:         

```c
int size = sizeof(melodymario) / sizeof(melodymario[0]);
```

agora se mudar o tipo do vetor melodymario o seu código irá se adequar sozinho...
