# Colección Historial de Acciones.
## Palabra Válida.
```json
{
    "_id": "<UUID_de_la_accion>",  
    "tipoAccion": "<tipo_de_accion>", 
    "uuidJugador": "<UUID_del_jugador>", 
    "idPartida": "<UUID_de_la_partida>", 
    "tiempoAccion": "ISODate('2024-04-15T20:10:00Z')", 
    "palabraPuntuacion": {
      "palabra": "<palabra_respondida>", 
      "puntuacion": "<puntuacion_asignada>"  
    }
  }
```

## Unirse A Partida.
```json
{
  "_id": "<UUID_de_la_accion>",
  "tipoAccion": "jugador_unido",
  "nickname": "nombre_jugador",
  "uuidJugador": "<UUID_del_jugador>",
  "idPartida": "<UUID_de_la_partida>",
  "tiempoAccion": "ISODate('2024-04-15T20:15:00Z')"
}
```

## Crear Partida.
```json
{
  "_id": "<UUID_de_la_accion>",
  "tipoAccion": "partida_creada",
  "uuidCreador": "<UUID_del_creador>",
  "idPartida": "<UUID_de_la_partida>",
  "tiempoAccion": "ISODate('2024-04-15T19:55:00Z')"
}
```
## Palabra Inválida.
```json
{
  "_id": "<UUID_de_la_accion>",
  "tipoAccion": "palabra_invalida",
  "uuidJugador": "<UUID_del_jugador>",
  "idPartida": "<UUID_de_la_partida>",
  "tiempoAccion": "ISODate('2024-04-15T21:00:00Z')",
  "detalleInvalidacion": {
    "palabraIntentada": "<palabra_intento>",
    "razon": "No existe en el diccionario"
  }
}

```