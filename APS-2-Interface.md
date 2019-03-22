![](imgs/APS-2/lavaroupas1.jpg)

- **Data: Até 12/4**

> Não pode repetir a mesma dupla!

Uma interface para uma máquina de lavar roupa.

# Descrição

O marketing de uma empresa de linha branca decidiu modernizar a interface de uma de suas máquinas de lavar roupas. Vocês serão os responsáveis pela criação desse protótipo. Para isso será necessário interpretar os requisitos de marketing e de engenharia para criar uma interface que satisfaz as duas pontas. 

## Marketing

A galera de marketing disponibilizou alguns cenários de uso da máquina de lavar roupas, vocês devem projetar a interface pensando ao menos nesses usos.

### Cenário 1

<img align="left" width="81" height="121" src="https://images.pexels.com/photos/697509/pexels-photo-697509.jpeg?cs=srgb&dl=adult-athlete-business-697509.jpg&fm=jpg"> Joaquim chega em casa e seu filho de 1 ano já pede colo, quando passa pela lavanderia vê uma pilha de roupas em cima da máquina e resolve colocar uma parte para lavar (como o bebê está sem roupa, decide por lavar as roupas dele). Com o bebê no colo, separa as roupas e as coloca dentro da máquina, adiciona sabão e amaciante, seleciona o ciclo Lavagem Diária e liga a máquina. Sai da lavanderia para fazer outra coisa da vida.

Enquanto a máquina está lavando, sua filhinha de três anos resolve brincar com a máquina, apertando todos os botões possíveis e imaginários ao mesmo tempo e tentando abrir a porta de qualquer forma (querendo pegar o sabão e as bolinhas de dentro da máquina). 

Como já está acostumado com isso, foi até a máquina e ativou a trava de segurança (que bloqueia o painel) e está tranquilo com a filha brincando na máquina.


### Cenário 2

(deve propor uma solução)

<img align="left" width="81" height="121" src="https://images.pexels.com/photos/997472/pexels-photo-997472.jpeg?cs=srgb&dl=adult-boy-eyes-997472.jpg&fm=jpg"> Pedro desce do seu apartamento para a lavanderia compartilhada do prédio. Chegando lá repara que todas as máquinas já estão em uso e que os donos das roupas subiram para seus apartamentos. Ele decide sentar em uma cadeira e esperar um pouco na esperança que alguma lavagem já esteja por acabar (as máquinas não exibem o tempo até finalizar).

Depois de esperar por mais que queria (30 min), uma das lavagens enfim acabou, mas nada do dono das roupas. Depois de esperar por mais um tempinho e já de saco cheio, resolve tirar as roupas da máquina e colocar ('jogar') em um canto. 

Seleciona o ciclo que o agrade e como não faz ideia do tempo que irá levar a lavagem, sobre para o seu apartamento para tirar um cochilo (dormindo mais que de deveria) e acorda bravo no dia seguinte que suas roupas vão estar fedendo. 

### Cenário 3

<img align="left" width="88" height="63" src="https://images.pexels.com/photos/1537004/pexels-photo-1537004.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=750&w=1260"> Vó Hilda, contra sua vontade, foi forçada a trocar de máquina de lavar roupas após a sua praticamente desmontar de tanto uso. Com a nova máquina instalada pelo técnico, coloca as roupas e os produtos de limpeza dentro da máquina e cicla pelos modos de lavagem até encontrar uma opção que a agrade (passa varias vezes por todos os modos até decidir qual irá usar). Como tem dificuldade de leitura repara nos icones para entender a configuração que mais a agrada. 

Tenta ligar a máquina, mas a mesma informa que a porta está aberta, com tantas coisas novas esqueceu dessa parte, fecha a porta e inicia a lavagem. Após alguns minutos volta para verificar se a lavagem já acabou, tenta abrir a porta da máquina (ela está ligada! a máquina nova é muito silenciosa) mas não consegue. Repara que o painel informa que a lavagem está em progresso, volta a ler seu livro.

### (rubrica B) Cenário 4

<img align="left" width="81" height="121" src="https://images.pexels.com/photos/1991468/pexels-photo-1991468.jpeg?cs=srgb&dl=beard-cap-colorful-sunglasses-1991468.jpg&fm=jpg"> Jan vai lavar as suas roupas que utiliza para trabalhar, tem muito carinho por elas. Separa as roupas coloridas das claras e as coloca na máquina. Seleciona o modo de lavagem customizado e configura a máquina para operar com 2 enxágues, temperatura de 45 graus C, centrifugação em 800 RPM (não quer estragar suas roupas) e ativa o `bubble` e não seleciona a lavagem pesada (é praticamente um alquimista!).

## Engenharia

Os engenheiros dessa empresa querem porque querem que vocês já desenvolvam o protótipo com a estrutura de código padrão que eles já possuem, e que serve como configuração dos menus de todas as máquinas da empresa. Vocês não vão conseguir fugir disso! E terão que usar essa estrutura de código.

Verificar pasta no repositório [`ComputacaoEmbarcada/APS-2/`](https://github.com/Insper/ComputacaoEmbarcada/tree/master/APS-2) onde dois arquivos foram disponibilizados: `main.c` (exemplo de como usar o `.h`) e o `maquina1.h` (que possui informações dos ciclos). 

No `maquina.h` é criado uma struct para armazenar as informações de cada modo de configuração disponível: 

```c

struct ciclo{
  char nome[32];           // nome do ciclo, para ser exibido
  int  enxagueTempo;       // tempo que fica em cada enxague
  int  enxagueQnt;         // quantidade de enxagues
  int  centrifugacaoRPM;   // velocidade da centrifugacao
  int  centrifugacaoTempo; // tempo que centrifuga
  char heavy;              // modo pesado de lavagem (adiciona 20% nos tempos)
  char bubblesOn;          // smart bubbles on (???)
  t_ciclo *previous;
  t_ciclo *next;
};
```

A máquina que vocês terão que controlar deve possuir as seguintes interfaces:

- Entradas/Saídas (digitais) da máquina:
    - (in) Porta aberta/fechada
    - (out) Acionamento motor
    - (out) Acionamento válvula água
    - (out) Tranca Porta
    - (out) Alarme sonoro 

## Marketing e Engenharia

As duas equipes chegaram em um consenso quanto a essa nova interface: deve ser implementada com um `LCD touch`. Isso irá padronizar a interface entre diversas máquinas e facilitar o desenvolvimento de novos produtos. 

# Entrega

A entrega final deverá ser uma interface que possibilite a um usuário usar uma máquina de lavar roupa e que deve satisfazer os cenários do marketing e respeitar as restrições de engenharia. Isso irá padronizar a interface entre diversas máquinas e facilitar o desenvolvimento de novos produtos. 

Vocês devem apresentar junto com o projeto (código) um vídeo simulando os cenários de uso.

## Rubrica



- A+
   - Possibilita usuário salvar configuração customizada (cenário `#4`) mesmo após perda de energia.

- A
   - Satisfaz cenário `#4`
      - possibilita usuário salvar customização

- B 
   - (um item)
       - Cria dinamicamente o menu com base no arquivo `.h`
       - Interface possui animações 
   - (obrigatório)
       - Todos issues que forem abertos no feedback devem ser resolvidos (com aprovação de um professor)
 
- C
    - Satisfaz cenários `#1`, `#2` e `#3`
    - Interface *LCD touch*
    - Lê e aciona interfaces da máquina
- D
    - um da rubrica C item faltando/ errado
- I
    - mais de dois itens da rubrica C faltando/ errado


# Inspirações 


![](imgs/APS-2/lavaroupas2.jpg)

![](imgs/APS-2/lavaroupas3.jpg)

![](imgs/APS-2/lavaroupas4.jpg)

![](imgs/APS-2/lavaroupas5.jpg)

![](imgs/APS-2/lavaroupas6.jpg)

![](imgs/APS-2/lavaroupas7.jpg)

![](imgs/APS-2/lavaroupas8.png)

