As seguintes entregas deverão ser apresentadas/ realizadas nas aulas de segunda feira e servem para guiar o grupo no desenvolvimento do projeto.  

---------

## Aula estúdio 1 - 18/2

Apresentação do projeto, alunos devem formar grupos (de até três) e escolher entre uma vending machine ou controle remoto. Devem preencher em sala o CANVAS de [Descrição de Projeto](https://github.com/Insper/ComputacaoEmbarcada/blob/master/Projeto%201/Handout%20descricao%20Projeto.pdf).

----------

## Aula estúdio 2  - 25/3

Vamos agora inicializar o repositório do projeto e começar a trabalhar com a interface de comunicação. Para isso, cada grupo deve:

- [ ] Criar um repositório git (github/gitlab)
    - Inserir todos do grupo como colaboradores 
- [ ] Copiar para esse repositório um dos demos de comunicação (de acordo com o projeto)
- [ ] Executar o demo
- [ ] Entender o demo
- [ ] Criar um projeto no [HackaDay](https://hackaday.io)
    - Preencher o projeto com a ideia
- [ ] Preencher o [formulário](https://goo.gl/forms/xiQ9N38VDkElyrH13)


São dois os demos de comunicação: [Vending Machine](https://github.com/Insper/SAME70-examples/tree/master/Comunicacao/HM10-Vending-Machine-Example) e [Controle](https://github.com/Insper/SAME70-examples/tree/master/Comunicacao/HC05-Controle-Exemplo). Cada demo possui um exemplo de firmware (SAME70) e aplicação (software windows/ app android). Os exemplos são bem similares salvo a versão do protocolo blt utilizado. A vending machine utiliza o bluetooth 4.0 (módulo HC10) e o controle o bluetooth 3.0 (módulo HC05/HC06).

A escolha pelo 3.0 no caso do controle se deu pois a stack do bluetooth 4.0 ainda não está totalmente resolvida no windows e tivemos dificuldade em criar um programa em python que a utilizasse.

#### Para entregar

Cada grupo deve ao longo da semana fazer uma visita no Lab. de Arquitetura de Computadores e junto com o Marco Mello preencher um documento na qual especifica os módulos que serão usados para 'ler' as entradas e acionar as 'saídas'. Esse documento deve ser apresentando na próxima aula estúdio de projeto.