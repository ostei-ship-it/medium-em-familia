# Médium em família

Jogo de palavras para 2 a 6 pessoas, cada uma no seu celular, sem cadastro.

**Jogar:** https://ostei-ship-it.github.io/medium-em-familia/

1. Uma pessoa escreve o nome, toca em **Criar partida** e manda o convite.
2. As outras abrem o link, escrevem o nome e tocam em **Entrar**.
3. Quem criou a sala toca em **Começar**.

A cada vez, dois vizinhos põem uma palavra na mesa e, sem combinar, escrevem uma palavra que ligue as duas. Se não coincidir, as novas palavras viram o próximo par. São três tentativas, que valem 5, 3 e 1 ponto.

O jogo está em `index.html`. As partidas passam por um servidor MQTT público e gratuito (HiveMQ), cifradas com uma chave tirada do código da sala. `mqtt.min.js` é a biblioteca [MQTT.js](https://github.com/mqttjs/MQTT.js) 5.18.1 (licença MIT).

Adaptação caseira, sem vínculo com a editora do jogo de cartas *Medium*.
