### Assignment 1
This is a team exercise which means you work together on one repository. (Of course you will all fork it if the work is done so you’ve got your own copy in your own portfolio ;)). During this course we will use readme driven development (RDD) which is a way of organising your work. Use this - relatively simple - assignment to get a grip on the way you set up a project in this course.

### The-boys-chat
Samen met Casper, Dennis, Nigel en Brent zijn we aan de slag gegaan om gezamenlijk een boys chat te maken. Deze hebben we gemaakt op de volgende github pagina: https://github.com/casperdennijs/the-boys-chat. We hebben de documentatie van SocketIO doorgenomen en deze ook gebruikt. SocketIO bood al een styling die we daarna zijn gaan gebruiken. Het is een relatief simpele app, je kan gewoon chatten en meer niet.  

Server.js 
```js
io.on('connection', (socket) => {
  console.log('a user connected');
});

server.listen(port, () => {
  console.log('listening on *:' + port);
});

io.on('connection', (socket) => {
    socket.on('chat message', (msg) => {
      io.emit('chat message', msg);
    });
  });
```
De eerste regel maakt een verbinding met Socket.io wanneer een gebruiker verbinding maakt met de server en schrijft vervolgens 'a user connected' in de console.

De derde regel creëert een functie die wordt aangeroepen wanneer er een verbinding is met Socket.io en vervolgens luistert naar het event 'chat message'. Als er een 'chat message'-event plaatsvindt, stuurt deze functie het bericht door naar alle verbonden clients via het event 'chat message' met behulp van 'io.emit()'.