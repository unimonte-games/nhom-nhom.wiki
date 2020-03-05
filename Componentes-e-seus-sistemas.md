Esse jogo é programado usando composição com Componentes e Objetos de Jogo, ou seja, os Objetos de Jogo representam, como o próprio nome descreve, os objetos em jogo, como mesa, fogão, mas também personagens ou qualquer outro tipo de "coisa" em jogo.

Cada objeto de jogo contém componentes, cada componente implementa algum sistema de jogo, e é a combinação desses sistemas que implementam um sistema maior.

Por exemplo, o sistema "maior" da movimentação do personagem é implementado com a adição dos sistemas de Velocidade e ControleJogador.

# Velocidade
Contém direção, [magnitude do vetor][wikipedia-vetor-magn] de velocidade e [relatividade local ou global][doc-space].

Através da [Callback de Atualização "Update"][doc-update], ele aplica o movimento na direção de "direção" na velocidade "velocidade", relativo ao "relatividade".

|nome|tipo|descrição|
|:---:|:---:|:---:|
|direcao|[Vector3][doc-vector3]|direção do movimento|
|velocidade|[float][doc-cs-float]|velocidade do movimento (ou, a magnitude do vetor de movimento)|
|relatividade|[Space][doc-space]|Relatividade do movimento, isso é, se usará os eixos locais ou globais|

# Controle
Contém controles do personagem.

Através da [Callback de Atualização "Update"][doc-update], ele lê a [entrada do jogo][doc-input] através de uma [abstração do próprio jogo][wiki-tipos-controlesjogador], e escreve sobre o componente de [Velocidade][wiki-comp-velocidade] e também modifica a posse de item caso o botão de Ação1 seja pressionado com um item próximo.

|nome|tipo|descrição|
|:---:|:---:|:---:|
|controles|[ControlesJogador][wiki-tipos-controlesjogador]|O sistema lê a entrada usando esses parâmetros|

# EspacoItem
Contém uma variável de [transformação][doc-transform] que funciona como âncora (feito através do grafo de cena) e métodos de mudança de ancoragem, entretanto essa mudança deverá ser feita exclusivamente pelo componente [Item][wiki-comp-item], já que é ele quem detém quem contém a posse do item.

|nome|tipo|descrição|
|:---:|:---:|:---:|
|ancora|[Transform][doc-transform]|Transform pai|
|MudarAncora(novaAncora)|novaAncora: [Transform][doc-transform]|Muda o pai do objeto para o transform `novaAncora`|

# Item
Contém quem detém a posse do item através do [EspacoItem][wiki-comp-espacoitem] e métodos de transferência de posse.

|nome|tipo|descrição|
|:---:|:---:|:---:|
|espacoPertencente|[EspacoItem][wiki-comp-espacoitem]|Espaço ocupado por esse item|
|MudarPosse(novoEspaco)|novoEspaco: [EspacoItem][wiki-comp-espacoitem]|Muda a posse do item para o espaço `novoEspaco`|

# Jogador


# EstadoDeJogo
Mantém informações de todo o jogo e vive na cena de [Don't Destroy on Load][doc-dontdestroyonload].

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