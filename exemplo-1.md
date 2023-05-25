## Ideia de Jogo
A ideia deste game é  simples:
  Você está preso numa casa, apenas saia dela.

### Obviamente, não será tão simples.
Vamos colocar 2 NPC's dentro da casa, onde eles vão dificultar nossa saída.

A ideia não é matá-los, mas isso não está fora de cogitação, mas uma distração seria suficiente...

Se quiser ter uma ideia geraal, veja o jogo [aqui](https://github.com/pedrojonassm/SimpleMapCreatorLoaders/tree/demo1), nessa branch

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

Com o passo a passo em mente, vamos por a mão na massa. Para isso, vamos baixar o projeto base na branch main, com alguns recursos prontos e já podendo carregar o mapa que chamei de [Castelo](https://github.com/pedrojonassm/SimpleMapCreatorLoaders/files/11564755/Castelo.zip).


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
boolean contemChave;

public Player(int x, int y, int z) {
	super(x, y, z);

	if (SalvarCarregar.aArquivoPersonagens != null && SalvarCarregar.aArquivoPersonagens.exists()) {
		File lImagem = new File(SalvarCarregar.aArquivoPersonagens, "player.png");
		if (lImagem.exists()) {
			Spritesheet lSpritesheet = new Spritesheet(lImagem, 12, 32, 36, "Player");
			sprites = lSpritesheet.get_x_sprites(lSpritesheet.getTotalSprites());
		}
		forceRenderSize = true;
		spriteADesenhar = 1;
		contemChave = false;
	}
}

public boolean isContemChave() {
	return contemChave;
}

public void setContemChave(boolean contemChave) {
	this.contemChave = contemChave;
}
```

`forceRenderSize = true` ? O tamanho de cada tile no chão desse mapa é de 64/64, os sprites que escolhi são de 32/36. Lá na função de render, verificamos se é para forcar a renderização, e se for, forçamos o tamanho para 64/64. É mais bonito visualmente.

`minSpriteAnimation = maxSpriteAnimation = 1` ? Acredite em mim, ocê vai entender jajá.

`contemChave` ? Aqui foi adiantando já, lembra da chave que está no segundo andar, o player está ou não com ela?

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

Como dito na criação de Mapa, vamos ter 2 NPC's nesse jogo, o Sebastião e a Monika e como eles vão ser praticamente iguais, vamos criar uma classe geral chamada NPC, filha de Entity, vou colocar a classe em entities.allies, junto do Player.

Como criamos um Tile com a propriedade NPC onde ele será nascer e queremos que ele volte lá quando for dormir, devemos salvar o Tile no objeto. E queremos que o NPC ande aleatoriamente de vez em quando, então vamos fazer igual o animationTime, mas vamos chamar de `ticksDesdeUltimaMovimentacao`

```java
Tile aOrigem;

protected boolean aSleep;

int ticksDesdeUltimaMovimentacao;

public NPC(Tile prTile) {
	super(prTile.getX(), prTile.getY(), prTile.getZ());

	aOrigem = prTile;
	ticksDesdeUltimaMovimentacao = 0;
	aSleep = false;
}
```

já que estamos aqui, vamos criar a movimentação aleatória logo, utilizando o random estático dentro  da classe do SimpleMapLoader, deixarei aqui 2 métodos possívei, mas já avisso que utilizarei o segundo pois ele é mais igual nas direções, todas as direções tem uma chance igual de ocorrer, enquanto na primeira não.

```java
public void randomMoviment() {
	right = SimpleMapLoader.random.nextBoolean();
	if (!right)
		left = SimpleMapLoader.random.nextBoolean();

	up = SimpleMapLoader.random.nextBoolean();
	if (!up)
		down = SimpleMapLoader.random.nextBoolean();
}

protected void randomMoviment() {
	switch (SimpleMapLoader.random.nextInt(8)) {
	case 0:
		up = true;
		break;
	case 1:
		right = true;
		up = true;
		break;
	case 2:
		right = true;
		break;
	case 3:
		right = true;
		down = true;
		break;
	case 4:
		down = true;
		break;
	case 5:
		down = true;
		left = true;
		break;
	case 6:
		left = true;
		break;
	case 7:
		left = true;
		up = true;
		break;

	}
}
```

Por fim, vamos reescrever as funções tick e render, de forma a considerar se o NPC está dormindo ou não antes de fazer a movimentação. Também adicionarei um get da posição do tile da origem, e um get/Set do aSleep.

```java
@Override
public void tick() {
	// Definiremos aSleep = true quando ele for dormir, mas ele tem que ir para a cama ainda 
	if (!aSleep || Uteis.distancia(x, aOrigem.getX(), y, aOrigem.getY()) > 0) {
		ticksDesdeUltimaMovimentacao++;
		if (ticksDesdeUltimaMovimentacao > 180) {
			ticksDesdeUltimaMovimentacao = 0;
			if (SimpleMapLoader.podeNovaMovimentacao) {
				randomMoviment();
				changeAnimation();
			}
		}
		super.tick();
		if (sqm_alvo == null) {
			// Caso não tenhha pra onde ir, caso contrário ele se moverá infinitamente
			left = right = up = down = false;
		}
	}
}

@Override
public void render(Graphics prGraphics) {
	// Não queremos  que ele apareça quando estiver na cama (o proprio tile tem o sprite)
	if (!aSleep || Uteis.distancia(x, aOrigem.getX(), y, aOrigem.getY()) > 0)
		super.render(prGraphics);
}

public int obterPosOrigem() {
	return aOrigem.getaPos();
}

public boolean isSleep() {
	return aSleep;
}

public void setSleep(boolean prSleep) {
	this.aSleep = prSleep;
}
```

Com esse código feito, agora basta criar as classes dos NPC's especificos, para carregar os sprites e eles aparecerem no mundo.
Obviamente a classe não terá apenas isso, futuramente iremos editar essas classes para as conversas que terão durante o jogo, mas vamos logo com isso, criar 2 classes ao lado de NPC e Player.

```java
public class Sebastiao extends NPC {

	public Sebastiao(Tile prTile) {
		super(prTile);
		if (SalvarCarregar.aArquivoPersonagens != null && SalvarCarregar.aArquivoPersonagens.exists()) {
			File lImagem = new File(SalvarCarregar.aArquivoPersonagens, "Sebastiao.png");
			if (lImagem.exists()) {
				Spritesheet lSpritesheet = new Spritesheet(lImagem, 12, 32, 36, "Sebastiao");
				sprites = lSpritesheet.get_x_sprites(lSpritesheet.getTotalSprites());
			}
			forceRenderSize = true;
			spriteADesenhar = 1;
		}
	}
}
```

Como podem ver, eu já escolhi e renomeei as imagens para o Sebastião e para a Monika, e sim era possível criar uma função em Entity para carregas os sprites, mas acredito que dessa forma será mais compreensível

```java
public class Monika extends NPC {
	public Monika(Tile prTile) {
		super(prTile);
		if (SalvarCarregar.aArquivoPersonagens != null && SalvarCarregar.aArquivoPersonagens.exists()) {
			File lImagem = new File(SalvarCarregar.aArquivoPersonagens, "monika.png");
			if (lImagem.exists()) {
				Spritesheet lSpritesheet = new Spritesheet(lImagem, 12, 32, 36, "Monika");
				sprites = lSpritesheet.get_x_sprites(lSpritesheet.getTotalSprites());
			}
			forceRenderSize = true;
			spriteADesenhar = 1;
		}
	}
}
```

Agora vamos fazer eles nascerem, como terá 1 de cada, será facilitado indo no `SimpleMapCreator` e criando lá mesmo igual ao player, caso tivesse mais de um de cada NPC, apenas adicionariamos na lista de entidades e verificariamos se ele já foi adicionado através da função obterPosOrigem().

```java
public static Sebastiao sebastiao;
public static Monika monika;
```

E pra poder instanciar as entidades, vamos lá em `Tile` e mexer na função tick()

```java
@Override
public void tick() {
	if (aPropriedades != null && aPropriedades.containsKey("NPC")) {
		boolean lSummon = true;
		for (Entity iEntity : SimpleMapLoader.entities) {
			if (iEntity instanceof NPC && ((NPC) iEntity).obterPosOrigem() == aPos) {
				lSummon = false;
				break;
			}
		}
		if (lSummon) {
			if ("Sebastiao".contentEquals(aPropriedades.get("NPC").toString())) {
				SimpleMapLoader.sebastiao = new Sebastiao(this);
				SimpleMapLoader.entities.add(SimpleMapLoader.sebastiao);
				addPropriedade("contemEntidade", true);
			} else if ("Monika".contentEquals(aPropriedades.get("NPC").toString())) {
				SimpleMapLoader.monika = new Monika(this);
				SimpleMapLoader.entities.add(SimpleMapLoader.monika);
				addPropriedade("contemEntidade", true);
			}
		}

	}
}
```

E pronto, agora temos os Npc's andando tranquilamente

Caso os personagens estejam "andando" infinitamente quando andam pra parede (meu caso), deve ser porque você esqueceu de definir o minspriteAnimation e o maxspriteAnimation quando `sqm_alvo = null`, que no caso são em 2 lugares, quando termina a movimentação, e quando detecta uma paredde.

Outro detalhe, talvez voc6e note que os personagens as vezes entram no mesmo quadrado, é pra isso que adicionamos a propriedade `contemEntidade`, vamos na classe `Entity` e após finalizar a movimentação, antes de sqm_alvo = null, vamos adicionar a propriedade nele. e após definir o sqm_alvo, vamos pegar o tile que a entidade está em cima e remover essa propriedade

```java
@Override
public void tick() {
	if (sqm_alvo != null && sqm_alvo.getZ() == z
			&& Uteis.distancia(sqm_alvo.getX(), x, sqm_alvo.getY(), y) <= Uteis.modulo(speed + tile_speed)) {
		x = sqm_alvo.getX();
		y = sqm_alvo.getY();
		horizontal = vertical = 0;
		tile_speed = sqm_alvo.ModificadorVelocidade();
		if (tile_speed == speed)
			tile_speed--;
		if (aCaminho.size() > 0)
			aCaminho.remove(0);

		minSpriteAnimation = (minSpriteAnimation + maxSpriteAnimation) / 2;
		maxSpriteAnimation = minSpriteAnimation;

		sqm_alvo.addPropriedade("contemEntidade", true);

		sqm_alvo = null;
	} else if (sqm_alvo == null) {
		if (aCaminho.size() > 0) {
			sqm_alvo = aCaminho.get(0);
			if (sqm_alvo.getX() > getX())
				horizontal = 1;
			else if (sqm_alvo.getX() < getX())
				horizontal = -1;
			else
				horizontal = 0;
			if (sqm_alvo.getY() > getY())
				vertical = 1;
			else if (sqm_alvo.getY() < getY())
				vertical = -1;
			else
				vertical = 0;
		} else {
			if (SimpleMapLoader.podeNovaMovimentacao) {
				if (left) {
					if (x - SimpleMapLoader.TileSize >= 0)
						horizontal = -1;

				} else if (right) {

					if (x + SimpleMapLoader.TileSize < World.WIDTH * SimpleMapLoader.TileSize)
						horizontal = 1;

				} else {
					horizontal = 0;
				}
				if (up) {

					if (y - SimpleMapLoader.TileSize >= 0)
						vertical = -1;

				} else if (down) {

					if (y + SimpleMapLoader.TileSize < World.HEIGHT * SimpleMapLoader.TileSize)
						vertical = 1;

				} else {
					vertical = 0;
				}
			}
		}
		changeAnimation();
		if ((horizontal != 0 || vertical != 0) && !aBloqueadoMovimentacao) {
			boolean lInverteuVelocidade = false;
			if (speed + tile_speed < 0) {
				lInverteuVelocidade = true;
				horizontal *= -1;
				vertical *= -1;
			}

			sqm_alvo = World.pegar_chao(World.calcular_pos(x + SimpleMapLoader.TileSize * horizontal,
					y + SimpleMapLoader.TileSize * vertical, z));

			if (sqm_alvo != null) {
				if ((this instanceof Player) ? sqm_alvo.playerSolid() : sqm_alvo.Solid()) {
					if (aCaminho.size() > 0)
						aCaminho.clear();
					sqm_alvo = null;
					minSpriteAnimation = (minSpriteAnimation + maxSpriteAnimation) / 2;
					maxSpriteAnimation = minSpriteAnimation;
				}

				else if (Uteis.distancia(sqm_alvo.getX(), x, sqm_alvo.getY(), y) <= speed * 3
						+ Uteis.modulo(tile_speed) * 2)
					aBloqueadoMovimentacao = true;
			}
			if (lInverteuVelocidade) {
				horizontal *= -1;
				vertical *= -1;
			}
			if (sqm_alvo != null) {
				Tile lTile = World.pegar_chao(x, y, z);
				if (lTile != null)
					lTile.removePropriedade("contemEntidade");
			}
		}
	} else {
		x += (speed + tile_speed) * horizontal;
		y += (speed + tile_speed) * vertical;
	}

	if (sprites != null)
		if (++animationTime >= maxAnimationTime) {
			if (spriteADesenhar < minSpriteAnimation || ++spriteADesenhar > maxSpriteAnimation)
				spriteADesenhar = minSpriteAnimation;
			animationTime = 0;
		}

	colidindo_com_escada();
}
```

Vamos ter que mudar levemente o algoritmo do `AStar`, no findPath, se não for o player, vamos remover essa propriedade antes de chamar o findPath e depois re-adicionar da mesma forma. Esse algoritmo é o que é utilizado quando clicamos para andar, que ele encontra o melhor caminho e vai para tal lugar.

```java
public static ArrayList<Tile> findPath(Tile start, Tile end, boolean isPlayer) {
	start.removePropriedade("contemEntidade");
	boolean lContem = false;
	if (!isPlayer && end.getaPropriedades() != null && end.getaPropriedades().containsKey("contemEntidade")) {
		end.removePropriedade("contemEntidade");
		lContem = true;
	}
	if (((!isPlayer && end.Solid()) || (isPlayer && end.playerSolid())))
		return new ArrayList<>();
	List<Node> lCoNodes = findPath(new Vector2i(start.getX(), start.getY(), start.getZ()),
			new Vector2i(end.getX(), end.getY(), end.getZ()), isPlayer);

	if (lContem)
		end.addPropriedade("contemEntidade", true);
	if (lCoNodes == null || lCoNodes.size() == 0)
		return new ArrayList<>();
	else {
		ArrayList<Tile> lRetorno = new ArrayList<>();
		Node lNode = lCoNodes.get(0);
		Tile lTile = null;
		while (lNode != null) {
			lTile = World.pegar_chao(lNode.tile.x, lNode.tile.y, lNode.tile.z);
			lRetorno.add(0, lTile);
			lNode = lNode.parent;
		}
		return lRetorno;
	}
}
```

Por fim, vamos voltar para a classe `Tile` e modificar a função Solid, de forma a verificar também se além de Solid, contem uma entidade ali, vamos aproveitar que estamos aqui e verificar se o Solid não é a escada, onde coloquei Solid = Monika

```java
public boolean Solid() {
	if (aPropriedades == null || (getPropriedade("Solid") == null && getPropriedade("contemEntidade") == null))
		return false;
	try {
		if (getPropriedade("Solid") != null) {
			if (getPropriedade("Solid").toString().startsWith("ConjuntoNot=")) {
				if (getPosicao_Conjunto() != Integer.parseInt(getPropriedade("Solid").toString().split("=")[1]))
					return true;
			} else if (getPropriedade("Solid").toString().startsWith("Conjunto=")) {
				if (getPosicao_Conjunto() == Integer.parseInt(getPropriedade("Solid").toString().split("=")[1]))
					return true;
			} else if (Boolean.valueOf(getPropriedade("Solid").toString())
					|| Integer.parseInt(getPropriedade("Solid").toString()) == 1)
				return true;
		}
		if (getPropriedade("contemEntidade") != null) {
			if (Boolean.valueOf(getPropriedade("contemEntidade").toString()))
				return true;
		}

	} catch (Exception e) {
	}
	return false;
}

public boolean playerSolid() {
	if (aPropriedades == null || (getPropriedade("Solid") == null && getPropriedade("contemEntidade") == null))
		return false;
	if (getPropriedade("Solid") != null && "Monika".contentEquals(getPropriedade("Solid").toString()) && !SimpleMapLoader.monika.isSleep())
		return true;
	if (Solid())
		return true;
	return false;
}
```

### Eventos

Vamos falar dos eventos. Lá no `Tile` existe uma função chamada `dispararEventos()`, lembra das propriedades que falamos que iríamos colocar no mapa? É aqui que vamos utilizar eles. Mas antes, vamos lá no SimpleMapload, onde chama a função e fazer uma verificação antes, verificando se o jogador está a 1 Tile de distância.

```java
Tile lTile = World.tiles[aPos];
if (lTile != null) {
	if (lTile.getaPropriedades() != null && Uteis.distancia(lTile.getX() + SimpleMapLoader.TileSize / 2,
			SimpleMapLoader.player.getX() + SimpleMapLoader.TileSize / 2,
			lTile.getY() + SimpleMapLoader.TileSize / 2,
			SimpleMapLoader.player.getY() + SimpleMapLoader.TileSize / 2) <= SimpleMapLoader.TileSize
					* 1.5) {
		lTile.dispararEventos();
	}
}
```

Agora que garantimos que o jogador está perto o suficiente do Tile para interagir, podemos disparar os eventos, basicamente todos os eventos vão fazer os jogadores irem para perto do jogador e falar algo a ele, e enquanto tiverem andando e não terminarem de falar, nada mais poderá se mexer... Mas pera, está falando as falas, correto?

Então antes, vamos criar uma nova classe chamada `Talks`, e jogar algumas falas nela, criarei ela dentro de graficos, pois pra mim faz sentido estar lá
```java
public class Talks {
	public static final String sebastiao = "Sebastiao", monika = "Monika", player = "Player",
			namePorcoQuebrou = "porcoQuebrou", nameMatouAnemona = "matouAnemona", nameMexeuAlavanca = "mexeuAlavanca",
			nameMexeuAnemona = "mexeuAnemona", nameTentarSubirEscada = "tentarSubirEscada";
	public static final String[] porcoQuebrou = { sebastiao, "Meu porquinho...", player, "Foi sem querer", monika,
			"Tudo bem...", "Tenho certeza que ele nãoia durar muito mesmo", sebastiao, "...", "Vou dormir", player,
			"..." };
	public static final String[] matouAnemona = { player, "Ela é linda...", "Ela se move", "para...", "E volta", monika,
			"Não...", "Ela não para", "Muito menos volta" };
	public static final String[] mexeuAnemona = { player, "O que é isso?", "Parece uma anênoma...", "Mas fora do mar",
			sebastiao, "Não...", "Não é uma planta viva", "...", "É complicado de explicar" };

	public static final String[] mexeuAlavanca = { player, "O que isso faz?",
			"Parece ser algum tipo de mecanismo antigo...", "bem antigo", monika, "Não mecha nisso...",
			"Sob hipótise alguma", player, "...", "Ok!", "Perdão" };
	public static final String[] FinishGame = { player, "É", "Devia ter ouvido a mamãe",
			"E não ter entrado em lugares estranhos" };
	public static final String[] tentarSubirEscada = { monika, "Sobe lá não", "Fica aqui com a gente", player, "...",
			monika, "por favor?" };

	public static HashMap<String, String[]> generate() {

		HashMap<String, String[]> lHashmap = new HashMap<>();
		lHashmap.put(namePorcoQuebrou, porcoQuebrou);
		lHashmap.put(nameMatouAnemona, matouAnemona);
		lHashmap.put(nameMexeuAlavanca, mexeuAlavanca);
		lHashmap.put(nameMexeuAnemona, mexeuAnemona);
		lHashmap.put(nameTentarSubirEscada, tentarSubirEscada);
		return lHashmap;
	}

}
```

Essa classe é uma classe apenas para conter as falas, e funcionará da seguinte forma:

1. Cada listade String é uma conversa, e deve começar pelo nome de quem deve falar, Monika, Player ou Sebastiao.
2. Quando mudar quem fala, as letras devem mudar de cor, para sinalizar quem está falando (Monika = rosa, Sebastião = verde, Player = branco)
3. Cada clique do mouse ou a cada x segundos a conversa irá fluir, indo de fala em fala, e quando finalizar algo irá acontecer
4. Enquanto alguem estiver falando, nenhuma entidade conseguirá se mover

Bom, para executar isso, nós precisaremos de outra classe, para isso vamos criar a `BallonTalk`, onde ela cuidará disso para nós

```java
public class BallonTalk implements tickRender {

	Entity falando; // quem está falando
	String[] falas; // Conversa
	int fala; // falas[fala] = fala atual
	public ArrayList<Runnable> executarAposFalar; // Recebe uma função como parâmetro
	public static HashMap<String, String[]> allTalks;

	int ticksPorximaFala;

	public BallonTalk() {
		allTalks = Talks.generate();

		ticksPorximaFala = 0;
		fala = -1; // -1 simboliza que n tem falas
		executarAposFalar = new ArrayList<>();
	}

	@Override
	public void tick() {
		if (falas != null && falas.length > fala) {
			if (++ticksPorximaFala > 300) { // 300/60 = 5 segundos
				next();

			}
		}

	}

	@Override
	public void render(Graphics prGraphics) {
		if (falas != null && falas.length > 0) {
			prGraphics.setFont(prGraphics.getFont().deriveFont(22f));
			if (falando instanceof Monika)
				prGraphics.setColor(Color.PINK);
			if (falando instanceof Sebastiao)
				prGraphics.setColor(Color.GREEN);
			if (falando instanceof Player)
				prGraphics.setColor(Color.WHITE);
			int stringWidth = prGraphics.getFontMetrics().stringWidth(falas[fala]);
			prGraphics.drawString(falas[fala],
					falando.getX() + SimpleMapLoader.TileSize / 2 - Camera.x - stringWidth / 2,
					falando.getY() - Camera.y);
		}
	}

	public String[] getFalas() {
		return falas;
	}

	public void setFalas(String[] falas) {
		this.falas = falas;
	}

	public void adicionarAcaoAposFalar(Runnable prRunnable) {
		executarAposFalar.add(prRunnable);
	}

	public void next() {
		ticksPorximaFala = 0;
		fala++;
		if (fala >= falas.length) {
			fala = -1;
			ticksPorximaFala = 0;
			falas = null;
			while (executarAposFalar.size() > 0) {
				executarAposFalar.get(0).run();
				executarAposFalar.remove(0);
			}
		} else {
			if (Talks.sebastiao.contentEquals(falas[fala])) {
				falando = SimpleMapLoader.sebastiao;
				next();
			} else if (Talks.monika.contentEquals(falas[fala])) {
				falando = SimpleMapLoader.monika;
				next();
			} else if (Talks.player.contentEquals(falas[fala])) {
				falando = SimpleMapLoader.player;
				next();
			}
		}

	}

	public boolean contemFalas() {
		if (falas != null && fala < falas.length)
			return true;

		return false;
	}

}
```

E obviamente, vamos instanciar a nova classe dentro da Ui, de forma estática, chamar o tick e Render do BallonTalk dentro da propria Ui e, obviamente, quando clicar, se tiver falas, pular pra próxima fala.

```java

public static BallonTalk aBallonTalk;

public Ui() {
	cliqueUi = false;
	mostrar = true;
	renderizarDepois = new ArrayList<>();
	aBallonTalk = new BallonTalk();
}

public void render(Graphics g) {
	g.setColor(Color.white);

	if (renderizarDepois.size() > 0) {

		for (Runnable iRunnable : renderizarDepois) {
			try {
				iRunnable.run();
			} catch (Exception e) {
			}

		}

		renderizarDepois.clear();
	}
	
	aBallonTalk.render(g);

	g.setColor(Color.white);
}

public boolean clicou(int x, int y) {
	if (aBallonTalk.contemFalas()) {
		aBallonTalk.next();
		return true;
	}

	if (!mostrar)
		return false;

	return false;
}
```

Agora, precisamos voltar no `NPC` e adicionar uma variável para podermos salvar a fala que o NPC está falando e faremos o seguinte, se o NPC tem algo a falar, vamos ver se não tem ninguém se movendo (_o próprio NPC pode estar indo em direção ao jogador para falar algo, não queremos que ele fale de longe_). e o NPC poder falar, vamos mandar a fala pro BallonTalks e ele cuidará do resto, mas caso o NPC tenha algo a fazer depois de falar, vamos precisar de uma função nova. vamos modificar isso no NPC e adicionar a nova função `finishTalk()` vazia

```java
protected String aFala;

***

@Override
public void tick() {
	if (aFala != null && !aSleep && Uteis.distancia(x, aOrigem.getX(), y, aOrigem.getY()) > 0) {
		// Não está dormindo e deseja falar algo
		boolean canTalk = true;
		for (Entity iEntity : SimpleMapLoader.entities) {
			if (iEntity.isMoving()) {
				canTalk = false;
				break;
			}
		}
		if (canTalk) {
			// só vai falar quando terminar de andar
			String lFala = aFala;
			Ui.aBallonTalk.setFalas(BallonTalk.allTalks.get(aFala));
			Ui.aBallonTalk.next();
			Ui.aBallonTalk.adicionarAcaoAposFalar(() -> finishTalk(lFala));
			aFala = null;
		}

	} else if (aSleep && x == aOrigem.getX() && y == aOrigem.getY() && aOrigem.getPosicao_Conjunto() == 0) {
		aOrigem.setPosicao_Conjunto(1);
	}
	// Definiremos aSleep = true quando ele for dormir, mas ele tem que ir para a
	// cama ainda
	if (!aSleep || Uteis.distancia(x, aOrigem.getX(), y, aOrigem.getY()) > 0) {
		ticksDesdeUltimaMovimentacao++;
		if (ticksDesdeUltimaMovimentacao > 180) {
			ticksDesdeUltimaMovimentacao = 0;
			if (SimpleMapLoader.podeNovaMovimentacao) {
				randomMoviment();
				changeAnimation();
			}
		}
		super.tick();
		if (sqm_alvo == null) {
			// Caso não tenhha pra onde ir, caso contrário ele se moverá infinitamente
			left = right = up = down = false;
		}
	}
}

protected void finishTalk(String prTalk) {
}

public void setaFala(String aFala) {
	this.aFala = aFala;
}
```

Agora precisamos criar as funções de ao terminar a conversa dentro de Sebastião e da Monika

```java
// Sebastião
@Override
protected void finishTalk(String prTalk) {
	if (Talks.namePorcoQuebrou.contentEquals(prTalk)) {
		// aqui ele vai dormir
		aSleep = true;
		aCaminho = Astar.findPath(World.pegar_chao(x, y, z), aOrigem);
	} else if (Talks.nameMexeuAnemona.contentEquals(prTalk)) {
		// só voltar a podder se mexer mesmo
	}
	SimpleMapLoader.podeNovaMovimentacao = true;
}

***
// Monika

public void finishTalk(String prTalk) {
	if (Talks.nameMatouAnemona.contentEquals(prTalk)) {
		aCaminho = PathFinder.point(World.pegar_chao(x, y, z), aOrigem);
		aSleep = true;
	} else if (Talks.nameTentarSubirEscada.contentEquals(prTalk)) {
		// só voltar a poder se mexer mesmo
	} else if (Talks.nameMexeuAlavanca.contentEquals(prTalk)) {
		// só voltar a poder se mexer mesmo
	}
	SimpleMapLoader.podeNovaMovimentacao = true;
}
```

Por fim, com tudo isso feito, podemos enfim adicionas os eventos no Tile, relembrando, os NPC's vão mover do local em que estão até o jogador, logo temos que retirar a última posição para que eles não fiquem no mesmo chão, mas como o próprio código detecta e impede que isso aconteça, podemos ignorar isso, então nós temos o seguinte no `Tile`

```java
public void dispararEventos() {
	if (aPropriedades != null) {
		if (aPropriedades.containsKey("evento")) {
			if ("CallMonika".contentEquals(aPropriedades.get("evento").toString())) {
				// Colocada na Alavanca
				if (!SimpleMapLoader.monika.isSleep()) {
					ArrayList<Tile> lCoTile = Astar.findPath(
							World.pegar_chao(SimpleMapLoader.monika.getX(), SimpleMapLoader.monika.getY(),
									SimpleMapLoader.monika.getZ()),
							World.pegar_chao(SimpleMapLoader.player.getX(), SimpleMapLoader.player.getY(),
									SimpleMapLoader.player.getZ()));
					SimpleMapLoader.monika.setaCaminho(lCoTile);
					SimpleMapLoader.monika.setaFala(Talks.nameMexeuAlavanca);
					SimpleMapLoader.podeNovaMovimentacao = false;
				} else {
					posicao_Conjunto = 1;
					if (posicao_Conjunto >= CoConjuntoSprites.size())
						posicao_Conjunto = 0;
				}
			} else if ("CallSebastiao".contentEquals(aPropriedades.get("evento").toString())) {
				// Colocado na anemona
				if (!SimpleMapLoader.sebastiao.isSleep()) {

					ArrayList<Tile> lCoTile = Astar.findPath(
							World.pegar_chao(SimpleMapLoader.sebastiao.getX(), SimpleMapLoader.sebastiao.getY(),
									SimpleMapLoader.sebastiao.getZ()),
							World.pegar_chao(SimpleMapLoader.player.getX(), SimpleMapLoader.player.getY(),
									SimpleMapLoader.player.getZ()));
					SimpleMapLoader.sebastiao.setaCaminho(lCoTile);

					SimpleMapLoader.sebastiao.setaFala(Talks.nameMexeuAnemona);
					SimpleMapLoader.podeNovaMovimentacao = false;
				} else {
					posicao_Conjunto = 1;
					if (posicao_Conjunto >= CoConjuntoSprites.size())
						posicao_Conjunto = 0;
					if (!SimpleMapLoader.monika.isSleep()) {
						ArrayList<Tile> lCoTile = Astar.findPath(World.pegar_chao(SimpleMapLoader.monika.getX(),
								SimpleMapLoader.monika.getY(), SimpleMapLoader.monika.getZ()), this);
						SimpleMapLoader.monika.setaCaminho(lCoTile);
						SimpleMapLoader.monika.setaFala(Talks.nameMatouAnemona);
						SimpleMapLoader.podeNovaMovimentacao = false;
					}
				}
			} else if ("QuebrarPorco".contentEquals(aPropriedades.get("evento").toString())) {
				// Colocado no porquinho
				posicao_Conjunto = 1;
				if (posicao_Conjunto >= CoConjuntoSprites.size())
					posicao_Conjunto = 0;
				if (!SimpleMapLoader.sebastiao.isSleep()) {
					ArrayList<Tile> lCoTile = Astar.findPath(
							World.pegar_chao(SimpleMapLoader.sebastiao.getX(), SimpleMapLoader.sebastiao.getY(),
									SimpleMapLoader.sebastiao.getZ()),
							World.pegar_chao(SimpleMapLoader.player.getX(), SimpleMapLoader.player.getY(),
									SimpleMapLoader.player.getZ()));
					SimpleMapLoader.sebastiao.setaCaminho(lCoTile);

					SimpleMapLoader.sebastiao.setaFala(Talks.namePorcoQuebrou);

					lCoTile = Astar.findPath(
							World.pegar_chao(SimpleMapLoader.monika.getX(), SimpleMapLoader.monika.getY(),
									SimpleMapLoader.monika.getZ()),
							World.pegar_chao(SimpleMapLoader.player.getX(), SimpleMapLoader.player.getY(),
									SimpleMapLoader.player.getZ()));
					SimpleMapLoader.monika.setaCaminho(lCoTile);

					SimpleMapLoader.podeNovaMovimentacao = false;
				}
			} else if ("DestrancarPorta".contentEquals(aPropriedades.get("evento").toString())) {
				// Colocado na chave no segundo andar
				posicao_Conjunto = 1;
				if (posicao_Conjunto >= CoConjuntoSprites.size())
					posicao_Conjunto = 0;
				SimpleMapLoader.player.setContemChave(true);

			} else if ("Porta".contentEquals(aPropriedades.get("evento").toString())) {
				// Colocado na porta, para interagir com ela
				if (SimpleMapLoader.player.isContemChave()) {
					posicao_Conjunto++;
					if (posicao_Conjunto >= CoConjuntoSprites.size())
						posicao_Conjunto = 0;
				}
			}
		}
	}
}
```

Então é isso, temos apenas mais um  detalhe pra finalizar, que é no player, caso ele esteja indo para a escada ou andar por cima da chave, queremos que ele dispare o evento, então vamos fazer isso aqui adicionado o código logo no início do `tick` do `Player`
```java
if (sqm_alvo != null && sqm_alvo.getaPropriedades() != null) {
	if (sqm_alvo.getaPropriedades().containsKey("Solid")) {
		if ("Monika".contentEquals(sqm_alvo.getPropriedade("Solid").toString())
				&& !SimpleMapLoader.monika.isSleep()) {
			// Monika não deixa subir a escada
			aCaminho.clear();
			sqm_alvo = World.pegar_chao(x, y, z);
			horizontal = vertical = 0;
			ArrayList<Tile> lCoTile = Astar.findPath(
					World.pegar_chao(SimpleMapLoader.monika.getX(), SimpleMapLoader.monika.getY(),
							SimpleMapLoader.monika.getZ()),
					World.pegar_chao(SimpleMapLoader.player.getX(), SimpleMapLoader.player.getY(),
							SimpleMapLoader.player.getZ()));
			SimpleMapLoader.monika.setaCaminho(lCoTile);
			SimpleMapLoader.monika.setaFala(Talks.nameTentarSubirEscada);
			SimpleMapLoader.podeNovaMovimentacao = false;
		}
	} else if (sqm_alvo.getaPropriedades().containsKey("evento")) {
		if ("TrancarPorta".contentEquals(sqm_alvo.getPropriedade("evento").toString())) {
			if (!contemChave) {
				Tile lTile = World.pegar_chao(2023);
				lTile.setPosicao_Conjunto(1);
			}
		} else if ("DestrancarPorta".contentEquals(sqm_alvo.getPropriedade("evento").toString())) {
			sqm_alvo.setPosicao_Conjunto(1);
			if (sqm_alvo.getPosicao_Conjunto() >= sqm_alvo.getCoConjuntoSprites().size())
				sqm_alvo.setPosicao_Conjunto(0);
			contemChave = true;
		} else if ("Fujir".contentEquals(sqm_alvo.getPropriedade("evento").toString())) {
			if (SimpleMapLoader.player.isContemChave()) {
				sqm_alvo.getaPropriedades().remove("evento", "Fujir");
				SimpleMapLoader.podeNovaMovimentacao = false;
				Ui.aBallonTalk.setFalas(Talks.FinishGame);
				Ui.aBallonTalk.next();
				Ui.aBallonTalk.adicionarAcaoAposFalar(() -> SimpleMapLoader.podeNovaMovimentacao = true);
			}
		}
	}
}
```

E com isso finalizamos o joginho simples que tinhamos em mente, completando todos os passos, aqui está o código feito a depois desse tutorial:
[Exemplo 1](https://github.com/pedrojonassm/SimpleMapCreatorLoaders/tree/exemplo1)