# Pedir canción:

>  "GET", "appsvr/song", (header: Authorization, parametros: id_song)

Respuestas:

201 link al binario para reproducir en streaming, 400 Incumplimiento de precondiciones (parámetros faltantes), 401 Token invalido, 404 No existe el recurso solicitado, 500 Unexpected error

Esquema de respuesta:

```json
{
 "code" : integer,
 "message" : string   
}
```

# Agregar/modificar canción (si existe el archivo, lo sobreescribe):

>  "PUT", "appsvr/song", (header: Authorization, parametros: id_song, body: song_file)

Respuestas:

201 Alta correcta, 400 Incumplimiento de precondiciones (parámetros faltantes), 401 Token invalido, 500 Unexpected error

Esquema de respuesta:

```json
{
 "code" : integer,
 "message" : string   
}
```

# Borrar canción: 

>  "DELETE", "appsvr/song", (header: Authorization, parametros: id_song)

Respuestas:

201 Baja correcta, 400 Incumplimiento de precondiciones (parámetros faltantes), 401 Token invalido, 404 No existe el recurso solicitado, 500 Unexpected error

Esquema de respuesta:

```json
{
 "code" : integer,
 "message" : string   
}
```

### Por lo pronto, el unico token valido sera: "basic token". Siendo Authorization la key.
