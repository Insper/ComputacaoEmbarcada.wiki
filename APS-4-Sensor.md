![](https://images.unsplash.com/photo-1508184360431-51989b9a586f?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=3750&q=80)
- https://unsplash.com/photos/JWJzEx_KVUM

Nessa APS vocês deveram desenvolver um firmware que realizada a leitura do sensor [BME280](https://www.sparkfun.com/products/13676), que fornece dados de: temperatura, pressão e umidade do ambiente. Os dados devem ser armazenados em um cartão de memória.

O sistema deve possuir um terminal (serial) na qual possibilite a um usuário fazer a leitura dos dados do cartão de memória (descarregar dados salvos), e alterar algumas configurações do sistema.

## Hardware

O sensor a ser utilizado é o [SparkFun Atmospheric Sensor Breakout - BME280](https://www.sparkfun.com/products/13676), que possui uma interface SPI ou i2c para seu controle e leitura dos dados.

## :construction: Rubricas

:construction: pode ainda ser alterado! É apenas um prévia! :construction:

- **C**
    - RTOS
        - Tarefa dedicada para interface com sensor
        - Tarefa dedicada para interface com usuário (terminal)
        - Tarefa dedicada para interface com SDCARD
    - Ler as três grandezas do BME280 (via SPI ou I2C)
    - TimeStamp dos dados
    - Salvar dados no SDCARD
    - Modos de operação:
         1. run mode: Exibe os dados coletados em tempo real
         2. record mode: Grava dados no SDCARD
    - Terminal configurações
         1. Alterar modo de operação

- **B (+2 itens)**
- **A (+2 itens)**
     - Adiciona filtro passa baixas na leitura dos sinais (FIR)
     - Modo de operação extra:
          1. sleepMode: uC e BME280 devem entrar em sleepmode
          1. read mode: Lê dados do SDCARD para o terminal
     - Terminal configurações
          1. Deve ser possível alterar a taxa de amostragem dos dados
     - Exibe no OLED os dados quando em run mode 
     - Dados do SDCARD com correção de erro (CRC)
     - O terminal de controle é realizado remotamente via Bluetooth / WIFI (A+)
     - Dados do SDCARD criptografados 

