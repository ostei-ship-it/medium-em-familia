# Médium em família

Jogo de palavras para 2 a 6 pessoas, cada uma no seu celular, sem cadastro.

**Jogar:** https://ostei-ship-it.github.io/medium-em-familia/

1. Uma pessoa escreve o nome, toca em **Criar partida** e manda o convite.
2. As outras abrem o link, escrevem o nome e tocam em **Entrar**.
3. Quem criou a sala toca em **Começar**.

A cada rodada, duas pessoas põem uma palavra na mesa e todos, sem combinar, escrevem uma palavra que ligue as duas. Cada um ganha 1 ponto por pessoa que pensou igual, e mais 2 se a mesa toda coincidir. Se ninguém coincidir, as respostas de quem pôs as palavras viram o novo par, em até três tentativas.

Com 2 pessoas o jogo é cooperativo, e acertar vale 5, 3 ou 1 ponto, conforme a tentativa.

O jogo está em `index.html`. As partidas passam por um servidor MQTT público e gratuito (HiveMQ), cifradas com uma chave tirada do código da sala. `mqtt.min.js` é a biblioteca [MQTT.js](https://github.com/mqttjs/MQTT.js) 5.18.1 (licença MIT).

Adaptação caseira, sem vínculo com a editora do jogo de cartas *Medium*.
