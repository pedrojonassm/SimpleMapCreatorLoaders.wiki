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

			if (sqm_alvo.getY() > getY())
				vertical = 1;
			else if (sqm_alvo.getY() < getY())
				vertical = -1;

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
	if (((!isPlayer && end.Solid()) || (isPlayer && end.playerSolid())))
		return new ArrayList<>();
	if (!isPlayer)
		end.removePropriedade("contemEntidade");
	List<Node> lCoNodes = findPath(new Vector2i(start.getX(), start.getY(), start.getZ()),
			new Vector2i(end.getX(), end.getY(), end.getZ()), isPlayer);
	
	if (!isPlayer)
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

Por fim, vamos voltar para a classe `Tile` e modificar a função Solid, de forma a verificar também se além de Solid, contem uma entidade ali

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
	if (Solid())
		return true;
	return false;
}
```

### Eventos