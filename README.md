# symm

Proxy HTTP y servidor WebSocket escritos desde cero en C++ con la API de sockets de Linux. Proyecto de aprendizaje de 2025.

## Qué hace

- `ApiProxy` escucha en varios puertos a la vez, un hilo por puerto, con `poll`, y entrega cada petición HTTP a un manejador propio.
- `WebSocketServer` hace el handshake, mantiene a los clientes conectados con un grupo de hilos y reenvía las peticiones del proxy a esos clientes.
- `http_pck` arma la respuesta HTTP: estado, cabeceras y cuerpo.
- `logger` registra cada paso con nivel y origen.

## Compilar

```sh
make
./symm
```

Linux, g++ con C++17.
