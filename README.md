# Exercício Prático: Broadcasting de Estado com WebSockets (Mouse Tracker)

## Objetivo
Compreender como gerir múltiplas conexões simultâneas num servidor WebSocket e implementar o padrão de **Broadcasting** (receber uma mensagem de um cliente e retransmiti-la para todos os outros). 

## Cenário
Vamos construir a base de uma ferramenta colaborativa (estilo Miro ou Figma). Quando um utilizador move o rato no seu ecrã, todos os outros utilizadores conectados devem ver um cursor virtual a mover-se em tempo real nas suas próprias telas.

---

## Código Base (Starter Code)

### 1. O Servidor Backend (Node.js)
O servidor já tem a infraestrutura base montada. O seu objetivo é implementar a lógica de retransmissão (broadcast).

**arquivo:** `server.js`

```javascript
const express = require('express');
const http = require('http');
const WebSocket = require('ws');
const path = require('path');

const app = express();
const server = http.createServer(app);
const wss = new WebSocket.Server({ server });

app.use(express.static(path.join(__dirname, 'public')));

// Gerador de IDs simples para identificar cada cliente
const gerarId = () => Math.random().toString(36).substring(2, 9);

wss.on('connection', (ws) => {
    // Atribuímos um ID único a esta conexão específica
    ws.id = gerarId();
    console.log(`[Conectado] Cliente \${ws.id}`);

    // Enviamos o ID gerado de volta para o próprio cliente saber quem é
    ws.send(JSON.stringify({ tipo: 'identificacao', id: ws.id }));

    ws.on('message', (messageAsString) => {
        // TODO 1: Converter a mensagem recebida (string) de volta para um Objeto JSON.
        // const dados = ...
        
        // TODO 2: Implementar o Broadcasting.
        // Você precisa iterar sobre todos os clientes atualmente conectados ao servidor.
        // A propriedade 'wss.clients' contém um Set com todas as conexões ativas.
        // Regra de ouro: Envie as coordenadas para TODOS os clientes, EXCETO para
        // o cliente que originou o movimento (ws).
        // Lembre-se também de verificar se a conexão do cliente destino está ABERTA
        // (client.readyState === WebSocket.OPEN).
        
        /* 
        Exemplo de iteração:
        wss.clients.forEach((client) => {
            if (condicao_para_enviar) {
                client.send(messageAsString);
            }
        });
        */
    });

    ws.on('close', () => {
        console.log(`[Desconectado] Cliente \${ws.id}`);
        // TODO 3 (Opcional): Avise todos os outros clientes que este usuário 
        // saiu, para que o frontend possa remover o cursor dele da tela.
    });
});

server.listen(3000, () => {
    console.log('🚀 Servidor a correr em http://localhost:3000');
});
