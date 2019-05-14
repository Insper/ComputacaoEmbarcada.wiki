:construction: WORK IN PROGRESS :construction: 

Utilizaremos o módulo WINC 1500 como 'placa' de rede wifi de nosso sistema embarcado, esse módulo é utilizado em diversos produtos tais como [Amazon Dot](https://mpetroff.net/2016/07/new-amazon-dash-button-teardown-jk29lp/). O módulo possui as seguintes características (extraído de [SmartConnect WINC1500](http://ww1.microchip.com/downloads/en/DeviceDoc/70005266B.pdf)):

- **IEEE 802.11 b/g/n (1 x 1) for up to 72 Mbps**
- Integrated PA and T/R switch
- Superior sensitivity and range via advanced PHY signal processing
- **Wi-Fi direct, station mode and Soft-AP support**
- **Supports IEEE 802.11 WEP, WPA**
- On-chip memory management engine to reduce host load
- 4/8 MB stacked Flash memory with OTA firmware upgrade
- **Serial host interface: SPI**
- **TCP/IP protocol stack (client/server) sockets applications**
- **Network protocols (DHCP/DNS), including secure TLS stack**
- Wireless Simple Configuration WPS (WSC)

O módulo possui configuração e acesso SPI:

![](imgs/APS-3/winc1500.png)

## Rede

```diff
- Esse módulo não conecta na rede INSPER!
```

Vamos trabalhar com uma rede a parte criada para conexão de dispositivos móveis (no prédio 2, `Insper_IoT`. Na 404 os roteadores de robótica).

## MACs liberados na rede Insper_IoT

Para acessar a rede `Inpser_IoT` com o WINC-1500 é necessário alterar o MAC do módulo via software, para isso escolha um dos MACs [nessa lista](https://bit.ly/2TTef9Q) e coloque seu nome, indicando que esse MAC já está sendo utilizado.

Abra o main.h e acrescente o trecho de código logo após o trecho abaixo

```diff
/** Wi-Fi Settings */
#define MAIN_WLAN_SSID                    "Virus_Alpha" /**< Destination SSID */
#define MAIN_WLAN_AUTH                    M2M_WIFI_SEC_WPA_PSK /**< Security manner */
#define MAIN_WLAN_PSK                     "1223334444" /**< Password for Destination SSID */

+ #define MAIN_M2M_DEVICE_NAME "Mello"
+ #define MAIN_MAC_ADDRESS {0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF}
	
+ static uint8_t gau8MacAddr[] = MAIN_MAC_ADDRESS;
+ static uint8_t gacDeviceName[] = MAIN_M2M_DEVICE_NAME;
```

## Exemplos

A seguir alguns exemplos pré formatados para trabalhar com o WINC1500, existem outros disponíveis no **examples** da Atmel/Microchip.


### `WIFI-Scanning-EXT1`

- [`SAME70-examples/Comunicacao/WIFI-Scanning-EXT1`](https://github.com/Insper/SAME70-examples/tree/master/Comunicacao/WIFI-Scanning-EXT1/WIFI-Scanning-EXT1)

Essa demo lista os access points disponíveis e se conecta em uma pré configurado. O acess point está configurado no arquivo [`main.h`](https://github.com/Insper/SAME70-examples/blob/cac6a3a51663cc144375f31cd57375e10a92aa7b/Comunicacao/WIFI-Scanning-EXT1/WIFI-Scanning-EXT1/src/main.h#L49):

```c
/** Wi-Fi Settings */
#define MAIN_WLAN_SSID        "Virus" /* < Destination SSID */
#define MAIN_WLAN_AUTH        M2M_WIFI_SEC_WPA_PSK /* < Security manner */
#define MAIN_WLAN_PSK         "1223334444" /* < Password for Destination SSID */
```

- `MAIN_WLAN_SSID`: Nome do acess point a ser conectado
- `MAIN_WLAN_AUTH`: Segurança a ser utilizada, no caso WPA
    - [Opções](https://github.com/Insper/SAME70-examples/blob/374ec8ee29b86e743dce75ce9c4b1a7886da6ef8/Comunicacao/Ethernet-lwIP-HTTP-DHCP/Ethernet-lwIP-HTTP-DHCP/src/ASF/common/components/wifi/winc1500/driver/include/m2m_types.h#L893)
- `MAIN_WLAN_PSK`: Senha a ser utilizada na conexão

### `WIFI-get-example`

-  [`SAME70-examples/Comunicacao/WIFI-Scanning-EXT1`](https://github.com/Insper/SAME70-examples/tree/master/Comunicacao/WIFI-get-example)

Esse projeto possui dois softwares:

- [`python-server`](https://github.com/Insper/SAME70-examples/tree/master/Comunicacao/WIFI-get-example/WIFI-get-example-EXTI): Servidor em python a ser acessado pelo embarcado
- [`WIFI-get-example-EXTI`](https://github.com/Insper/SAME70-examples/tree/master/Comunicacao/WIFI-get-example/WIFI-get-example-EXTI): Projeto que utiliza o WINC1500 

Você deve:

1. Executar o servidor python no seu pc
1. Seu pc deve estar na mesma rede na qual o embarcado vai conectar
1. Configurar o `main.h` do embarcado:
    - Rede
         - Similar ao `WIFI-Scanning-EXT1`
    - IP e porta do servidor (seu pc)
```c
#define MAIN_SERVER_PORT                    (5000)
#define MAIN_SERVER_NAME                    "192.168.77.44"
```
1. Programar e executar o firmware no uC

### `WIFI-RTOS-get-example`

-  [`SAME70-examples/Comunicacao/WIFI-RTOS-get-example`](https://github.com/Insper/SAME70-examples/tree/master/Comunicacao/WIFI-RTOS-get-example)

Projeto com mesma funcionalidade que o anterior `WIFI-Scanning-EXT1`` porém encapsula a parte de conexão wifi em uma task do RTOS.

### `WIFI-TCP-Socket-client-EXT1`

-  [`SAME70-examples/Comunicacao/WIFI-TCP-Socket-client-EXT1`](https://github.com/Insper/SAME70-examples/tree/master/Comunicacao/WIFI-TCP-Socket-client-EXT1)

Projeto que abre um socket entre um programa em python rodando no computador e o embarcado e possibilitando o controle dos LEDs da placa e a requisição do seu status.

Esse projeto possui dois softwares:

- `WIFI-TCP-Socket-client-EXT1`: firmware
- `python-socket-Client`: Programa em python a ser executado no PC

Deve seguir os mesmos passos do projeto 