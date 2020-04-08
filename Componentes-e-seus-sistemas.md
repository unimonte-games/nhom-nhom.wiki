Esse jogo é programado usando composição com Componentes e Objetos de Jogo, ou seja, os Objetos de Jogo representam, como o próprio nome descreve, os objetos em jogo, como mesa, fogão, mas também personagens ou qualquer outro tipo de "coisa" em jogo.

Cada objeto de jogo contém componentes, cada componente implementa algum sistema de jogo, e é a combinação desses sistemas que implementam um sistema maior.

Por exemplo, o sistema "maior" da movimentação do personagem é implementado com a adição dos sistemas de Velocidade e ControleJogador.

# Registros
Arquivo com os registros gerais do jogo

# Componentes

## GbjID
Contém uma string `id`, o intuito é identificar o objeto de forma única, o intuito é substituir a etiqueta (tag), visto que esse identifica o objeto de forma abrangente.

> Obs: Todo `id` deve começar começar com o caractere `#`, por convenção, seguido de uma categoria e depois de um nome único, por exemplo, `#prato macarrão`.

## Velocidade
Contém direção e velocidade, esse componente translada o Transform do próprio gameobject.

## EspacoItem
Componente que serve para abrigar um item, contém métodos de Abrigar, que retorna se o item foi de fato abrigado, e Soltar, que retorna o item solto ou `nulo` caso contrário.

## Item
Componente que controla aspectos gerais de um item, atualmente protagoniza a posse do mesmo.
Contém métodos de DefinirPosse e LimparPosse, procure entretanto fazer essas ações através do `EspaçoItem`.

> Observação sobre a posse de um item:
> Quanto um item `I` pertence ao espaço `E`, o `Item` do item deve ter a variável `espacoPertencente` igual a `E` e o `EspacoItem` de `E` deve ter a variável `itemAbrigado` igual a `I`.

## Prato
Contém informações do prato, como o `intervalo` de consumo, preço, etc.

## ObjetosAlcancaveis
Com a ajuda de um colisor gatilho, ele detecta qualquer gameobject com o valor de "X" igual a `etiqueta`.

por "X", pode ser a etiqueta do gameobject ou seu id do GbjID;  
ObjetosAlcancaveis avaliará o GbjID se `etiqueta` começar com o caractere `#`, caso contrário,avaliará a etiqueta do gameobject.

## Transformador
Aplica translação, rotação e escalonamento através de seus vários parâmetros.

## TrocadorItem
Contém uma variável `espacoBalcao` do tipo `EspacoItem`, quando esse `EspacoItem` contém um item e o seu `TipoItem` é um pedido, então ele soltará esse item, obterá seu GbjID, e trocará por um gameobject dentro do arranjo `transacoes` correspondente, após isso destruirá o item que foi solto.

O arranjo `transações` é do tipo do registro `Transacao`, que contém uma string `entrada` e um gameobject `saida`, o intuito é que em `saida` contenha o prefab do prato, e `entrada` seja o valor da `id` do `GbjID` do pedido correspondente.

## TipoItem
Contém uma variável `tipo` do tipo da enumeração `Tipo`, essa enumeração contém os símbolos `Pedido` e `Prato`.

## Cadeiras
Guarda o estado das cadeiras da fase e métodos para se obter uma rota para se chegar nelas, obter uma rota para sair do restaurante, e se existe alguma vaga no restaurante.

## Fila
É o mesmo conceito de `Cadeiras`, guarda o estado da fila da fase e diversos métodos para se manipular os dados da fila.
A `Fila` guarda a posição dos clientes através do arranjo de `espacosOcupados`.

## EstadosCliente
Componente que fica no gameobject do cliente, ele gerencia a adição e remoção dos cinco componentes de estado abaixo e a destruição do cliente quando este finaliza seu ciclo.

## AndaNaFila
Primeiro estado do cliente, seguindo os dados de `Fila`, ele anda na fila, tem um funcionamento curioso: ele contém uma id única que é automaticamente atribuída e persegue o ponto correspondente a posição de seu id na `Fila`. 

## AndaAteCadeira
Segundo estado do cliente, ele obtém uma rota através de `Cadeiras` e segue a rota.

## AguardaPrato
Terceiro estado do cliente, responsável por ativar e entregar o pedido, e depois aguardar o prato.

## ComendoPrato
Quarto estado do cliente, apenas espera o intervalo de tempo para consumir o prato passar, esse tempo é dado pelo componente `Prato`.

## VaiEmbora
Quinto e último estado do cliente, ele obtém uma rota através de `Cadeiras` pra sair da cadeira onde está para fora do restaurante.

## Controle
Componente simples que guarda uma velocidade e um ControlesValores, serve de intermediário.

> Observação: abaixo se encontram os componentes controladores e de controle, um ControladorX modifica `Controle`, enquanto que ControleY lê `Controle` e traduz em alguma consequência.

## ControladorVaiAtePonto
Controlador que modifica `Controle` para que se ande até um ponto (transform) específico.

## ControladorJogador
Modifica `Controle` de acordo com a entrada dos eixos do Unity.

## ControleJogador
Lê `Controle` e modifica `Velocidade` para que se mova, também integra a jogabilidade de pegar ou soltar itens em mãos.

## ControleCliente
Lê `Controle` e modifica `Velocidade` de acordo, de certa forma é uma forma bastante simplificada do ControleJogador.

## Paciencia
Contém o nível (sempre decrescente) de paciência e suas configurações, também controla o tamanho e cor de um gameobject para simular uma barra decrescente.

## Recompensa
Contém configurações de recompensa (pagamento) e um método `ObterRecompensa` que retorna quanto aquele cliente pagou.

## Rotacionador
Realiza a verificação dos 4 lados do objeto - através de Raycasts - procurando por um componente GbjID. Caso encontrado, é verificado se o id presente neste objeto é igual à variável "alvo", caso correto o objeto em questão é rotacionado em direção ao objeto encontrado.

# Integração com MagicaVoxel

## IntegracaoMagicaVoxel
Componente principal para a integração. Lê o arquivo .ply da cena - exportado do MagicaVoxel como CloudPoint - e o arquivo de dicionário .txt - o qual armazena que objeto cada código (cor RGB) representa. A partir disso o componente lê o arquivo .ply, procura a relação no dicionário e instancia o objeto referente.

## MenuMagicaVoxel
Componente responsável por apresentar o menu "MagicaVoxel" na barra de ferramentas do Unity. Através dele são executados os métodos do IntegracaoMagicaVoxel. No submenu "Configurações" é possível escolher o arquivo .ply, o arquivo de dicionário e verificar a estrutura do dicionário armazenado na memória (para verificar se a leitura do arquivo ocorreu corretamente)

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