Esse jogo é programado usando composição com Componentes e Objetos de Jogo, ou seja, os Objetos de Jogo representam, como o próprio nome descreve, os objetos em jogo, como mesa, fogão, mas também personagens ou qualquer outro tipo de "coisa" em jogo.

Cada objeto de jogo contém componentes, cada componente implementa algum sistema de jogo, e é a combinação desses sistemas que implementam um sistema maior.

Por exemplo, o sistema "maior" da movimentação do personagem é implementado com a adição dos sistemas de Velocidade e ControleJogador.

# Velocidade
Contém direção, [magnitude do vetor][wikipedia-vetor-magn] de velocidade e [relatividade local ou global][doc-space]; Através da [Callback de Atualização "Update"][doc-update], ele aplica o movimento na direção de "direção" na velocidade "velocidade", relativo ao "relatividade".
|nome|tipo|descrição|
|:---:|:---:|:---:|
|direcao|[Vector3][doc-vector3]|direção do movimento|
|velocidade|float|velocidade do movimento (ou, a magnitude do vetor de movimento)|
|relatividade|[Space][doc-space]|Relatividade do movimento, isso é, se usará os eixos locais ou globais|

[doc-update]: https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html "Documentação da callback Update"
[doc-space]: https://docs.unity3d.com/ScriptReference/Space.html "Documentação da enumeração Space"
[doc-vector3]: https://docs.unity3d.com/ScriptReference/Vector3.html
[wikipedia-vetor-magn]: https://pt.wikipedia.org/wiki/Vetor_(matem%C3%A1tica)#M%C3%B3dulo_ou_norma_do_vetor "Artigo da Wikipédia sobre Vetores na Matemática"
