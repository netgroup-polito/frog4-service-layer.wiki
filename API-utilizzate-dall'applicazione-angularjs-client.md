Per registrare un nuovo utente:

PUT /user/registration/
body:
{
  "username": "user",
  "password": "pass"
}

(verrà eseguito l'autologin tramite spring security)

<------------------>

Per effettuare il login:

POST /login
parametri:
username=gabriele.castellano
password=qwerty

<------------------>

Per ottenere lo username dell'utente connesso:

GET /user/name

<------------------>

Per disconnettersi

POST /logout

<------------------>

Per connettere un social:

POST /connect/{providerId}
(al posto di providerId mettere il social, ad esempio "twitter"

viene restituito un 302 con un header 'Location' contenente il link a cui reindirizzare l'utente per autorizzare l'applicazione, ad esempio:
api.twitter.com/oauth/authorize?oauth_token=Vt-o5QAAAAAAwo0-AAABVtcNPII

quando l'utente accetta (e logga nel social se non lo ha fatto) il social provvederà ad inviare al server della nostra applicazione la conferma con i dati dell'utente, che verrano memorizzati nel db.


