Esse jogo é programado usando composição com Componentes e Objetos de Jogo, ou seja, os Objetos de Jogo representam, como o próprio nome descreve, os objetos em jogo, como mesa, fogão, mas também personagens ou qualquer outro tipo de "coisa" em jogo.

Cada objeto de jogo contém componentes, cada componente implementa algum sistema de jogo, e é a combinação desses sistemas que implementam um sistema maior.

Por exemplo, o sistema "maior" da movimentação do personagem é implementado com a adição dos sistemas de Velocidade e ControleJogador.

# Shading

O jogo utiliza shaders costumizados para os slimes e os cenários, sendo para cada um um shader diferente.
Ambos são construídos através da ferramenta Shadergraph, do Unity.

O shader dos cenários é do tipo PBR, que resulta em propriedades "físicas", os cálculos de iluminação são feitos pelo próprio Unity, aproveitando assim as fontes de luzes presentes na cena.

Entretanto o shader dos slimes é do tipo Unlit, que resulta numa cor, sendo esta a cor do pixel apresentado em tela, ele contém a vantagem de ter muito mais controle sobre como é feita a renderização, entretanto, as luzes precisam ser alimentadas externamente via código.

## AlimentarShaderStd

Este código contém um arranjo de materiais dos slimes, cujo é iterado para que haja a alimentação do vetor da luz dos materiais.

Há presente o arranjo de materiais de cenário, entretanto trata-se de uma variável obsoleta já que seu processamento não é mais necessário (por suar PBR).

# Componentes

## Velocidade
Contém direção e velocidade, esse componente translada o Transform do próprio gameobject.

É influenciado pelo [sistema de pausa][sistema-pausa].

## TrocadorItem
Contém uma variável `espacoBalcao` do tipo `EspacoItem`, quando esse `EspacoItem` contém um item e o seu `TipoItem` é um pedido, então ele soltará esse item, obterá seu GbjID, e trocará por um gameobject dentro do arranjo `transacoes` correspondente, após isso destruirá o item que foi solto.

O arranjo `transações` é do tipo do registro `Transacao`, que contém uma string `entrada` e um gameobject `saida`, o intuito é que em `saida` contenha o prefab do prato, e `entrada` seja o valor da `id` do `GbjID` do pedido correspondente.

Também inicia o Temporizador, passando a duração do preparo do prato.

É influenciado pelo [sistema de pausa][sistema-pausa].

## Transformador
Aplica translação, rotação e escalonamento através de seus vários parâmetros.

É influenciado pelo [sistema de pausa][sistema-pausa].

## TransformacaoLerp

Contém uma variável de curva para melhorar visualmente o movimento, e dois arranjos de vetores com três entradas.

Cada entrada se refere à posição, rotação e escala.
Os arranjos se referem os valores inicial e final.

Há também uma variável `t` que está no intervalo 0 e 1, se referindo ao valor que é passado pelo Lerp (passando antes pelo resultado da curva).

É influenciado pelo [sistema de pausa][sistema-pausa].

## TipoItem
Contém uma variável `tipo` do tipo da enumeração `Tipo`, essa enumeração contém os símbolos `Pedido` e `Prato`.

## Temporizador

Controla os aspectos visuais do temporizador (objeto que indica visualmente o quanto do prato está pronto).

É influenciado pelo [sistema de pausa][sistema-pausa].

## SistemaPausa

O sistema de pausa guarda uma booleana `pausado` que indica se o jogo está pausado ou não (todos os componentes influenciados pelo sistema de pausa analisa essa booleana).

O jogo é pausado ou resumido com o botão Escape. Ao pausar, um menu de pause é mostrado, e um dos seus botões resume o jogo.

Há uma booleana de 'pausaForcada'. Quando ativada, o jogo não pode ser retomado pelo jogador. Utilizado no [menu de relatorio]

## SistemaCamera

A câmera do jogo está sempre seguindo o ponto médio entre os jogadores e aproxima ou se distancia desse ponto médio via os botões `+` ou `=` e `-` respectivamente.

O rolamento do mouse também muda essa aproximação.

A aproximação ocorre pela manipulação do [Field of View da câmera](https://docs.unity3d.com/ScriptReference/Camera-fieldOfView.html).

É influenciado pelo [sistema de pausa][sistema-pausa].

## SegueAlturaDeChao

Emite um Raycast(https://en.wikipedia.org/wiki/Ray_casting) contra o chão e define a posição do próprio gameobject como a posição do ponto de colisão desse raycast somado com um vetor de deslocamento.

O Raycast emitido apenas colide com as camadas definidas pela variável `camada`.

## RotacionadorSuave

Rotaciona um Transform `tr` suavemente.

É influenciado pelo [sistema de pausa][sistema-pausa].

## Rotacionador
Realiza a verificação dos 4 lados do objeto - através de Raycasts - procurando por um componente GbjID. Caso encontrado, é verificado se o id presente neste objeto é igual à variável "alvo", caso correto o objeto em questão é rotacionado em direção ao objeto encontrado.

## Recompensa
Contém configurações de recompensa (pagamento) e um método `ObterRecompensa` que retorna quanto aquele cliente pagou.

## Prato
Contém informações do prato, como o `intervalo` de consumo, preço, etc.

Também altera a cor de um dos materiais do prato.

## Pedido

Contém dados como o id do prato, cor do prato e possíveis pratos.

Também emite um efeito sonoro.

## PagamentoFeedback

Contém todos os dados e configurações para um feedback visual ao jogador quando o slime paga pelo prato ao ir embora.

O feedback consiste de um sprite de moedas (que é diferente dependendo do nível paciência do slime) subindo suavemente, mantendo-se por um tempo e então desaparecendo aos poucos.

É influenciado pelo [sistema de pausa][sistema-pausa].

## Paciencia
Contém o nível (sempre decrescente) de paciência e suas configurações, também controla o tamanho e cor de um gameobject para simular uma barra decrescente e muda o sprite do slime de acordo com seu nível de paciência.

É influenciado pelo [sistema de pausa][sistema-pausa].

## Olhador

Executa um LookAt para um `alvo`.

É influenciado pelo [sistema de pausa][sistema-pausa].

## OlhadorSuave

Versão alternativa do [Olhador][olhador] em que a rotação ocorre suavemente, pra isso, ele utiliza o [RotacionadorSuave][rotacionador-suave].

É influenciado pelo [sistema de pausa][sistema-pausa].

## ObjetosAlcancaveis

Com a ajuda de um colisor gatilho, ele detecta qualquer gameobject com o valor de "X" igual a `etiqueta`.

por "X", pode ser a etiqueta do gameobject ou seu id do GbjID;  
ObjetosAlcancaveis avaliará o [GbjID][gbj-id] se `etiqueta` começar com o caractere `#`, caso contrário,avaliará a etiqueta do gameobject.

## Item
Componente que controla aspectos gerais de um item, atualmente protagoniza a posse do mesmo.
Contém métodos de DefinirPosse e LimparPosse, procure entretanto fazer essas ações através do `EspaçoItem`.

> Observação sobre a posse de um item:
> Quanto um item `I` pertence ao espaço `E`, o `Item` do item deve ter a variável `espacoPertencente` igual a `E` e o `EspacoItem` de `E` deve ter a variável `itemAbrigado` igual a `I`.

## HudLevel

Contém um método para atualizar o campo de texto que mostra a quantidade de moedas do [Cofre][cofre]. 

## GbjID
Contém uma string `id`, o intuito é identificar o objeto de forma única, o intuito é substituir a etiqueta (tag), visto que esse identifica o objeto de forma abrangente.

> Obs: Todo `id` deve começar começar com o caractere `#`, por convenção, seguido de uma categoria e depois de um nome único, por exemplo, `#prato macarrão`.

## EventosAnimacoes

Contém um método `AnimMomento` que recebe uma string, esse método é executada por eeventos chamados pela animação, mandando um identificação pelo parâmetro.

## EspacoItem
Componente que serve para abrigar um item, contém métodos de Abrigar, que retorna se o item foi de fato abrigado, e Soltar, que retorna o item solto ou `nulo` caso contrário.

## Cofre 

Recebe o pagamento e faz com que o [HudLevel][hudlevel] se atualize.

## BolhaCliente

Componente responsável por gerenciar a bolha de desejo do cliente, mudando sua transformação via TransformacaoLerp e o sprite interno da bolha.

## AdicionarJogadores

Ao apertar `Return` (também conhecido como `Enter`) um jogador novo é instanciado, com uma cor de contorno diferente.

É influenciado pelo [sistema de pausa][sistema-pausa].

# Estado de Jogo

## Fila
É o mesmo conceito de `Cadeiras`, guarda o estado da fila da fase e diversos métodos para se manipular os dados da fila.
A `Fila` guarda a posição dos clientes através do arranjo de `espacosOcupados`.

É influenciado pelo [sistema de pausa][sistema-pausa].

## Cadeiras
Guarda o estado das cadeiras da fase e métodos para se obter uma rota para se chegar nelas, obter uma rota para sair do restaurante, e se existe alguma vaga no restaurante.

# Estado Cliente

## EstadosCliente
Componente que fica no gameobject do cliente, ele gerencia a adição e remoção dos cinco componentes de estado abaixo e a destruição do cliente quando este finaliza seu ciclo.

É influenciado pelo [sistema de pausa][sistema-pausa].

## AndaNaFila
Primeiro estado do cliente, seguindo os dados de `Fila`, ele anda na fila, tem um funcionamento curioso: ele contém uma id única que é automaticamente atribuída e persegue o ponto correspondente a posição de seu id na `Fila`. 

É influenciado pelo [sistema de pausa][sistema-pausa].

## AndaAteCadeira
Segundo estado do cliente, ele obtém uma rota através de `Cadeiras` e segue a rota.

É influenciado pelo [sistema de pausa][sistema-pausa].

## AguardaPrato
Terceiro estado do cliente, responsável por ativar e entregar o pedido, e depois aguardar o prato.

É influenciado pelo [sistema de pausa][sistema-pausa].

## ComendoPrato
Quarto estado do cliente, apenas espera o intervalo de tempo para consumir o prato passar, esse tempo é dado pelo componente `Prato`.

É influenciado pelo [sistema de pausa][sistema-pausa].

## VaiEmbora
Quinto e último estado do cliente, ele obtém uma rota através de `Cadeiras` pra sair da cadeira onde está para fora do restaurante.

É influenciado pelo [sistema de pausa][sistema-pausa].

# Controles e Controladores

## Controle
Componente simples que guarda uma velocidade e um ControlesValores, serve de intermediário.

> Observação: abaixo se encontram os componentes controladores e de controle, um ControladorX modifica `Controle`, enquanto que ControleY lê `Controle` e traduz em alguma consequência.

## ControladorVaiAtePonto
Controlador que modifica `Controle` para que se ande até um ponto (transform) específico.

## ControladorJogador
Modifica `Controle` de acordo com a entrada dos eixos do Unity.

## ControleJogador
Lê `Controle` e modifica `Velocidade` para que se mova, também integra a jogabilidade de pegar ou soltar itens em mãos.

É influenciado pelo [sistema de pausa][sistema-pausa].

## ControleCliente
Lê `Controle` e modifica `Velocidade` de acordo, de certa forma é uma forma bastante simplificada do ControleJogador.

É influenciado pelo [sistema de pausa][sistema-pausa].

## TrocadorMaterial
Recebe uma lista de materiais e define o material do MeshRenderer onde se encontra com um índice aleatório da lista ao iniciar a cena.

## TrocaCena
Utiliza o enumerador Cenas para se locomover entre cenas.
O método 'avancaCena' utiliza o nome da cena atual para encontrar a posição seguinte no enumerador. É possível também carregar uma cena específica, recarregar a cena atual ou fechar a cena (o que fecha o jogo).

## HudLevel
Atualiza o canvas de HUD.

É influenciado pelo [cofre][fila].

## MenuRelatorio
Gera o relatório da fase. A pontuação por estrelas representa a porcentagem de moedas obtidas referente ao 'cofreObjetivo'

# Integração com MagicaVoxel

## IntegracaoMagicaVoxel
Componente principal para a integração. Lê o arquivo .ply da cena - exportado do MagicaVoxel como CloudPoint - e o arquivo de dicionário .txt - o qual armazena que objeto cada código (cor RGB) representa. A partir disso o componente lê o arquivo .ply, procura a relação no dicionário e instancia o objeto referente. É possível gerar um novo cenário ou atualizar um cenário existente, o qual se encontra dentro de um prefab.

## MenuMagicaVoxel
Componente responsável por apresentar o menu "MagicaVoxel" na barra de ferramentas do Unity. Através dele são executados os métodos do IntegracaoMagicaVoxel. No submenu "Configurações" é possível escolher o arquivo .ply, o arquivo de dicionário e verificar a estrutura do dicionário armazenado na memória (para verificar se a leitura do arquivo ocorreu corretamente).

# Sons

## SistemaEfeitoSonoro

Sistema de efeito sonoro, contém um método estático pra instanciar um gameobject que emitirá um efeito sonoro.

## DisparadorEfeitoSonoro
Reside no gameobject de emissão de efeito sonoro e contém método público para a emissão do mesmo.

Após a emissão do efeito sonoro somado com a duração do mesmo, o gameobject é autodestruído.

[doc-update]: https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html "Documentação da callback Update"
[doc-space]: https://docs.unity3d.com/ScriptReference/Space.html "Documentação da enumeração Space"
[doc-input]: https://docs.unity3d.com/ScriptReference/Input.html "Documentação da classe Input"
[doc-vector3]: https://docs.unity3d.com/ScriptReference/Vector3.html
[doc-input-manager]: https://docs.unity3d.com/Manual/class-InputManager.html "Documentação sobre o gerenciador de entrada do Unity"
[doc-dontdestroyonload]: https://docs.unity3d.com/ScriptReference/Object.DontDestroyOnLoad.html
[doc-transform]: https://docs.unity3d.com/ScriptReference/Transform.html

[doc-cs-float]: https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types

[wikipedia-vetor-magn]: https://pt.wikipedia.org/wiki/Vetor_(matem%C3%A1tica)#M%C3%B3dulo_ou_norma_do_vetor "Artigo da Wikipédia sobre Vetores na Matemática"
[wiki-comp-velocidade]: https://github.com/unimonte-games/jogo-de-restaurante-sem-nome/wiki/Componentes-e-seus-sistemas#velocidade
[wiki-comp-controle]: https://github.com/unimonte-games/jogo-de-restaurante-sem-nome/wiki/Componentes-e-seus-sistemas#controle
[wiki-comp-espacoitem]: https://github.com/unimonte-games/jogo-de-restaurante-sem-nome/wiki/Componentes-e-seus-sistemas#espacoitem
[wiki-comp-item]: https://github.com/unimonte-games/jogo-de-restaurante-sem-nome/wiki/Componentes-e-seus-sistemas#item
[wiki-comp-jogador]: https://github.com/unimonte-games/jogo-de-restaurante-sem-nome/wiki/Componentes-e-seus-sistemas#jogador
[wiki-comp-estadodejogo]: https://github.com/unimonte-games/jogo-de-restaurante-sem-nome/wiki/Componentes-e-seus-sistemas#estadodejogo
[wiki-tipos-controlesjogador]: https://github.com/unimonte-games/jogo-de-restaurante-sem-nome/wiki/Tipos#controlesjogador
[sistema-pausa]: https://github.com/unimonte-games/nhom-nhom/wiki/Componentes-e-seus-sistemas#sistemacamera
[olhador]: https://github.com/unimonte-games/nhom-nhom/wiki/Componentes-e-seus-sistemas#olhador
[rotacionador-suave]: https://github.com/unimonte-games/nhom-nhom/wiki/Componentes-e-seus-sistemas#rotacionadorsuave
[gbj-id]: https://github.com/unimonte-games/nhom-nhom/wiki/Componentes-e-seus-sistemas#gbjid
[cofre]: https://github.com/unimonte-games/nhom-nhom/wiki/Componentes-e-seus-sistemas#cofre
[fila]: https://github.com/unimonte-games/nhom-nhom/wiki/Componentes-e-seus-sistemas#fila
[menu de relatorio]: https://github.com/unimonte-games/nhom-nhom/wiki/Componentes-e-seus-sistemas#menurelatorio