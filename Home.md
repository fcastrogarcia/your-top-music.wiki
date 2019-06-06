## Backend
https://github.com/fcastrogarcia/spotify_project_backend<br>
Lo primero que desarrollé fue un server en Node.js que se encargara de todo el proceso de OAuth, ya que por motivos de seguridad no es recomendable hacerlo client-side, ya que los requests que se hacen a la API de Spotify llevaban client secret y id. <br>
Para eso, registré la app en el [dashboard](https://developer.spotify.com/dashboard/login) de Spotify, donde la plataforma te provee de un client id y client secret. En el mismo sitio también se hace el whitelisting de la redirect uri, que es la dirección de nuestra app (/callback) a donde va a redirigir la plataforma de accounts de Spotify en el proceso de autorización. A esa misma dirección, Spotify pasa un código que después podrá ser intercambiado por un token de acceso.<br>
Seguí un [template](https://github.com/spotify/web-api-auth-examples) que provee Spotify para conectar con su API. El código era previo a ES6/ES7 por lo que hubo que modificarlo fundamentalmente para introducir funciones asíncronas. 

## Frontend