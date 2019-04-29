- **Data: Até 17/5**

![](https://live.staticflickr.com/4355/36802620122_fe3ca90fca_c.jpg)
- imagem: https://www.flickr.com/photos/thinkgizmo/36802620122

Um sistema embarcado de coleta e transmissão de dados via wifi (data logger)

### Hardware

Será utilizado um módulo [`WINC1500`](https://www.microchip.com/wwwproducts/en/ATWINC1500) como placa de rede wifi do nosso uC. Pegar hardware com o Marco, no Lab de Arquitetura de Computadores.

Mais informações na página: 

- [WINC1500 por onde começar?](APS-3-WINC) 

# Descrição

Nessa APS vocês deverão desenvolver um sistema embarcado e uma aplicação web que coleta alguns
dados do mundo real e o envia para um servidor web. Esse envio será feito via uma conexão wifi (módulo conectado no kit de desenvolvimento) e deverá ser armazenado por um servidor desenvolvido por vocês e hospedado na web.

Os dados devem possuir [timestamp](https://en.wikipedia.org/wiki/Timestamp) (TS) e para que ele represente um valor condizente, o sistema embarcado deve sincronizar a hora com o servido web. Além do TS, deve ser possível identificar a origem dos dados (imaginando um sistema com N dispositivos).

O sistema embarcado deve satisfazer os seguintes requisitos:

1. Coletar um dado analógico a cada 1s
1. Coletar um dado digital sempre que seu valor mudar
  - Ou na inicialização do sistema
1. Os dados devem possuir timestamp
1. O sistema embarcado deve sincronizar a hora com o servidor (uma vez ao dia e sempre que ligou)
1. Os dados possuem um identificador único do dispositivo
1. Usar RTOS

## Rubrica
 
Deve gravar um vídeo demonstrando o funcionamento da APS (embarcado, servidor).

- C
  - Coletar e enviar para um servidor:
    - Um valor analógico externo a placa (1s)
    - Um valor digital externo a placa (1s)
  - Dados devem possuir Timestamp
  - Dados devem possuir identificados de dispositivo
  - Embarcado deve sincronizar hora com server
  - Servidor hospedado nuvem
  - Faz uso de RTOS
- B 
  - Envio dos dados a cada 5min
    - uC entra em sleepmode
    - dado analógico: continua coletando a cada 1s
    - dado digital: só envia quando seu estado mudar
  - Formatar dado para envio com json
  - Demonstrar com mais de um dispositivo funcionando ao mesmo tempo
  - Aviso visual que dado foi enviado com sucesso
  - Forma fácil de configurar dispositivo em rede wifi
    - SDCARD/ UART/ `_provision_mode`
  - RTOS
    - task para gerenciar leitura dos dados
    - Envia dados para task wifi via maillbox
- A 
  - Não perder dado se servidor não estiver disponível
    - Caso não haja conexão com internet manter dado salvo até link ativo novamente
  - Segurança 
      - Usar HTTPS, certificado HW e certificado server
  - Powersave (tem que medir!)
      - Wifi entra em sleepmode