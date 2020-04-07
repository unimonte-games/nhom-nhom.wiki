Esse jogo é programado usando composição com Componentes e Objetos de Jogo, ou seja, os Objetos de Jogo representam, como o próprio nome descreve, os objetos em jogo, como mesa, fogão, mas também personagens ou qualquer outro tipo de "coisa" em jogo.

Cada objeto de jogo contém componentes, cada componente implementa algum sistema de jogo, e é a combinação desses sistemas que implementam um sistema maior.

Por exemplo, o sistema "maior" da movimentação do personagem é implementado com a adição dos sistemas de Velocidade e ControleJogador.

# Componentes

## GbjID

Contém uma string `id`, o intuito é identificar o objeto de forma única, o intuito é substituir a etiqueta (tag), visto que esse identifica o objeto de forma abrangente.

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