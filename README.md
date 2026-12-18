# Uno Online 🃏

Jogo de Uno para jogar pelo navegador, cada um no seu celular.

**Jogar:** https://eliedes.github.io/111clock/

## Como jogar com outra pessoa

1. Um cria a sala em **Criar sala online** e recebe um código de 5 letras.
2. Manda o link do jogo + o código para a outra pessoa (botão **Compartilhar link + código**).
3. Ela abre o link, digita o nome e o código, e entra na sala.
4. O anfitrião aperta **Começar partida**. Cada um vê só as próprias cartas.

Também tem modo **passar o celular** (2 a 8 jogadores no mesmo aparelho) e **contra robôs**.

## Regras da casa

- Clique e segure numa carta para selecionar várias iguais (mesmo número/símbolo, de qualquer cor) e mandar de uma vez. A primeira precisa combinar com a mesa e a última define a cor/efeito. +2 soma, bloqueio pula vários, inverter ímpar inverte.
- Ao ficar com 1 carta, aperte **UNO!** antes que apertem **Peguei!** (penalidade de +2).
- Sons diferentes para cada carta de ação, banners de efeito e placar com revanche.

A sala online funciona ponto a ponto entre os navegadores (WebRTC via PeerJS): o anfitrião mantém o estado da partida, então ele precisa manter a aba aberta durante o jogo.
