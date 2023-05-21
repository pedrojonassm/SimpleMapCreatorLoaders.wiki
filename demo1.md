## Ideia de Jogo
A ideia deste game é  simples:
  Você está preso numa casa, apenas saia dela.

### Obviamente, não será tão simples.
Vamos colocar 2 NPC's dentro da casa, onde eles vão dificultar nossa saída.

A ideia não é matá-los, mas isso não está fora de cogitação, mas uma distração seria suficiente...

Se quisser ter uma ideia total, veja o jogo [aqui](https://github.com/pedrojonassm/SimpleMapCreatorLoaders/tree/demo1), nessa branch

Bem, vamos começar pelo mapa.

# Criação do Mapa
Primeiramente vamos construir uma casa, com uma porta que ficará trancada.
No caso, vou deixar a porta aberta e deixar o jogador do lado de fora, ele será tentado a entrar na casa, e quando entrar irá fechar a porta sozinho.
![image](https://github.com/pedrojonassm/SimpleMapCreatorLoaders/assets/44103255/71ed2db8-32dc-44e0-8537-67be89af3f08)

Para fazer isso precisamos criar alguns sprites múltiplos, para mudar o mapa conforme o decorrer de eventos, colocar sprites multiplos na porta para que ela feche e, como pode ver na imagem acima, temos 2 camas, 1 porco, 1 alavanca e 1 anêmona, eles também terão sprites multiplos.
![image](https://github.com/pedrojonassm/SimpleMapCreatorLoaders/assets/44103255/1636b41a-a360-495a-bd66-89cb6edb778d)

## Plano de eventos

A ideia é seguir a ordem:
1. quebrar o porco
2. Matar a anênoma
3. subir a escada (a chave está lá em cima)
4. abrir a porta
5. fugir

Mas para garantir essa ordem de eventos, precisamos adicionar as propriedades para evitar interações fora de ordem.

## Propriedades
Nas propriedades, temos o `Solid` que representa paredes, o próprio criador de maps entende isso quando o valor é 1 ou true, nesse caso na `porta`, vamos colocar o valor de `conjuntoNot=0`. O Criador de mapas não entenderá isso como parede, isso colocaremos no código do jogo.

Pretendemos spawnar alguns NPC's, colocarei 2 no mapa, então vamos adicionar uma nova propriedade chamada `NPC` e colocar 2 cantos no mapa para eles spawnarem. No mapa eu coloquei 2 camas e colocarei uma propriedade em cada cama, com a da direita sendo o valor `Monika` e no da esquerda `Sebastião`, quando o mapa for carregado, eles farão os NPC's aparecerem.

Agora vamos seguir a ordem dos eventos, criando uma propriedade chamada `evento`, e vamos seguir de trás pra frente:

1. Na Alavanca, vamos colocar um evento chamado CallMonika, onde:

  a) Caso Monika esteja acordada, ela irá até o jogador e falará pra ele não mexer na alavanca, sob hipótese alguma

  b) se ela tiver dormindo na cama, o chão mudará o sprite, para a alavanca ativada. `Honestamente não sei o que fazer quando ela for ativada, mas vou deixar pronto aqui`

2. Na anêmona vamos colocar um evento chamado `CallSebastiao`

  a) Caso Sebastião esteja acordado, ele virá até o jogador impedido que ele toque na anêmona e nada muda
 
  b) Já se ele tiver dormindo, a anêmona vai parar de se mexer, que é o segundo conjunto de sprites que coloquei. A monika também irá para o jogador reclamar que ele matou a anêmona, então ficará triste e irá dormir na cama.

3. No porco, vamos adicionar o evento `quebrarPorco`

  a) Ambos Monika e Sebastião irão para perto do porco e conversarão sobre ele estar quebrado, após isso Sebastião irá para a cama dormir

4. Na frente da porta, do lado de dentro, adicionar a propriedade `trancarPorta`
 
  a) Quando o jogador passar por cima, a porta irá fechar, impedindo assim a movimentação

5. Na escada, vamos colocar uma propriedade `Solid` com o valor `Monika`

  a) Quando  a monika tiver  acordada, se o jogador tentar subir a escada, a Monika vai até o jogador impedir

6. No segundo andar, adicionar uma propriedade `evento` com valor `destrancarPorta`

  a) Quando o jogador passar por cima ou interagir com o chão, a chave irá sumir, e agora o jogador pode abrir a porta

7. Por fim, na frente da porta, do lado de fora uma propriedade `evento` com valor `Fujir`

  a) O jogador irá falar alguma coisa quando passar por cima, algo como: "Devia ter ouvido a mãe e não ter entrado em lugares estranhos"

Com o passo a passo em mente, vamos por a mão na massa. Para isso, vamos baixar o projeto base na branch main, com alguns recursos prontos e já podendo carregar o mapa.

# Mão na massa

## Carregando itens para o simplemapLoader

### Mundo
Na pasta do projeto, dentro de `res/` existe uma pasta chamada mundos, vamos colocar o mundo exportado lá.
Depois, vamos na classe `SalvarCarregar` e mudar o valor da variável `startWorldName` para o nome da pasta colocado lá.

Com isso, agoora é possível executar e entrar no mapa que  foi criado

### Sprites dos player
Antes dde mais nada, vamos começar com os sprites das pessoas, pesquisando aqui na net encontrei [esses](https://opengameart.org/content/antifareas-rpg-sprite-set-1-enlarged-w-transparent-background-fixed) sprites que acredito encaixar perfeitamente com o que quero, visto que todos seguem o mesmo padrão de tamanho e tem a mesma quantidade de sprites.

Vamos criar uma pasta ao lado dos mundos e exportar os sprites baixados lá. Vou chamar a pasta de `personagens`.