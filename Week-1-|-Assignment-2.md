### Assignment 2
This individual exercise is not alltogether different from [assignment 1](https://github.com/Davi9898/real-time-web-2223/wiki/Week-1-%7C-Assignment-1) - the one you did as a team.. remember? It even bears the same name! For assignment 2 (this one) you will collect all of your experience and go full-out on a unique realtime app. Again you will use readme driven development (RDD). Use this assignment to start your adventure towards comprehension of the realtime universe.

### Dchat
Samen met youtube en documentatie ben ik begonnen met het bouwen van mijn real time web chat applicatie. Ik wil de applicatie graag Dchat noemen, Vernoemd naar DaniëlChat.

Ik ben begonnen met het maken van twee html pagina's. Eentje waar je een gebruikersnaam kan kiezen en de volgende waar je kunt chatten. Vervolgens heb ik de dependencies geinstalleerd. Express en socketio. Vervolgens ben ik in HTML en CSS een simpele input gaan maken. Met als functionaliteit dat de gebruiker een input kan geven en dan door kan drukken met een button. En vervolgens Een chatroom met een input. En een overzicht van de gebruikers.

Vervolgens beginnen we met het opzetten van een basic Express server
```js
const path = require('path');
const express = require('express');
const http = require('http');

const app = express();
const server = http.createServer(app);

app.use(express.static(path.join(__dirname, 'public')))

const PORT = 3333 || process.env.PORT;

server.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

Vervolgens initaliseren we socketio in onze express app
```js
const socketio = require('socket.io');
const io = socketio(server)

io.on('connection', socket => {
    console.log('Nieuwe connection')
})
```
Client- side 
```js
const socket = io()
```
Nu kunnen we een nieuwe connection maken en het vervolgens loggen. Nu kunnen we events heen en weer gaan sturen door middel van emits. De eerst emit versturen die we message noemen en een string meegeven.
```js
io.on('connection', socket => {
    console.log('Nieuwe connection')

    socket.emit('message', 'Welcome to ChatCord!')
})
```
Client-side kunnen we hem nu afvangen:
```js
socket.on('message', message => {
    console.log(message)
});
```
Handig om te weten: 
```js
// Broadcast wanneer een gebruiker connect, Emit aan iedereen behalve de gebruiker die connect
    socket.broadcast.emit();
// Hiermee broadcast je naar iedere gebruiker 
    io.emit();
```
Nu ben ik bezig gegaan met het schrijven van de basic functionaliteit om gebruikers te laten weten dat deelneemt aan de chat of verlaat:
```js
io.on('connection', socket => {
    
    socket.emit('message', 'Welcome bij Dchat')

     // Broadcast wanneer een gebruiker connect, Emit aan iedereen behalve de gebruiker die connect
     socket.broadcast.emit('message', 'Een gebruiker is de chat gejoined');

     // Runs wanneer een client disconnect
     socket.on('disconnect', () => {
         io.emit('message', 'Een gebruiker is de chat verlaten.')
     })
})
```
Ik ga nu de input messaging van verzorgen zodat een gebruiker client side iets kan intypen en dit teruggestuurt wordt naar de server. Zodat alle gebruikers dit ook kunnen zien. We pakken de text input door de id van de input te targetten. We gebruiken een event parameter omdat een form gebruikelijk een file submit en dat willen we niet.
```js
const chatForm = document.getElementById('chat-formulier')

// Chat bericht submit
chatForm.addEventListener('submit', e => {
    e.preventDefault()

    const msg = e.target.elements.messageId.value
    socket.emit('chatMessage', msg)
})
```
We kunnen nu de emit afvangen server side en console loggen:
```js
 socket.on('chatMessage', msg => {
        console.log(msg)
     })
```
20:06


