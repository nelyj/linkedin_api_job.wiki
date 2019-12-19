# RESUMEN

Documento que tienen que leer: https://docs.microsoft.com/en-us/linkedin/

En caso del API de linkedin, éste utiliza un método de autenticación OAuth2, por ende para poder usar un endpoint del API necesitan autorización del usuario. (Como en facebook cuando se acepta una aplicación tienen que aceptarla)

Para dejarlo más claro detallaré paso a paso lo que hace el código.

## 1. Crear una aplicación: Para crear una aplicación no es necesario esperar 30 días, sólo tienen que crear un fanpage de empresa y asociarlo a la aplicación. Al asociarlo les dará un link para aprobarla. Ésto no demora más de 15 minutos.

![](https://a.imge.to/2019/12/19/vbvYu6.png)

## 2. Crear flujo de OAuth 2: 
Básicamente pueden encontrar aquí el flujo https://docs.microsoft.com/en-us/linkedin/shared/authentication/authorization-code-flow?context=linkedin/compliance/context

De todas manera en resumen lo que tienen que hacer es realizar 3 pasos:
* A) Consumir la url con método GET de `https://www.linkedin.com/oauth/v2/authorization` (pasando los parámetros que aparecen en la documentación y en el código que les doy de ejemplo.
* B) Recibir los parámetros que les envía linkedin, entre ellos viene el parámetro `code` que será con el cual enviarán la siguiente consulta de validación para obtener el `access_token`
* C) Envíar un POST a la url `https://www.linkedin.com/oauth/v2/accessToken` con los parámetros que aparecen en el ejemplo, incluyendo la variable `code`. Además de configurar la llamada con un `Content-Type`: `application/x-www-form-urlencoded`

Al realizar éstos pasos obtendrán el `access_token`, les recomiendo guardarlo en base de datos, en lo posible guardando al usuario que pertenece. De todas maneras como es primera vez que lo hacen no es necesario hasta que lo entiendan correctamente.

## 3. Consumir endpoint
Para éste caso se obtendrán los datos del usuario logeado, para ésto usaremos: `https://api.linkedin.com/v2/me`

El cual le pasaremos los siguientes parámetros (Headers):
* `Authorization`: "Bearer #{access_token}" // Nota: #{access_token} es el valor que se guardó en la base de datos después de hacer el flujo de autorización.

Al hacer ésto les responderá con algo parecido a ésto:
`
{"localizedLastName"=>"Jiménez", "lastName"=>{"localized"=>{"es_ES"=>"Jiménez"}, "preferredLocale"=>{"country"=>"ES", "language"=>"es"}}, "firstName"=>{"localized"=>{"es_ES"=>"Nelson Patricio"}, "preferredLocale"=>{"country"=>"ES", "language"=>"es"}}, "profilePicture"=>{"displayImage"=>"urn:li:digitalmediaAsset:C5603AQE9yxZP2Loeig"}, "id"=>"PNl5QlSSK-", "localizedFirstName"=>"Nelson Patricio"}
`

## 4. Flujo para revisión de código

* 1. la vista `app/views/jobs/index.html.erb` encontrarán un `link_to` con un método `oauth_authorization_path`. Ésto genera una url que las llevará al controlador `oauth`y al método `authorization`
* 2. El controlador `oauth` está en `app/controllers/oauth_controllers.rb` y aquí pueden ver el método `authorization` (aquí pueden encontrar comentarios), en resumen ésto crea la url que necesitan para linkedin y las llevará a algo como ésto

![](https://b.imge.to/2019/12/19/vbyJ6C.png)

* 3. Al CONFIRMAR las llevará a la página/método de redirect_uri (ésto lo cofiguran en la aplicación creada. En otras palabras es un método que es accesible por linkedin en donde les enviará un GET con los parámetros para la siguiente validación.

* 4. Al ya haber recibido los datos de linkedin rescatarán el `code` y enviarán un POST a `https://www.linkedin.com/oauth/v2/accessToken` y seguir los comentarios del código (éste código está en `oauth_controller.rb`)

* 5. Para mi caso particular preguntaré en la vista `jobs/index.html.erb` en caso que exista un código de authorización que me muestre la información inmediatamente. Ustedes podrían crear un botón. 

Siguiendo con el punto 5, yo llamaré un archivo que está en `app/services/job_service.rb` aquí consumirá el endpoint para obtener la información de mi usuario.