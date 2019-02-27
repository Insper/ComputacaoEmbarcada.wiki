Para que nosso `firmware` atue corretamente sobre o hardware será necessário ampliarmos nossos conhecimentos sobre o mesmo. O `PIO` é um dos periféricos mais simples do uC e ao mesmo tempo mais importante pois é por ele que temos o controle de praticamente todos os pinos do uC (digitais). O entendimento de como o mesmo funciona irá possibilitar que utilizemos outros periféricos mais para frente.

Não existe um segredo! Será necessário abrirmos o manual do uC e ler as informações que o fabricante disponibiliza, lá teremos detalhado o que deve ser feito para ativarmos uma determinada função ou realizar uma configuração no periférico (isso vale para todos os microcontroladores). Cada chip e cada fabricante opta por implementar uma solução diferentes. As soluções não são tão distintas assim, aos poucos da para ir pegando o linguajar e os truques, mas isso não diminui a necessidade de ler o manual.

Os periféricos são controlados por registradores. Registradores são pequenas unidades de armazenamento de uma palavra (32bits) que se comportam como uma memória quando alinhados (parecido como fizemos em elementos). Eles são pertencentes aos periféricos e conforme programados (escrita) modificam o periférico em questão (ativando/desligando uma *feature*). 

## HAL

Hardware Abstraction Layer (HAL) é uma camada de abstração entre o software e o hardware. Ela é criada para facilitar o desenvolvimento de firmwares que necessitam acessar e configurar o hardware, estabelecendo um padrão de acesso (via chamada de funções). O HAL, que pode ser chamado de Driver/ framework/ API (dependendo do fabricante) é geralmente fornecido pelo desenvolvedor do chip, que utiliza as mesmas funções em diversos chips (o que facilita a portabilidade).

A ARM tem tentando criar um HAL universal para os seus microcontroladores, ainda não possui muita adesão da industria e dos desenvolvedores. Esse movimento se deu para possibilitar que um firmware seja portável entre diferentes fabricantes (o que não é possível de forma direta hoje em dia, cada fabricante disponibiliza o seu próprio HAL). 

O [*Cortex Microcontroller Software Interface Standard* (cmsis)](https://developer.arm.com/embedded/cmsis)  


## PIO

Os registradores podem ser utilizados no hardware de diversas maneiras: Cada bit do registrador (de 32 bits) pode fazer uma ação diferente no periférico; os 32 bits podem representar um número; ....

No caso do PIO temos ao todo 89 registradores, e cada um tem um papel nesse periférico. Na documentação do PIO temos um diagrama que mostra alguns desses registradores e seus papeis no HW:

![](imgs/IOs/PIO_interno2.png)


