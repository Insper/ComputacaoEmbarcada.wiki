![](https://images.unsplash.com/photo-1508184360431-51989b9a586f?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=3750&q=80)
- https://unsplash.com/photos/JWJzEx_KVUM

Nessa APS vocês deveram desenvolver um firmware que realizada a leitura do sensor [BME280](https://www.sparkfun.com/products/13676), que fornece dados de: temperatura, pressão e umidade do ambiente. Os dados devem ser armazenados em um cartão de memória.

O sistema deve possuir um terminal (serial) na qual possibilite a um usuário fazer a leitura dos dados do cartão de memória (descarregar dados salvos), e alterar algumas configurações do sistema.

## Hardware

O sensor a ser utilizado é o [SparkFun Atmospheric Sensor Breakout - BME280](https://www.sparkfun.com/products/13676), que possui uma interface SPI ou i2c para seu controle e leitura dos dados.

![](https://cdn.sparkfun.com//assets/parts/1/1/1/2/6/13676-QuarterB.jpg)

## Rubricas

- **C**
    - RTOS
        - Tarefa dedicada para interface com sensor
        - Tarefa dedicada para interface com usuário (terminal)
        - Tarefa dedicada para interface com SDCARD
    - Ler as três grandezas do BME280 (via SPI ou I2C)
    - TimeStamp dos dados
    - Salvar dados no SDCARD
    - Terminal na serial com os seguintes modos de operação:
         1. Exibe coleta em tempo real
         2. Grava dados no SDCARD
         3. Lê dados do SDCARD 
         4. Altera frequência de leitura e escrita dos dados


