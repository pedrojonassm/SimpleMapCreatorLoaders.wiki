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

Depois vou lá na classe `SalvarCarregar` e adicionar um aArquivoPersonagens ao lado de `aArquivoMundos` e criar o Arquivo lá no construtor logo após o arquivo dos mundos ser criado.
`aArquivoPersonagens = new File(URLDecoder.decode(getClass().getResource("/personagens").getFile(), "UTF-8"));`

Dessa forma ficou assim:

```java
public static File aArquivoMundos, aArquivoPersonagens;

public SalvarCarregar() {
	try {
		aArquivoMundos = new File(URLDecoder.decode(getClass().getResource("/mundos").getFile(), "UTF-8"));
		aArquivoPersonagens = new File(URLDecoder.decode(getClass().getResource("/personagens").getFile(), "UTF-8"));
		if (aArquivoMundos.exists()) {
			mundosDisponiveis = listFoldersInFolder(aArquivoMundos);
		} else {
			mundosDisponiveis = new ArrayList<>();
		}
	} catch (UnsupportedEncodingException e) {
		e.printStackTrace();
	}
}
```

A  partir de agora temos acesso a pasta onde estão as imagens dos personagens, mas como vamos acessá-los? Para isso precisamos ir na classe `Entity`.

Essa classse será a classe principal para todos os... digamos que seres vivos do nosso jogo. Podem ver que até ela contem código nela e é responsável pela movimentação de si mesma com base se a entidadde deseja ir para cima, baixo, esquerda ou direita.

Bem, para ter uma imagem, precisamos de um lugar para salvá-la, então vamos adicionar um Array de BufferedImage na classe, que conterá os sprites, e, para contermos uma animação, vamos adicionar uma variavel para saber qual dos sprites no Array devemos desenhar. 

	protected BufferedImage[] sprites;
	protected int spriteADesenhar, animationTime, maxAnimationTime;

`animationTime` e `maxAnimationTime`? Eles não são obrigatórios, mas fazemm a total diferença. O jogo roda a 60FPS definido lá na classe `SimpleMapLoader`, quando formos animar, não queremos que a animação pareça rápido demais, então colocamos esses dois para para que o sprite permaneça por mais de 1 tick.

No construtor da classe vamos definir spriteADesenhar e animationTime iguais a 0 e maxAnimationTime = 5, e vamos lá na função tick() para realizar a animação do personagem. Colocarei no final da função, logo antes da chamada da colidindo_com_escada();
```java
if (sprites != null)
	if (++animationTime >= maxAnimationTime) {
		if (++spriteADesenhar >= sprites.length)
		spriteADesenhar = 0;
		animationTime = 0;
	}
```

Por fim, na função de renderização `public void render(Graphics prGraphics)` iremos fazer o sprite ser desenhado
```java
public void render(Graphics prGraphics) {
	Tile lTileAcima = World.pegar_chao(x, y, z + 1);
	if (z == SimpleMapLoader.player.getZ()
			&& (lTileAcima == null || lTileAcima.getZ() >= World.maxRenderingZ || !lTileAcima.tem_sprites())) {
		if (sprites == null || spriteADesenhar >= sprites.length) {
			prGraphics.setColor(Color.WHITE);
			prGraphics.fillRect(x - Camera.x, y - Camera.y, SimpleMapLoader.TileSize, SimpleMapLoader.TileSize);
		} else {
			prGraphics.setColor(Color.WHITE);
			if (forceRenderSize)
				prGraphics.drawImage(sprites[spriteADesenhar], x - Camera.x, y - Camera.y, SimpleMapLoader.TileSize,
						SimpleMapLoader.TileSize, null);
			else
				prGraphics.drawImage(sprites[spriteADesenhar], x - Camera.x, y - Camera.y, null);
		}
	}
}
```

Agora, se executarmos o jogo, continuaremos sendo um quadrado branco, isso porque não importamos os sprites para o player, para isso vamos ter que escolher  uma das imagens, eu escolhi essa para ser a do jogador, vamos adiciona-la dentro da pasta dos personagens e carregá-la lá na classe do Player:

![player](https://github.com/pedrojonassm/SimpleMapCreatorLoaders/assets/44103255/6b201376-3298-4610-8d91-5cddb0a89425)

No construtor do Player, vamos adicionar o seguinte:
```java
if (SalvarCarregar.aArquivoPersonagens != null && SalvarCarregar.aArquivoPersonagens.exists()) {
	File lImagem = new File(SalvarCarregar.aArquivoPersonagens, "player.png");
	if (lImagem.exists()) {
		Spritesheet lSpritesheet = new Spritesheet(lImagem, 12, 32, 36, "Player");
		sprites = lSpritesheet.get_x_sprites(lSpritesheet.getTotalSprites());
	}
	forceRenderSize = true;
	minSpriteAnimation = maxSpriteAnimation = 1;
}
```

`forceRenderSize = true` ? O tamanho de cada tile no chão desse mapa é de 64/64, os sprites que escolhi são de 32/36. Lá na função de render, verificamos se é para forcar a renderização, e se for, forçamos o tamanho para 64/64. É mais bonito visualmente.

`minSpriteAnimation = maxSpriteAnimation = 1` ? Acredite em mim, ocê vai entender jajá

Nós passamos a quantidade de sprites existentes ao criar o SpriteSheet (no caso, são 12) então pegamos os sprites atravez da função `get_x_sprites()`.
E agora sim, quando iniciamos o jogo, não somos mais um quadrado branco... só estamos girando sem parar. Isso é porque não definimos isso mesmo, mas pra isso vamos precisar melhorar mais coisas na Entity, então vamos lá.

Lembra onde adicionamos o animationTime e o maxAnimationTime? Vamos adicionar agora `minSpriteAnimation` e `maxSpriteAnimation` e no construtor, instanciá-los com valores iguais a 0.

Após isso, vamos mudar a função que utilizamos para mudar a animação e fazer ela verificar e receber os novos valores.
```java
if (sprites != null)
	if (++animationTime >= maxAnimationTime) {
		if (spriteADesenhar < minSpriteAnimation || ++spriteADesenhar > maxSpriteAnimation)
			spriteADesenhar = minSpriteAnimation;
		animationTime = 0;
}
```
E vamos mexer numa função nova que, atualmente, está vazia, a função `changeAnimation()`
```java
public void changeAnimation() {
	if (vertical == 1) { // baixo
		minSpriteAnimation = 6;
		maxSpriteAnimation = 8;
	} else if (vertical == -1) { // cima
		minSpriteAnimation = 0;
		maxSpriteAnimation = 2;
	}
	if (horizontal == 1) { // direita
		minSpriteAnimation = 3;
		maxSpriteAnimation = 5;
	} else if (horizontal == -1) { // esquerda
		minSpriteAnimation = 9;
		maxSpriteAnimation = 11;
	}
}
```
Por fim, vamos voltar para a função `tick()` e logo antes encerrar a movimentação, onde sqm_alvo = null, vamos  definir o min e o max como o mesmo valor, mas o sprite parado da direção dele... Acredito que olhando a imagem dê para entender, basicamente quando estivermos indo pra direita, queremos que a animação cicle entre os sprites 3 e 5 e quando parar, queremos que ela fixe no sprite 4, ou seja, `(minSpriteAnimation + maxSpriteAnimation)/2`.

Entendeu agora porque minSpriteAnimation = maxSpriteAnimation = 1 ?
```java
minSpriteAnimation = (minSpriteAnimation + maxSpriteAnimation)/2;
maxSpriteAnimation = minSpriteAnimation;
```
### Os NPC's