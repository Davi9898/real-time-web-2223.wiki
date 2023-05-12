server.js 
```js
 if (socket.connected) {
      socket.volatile.emit('message', formatMessage(user.username, msg));
    }
```

Aan de serverzijde wordt de volatiele flag gebruikt om te voorkomen dat events worden gebufferd wanneer de client is losgekoppeld.

main.js
```js
socket.on('connect', function() {
  isConnected = true;

  // Resend any unsent messages
  while (messageBuffer.length > 0) {
    const msg = messageBuffer.shift();
    socket.emit('chatMessage', msg);
  }
});

socket.on('disconnect', function() {
  isConnected = false;
});

 if (isConnected) {
    socket.emit('chatMessage', msg);
  } else {
    messageBuffer.push(msg);
  }
```

Aan de clientzijde wordt een flag (isConnected) ingesteld om aan te geven of de client momenteel verbonden is. Bij het indienen van een bericht door de client wordt gecontroleerd of de client is verbonden. Indien dit het geval is, wordt het bericht onmiddellijk verzonden. Zo niet, dan wordt het bericht toegevoegd aan een buffer (messageBuffer).Bij het opnieuw verbinden van de client worden alle niet-verzonden berichten opnieuw verzonden vanuit de buffer.

Hiermee wordt alleen het bufferen van het chatMessage event voorkomen. Dit doe ik omdat dat het chatMessage event een van de meest belangrijke events is en het is de primaire interactie tussen de gebruiker en de server. Het is belangrijk dat deze berichten goed gehandeld worden wanneer de clients connectie status veranderd. Het toevoegen van een offline strategie voegt niet veel waarde doe voor andere events. Deze events maken niet gebruik van user inputs namelijk.


# Reconnect strategie
socket.on('reconnect', () => {
  // Rejoin the room
  let storedScores = JSON.parse(localStorage.getItem("scores") || "{}");
  let storedScore = storedScores[username] || 0;
  socket.emit("joinRoom", { username, room, score: storedScore });

  // Resend any unsent messages
  while (messageBuffer.length > 0) {
    const msg = messageBuffer.shift();
    socket.emit("chatMessage", msg);
  }
});
Aan de serverzijde moet het disconnect event de gebruikers uit de kamer verwijderen maar niet uit m'n users datastructuur. Vervolgens wanneer de client opnieuw verbinding maakt en het joinRoom event aanroept moet er gecontroleerd worden of de gebruiker al bestaat in de users datastructuur. Als de gebruiker al bestaat dan updaten we het socketID en laten we de gebruiker opnieuw de kamer binnen. Als dit niet zo is maken we gewoon weer een nieuwe gebruiker aan. Hierdoor wordt de username en score behouden van de gebruiker