ms-rabbit-admin

Microservicio administrador de RabbitMQ para el sistema AndesStay / Hotel Boutique (DSY1107). Permite crear y eliminar colas, exchanges y bindings del clúster RabbitMQ mediante una API REST, y este repositorio incluye también la infraestructura del clúster (infra/).

Stack: Spring Boot 4 · Java 21 · Spring AMQP · Spring Security (JWT de Amazon Cognito).

Requisitos
Java 21 y Maven 3.9+
Docker y Docker Compose (para levantar el clúster)
Un User Pool de Amazon Cognito (IDaaS) con el grupo ADMIN
Clúster RabbitMQ (docker-compose)

El archivo infra/docker-compose.yml levanta un clúster de 2 nodos (rabbit1 y rabbit2, imagen rabbitmq:3.13-management). Los nodos forman el clúster con la misma cookie Erlang y peer discovery classic_config (infra/rabbitmq.conf). En AWS corre en una EC2 dedicada.

bash
cd infra
cp .env.example .env        # editar usuario, password y cookie Erlang
docker compose up -d
./setup.sh                  # muestra cluster_status y aplica las políticas
Nodo	AMQP	Management UI
rabbit1	5672	15672
rabbit2	5673	15673

Verificar que ambos nodos están en el clúster (deben aparecer rabbit@rabbit1 y rabbit@rabbit2 en running_nodes):

bash
docker compose exec rabbit1 rabbitmqctl cluster_status

Más detalle (security groups, políticas de retención) en infra/README.md.

Topología del sistema

Los microservicios (ms-auth, ms-reservation y el BFF) declaran esta topología al arrancar.

Elemento	Nombre	Tipo / detalle
Exchange	hotel.eventos	topic
Exchange	hotel.documentos	direct
Exchange	hotel.dlx	direct (dead letter exchange)
Cola	q.notificaciones	DLQ: q.notificaciones.dlq
Cola	q.tickets	DLQ: q.tickets.dlq
Cola	q.documentos	DLQ: q.documentos.dlq

Cada cola principal tiene x-dead-letter-exchange=hotel.dlx: los mensajes rechazados (NACK sin requeue), expirados o desbordados pasan a su DLQ, donde los microservicios los registran en logs.

Seguridad

Todos los endpoints exigen un JWT de Cognito con el grupo ADMIN:

Sin token o token inválido: 401 Unauthorized
Token sin el grupo ADMIN: 403 Forbidden

En la nube la llamada llega a través de API Gateway y del BFF (/api/admin/**), que reenvían el JWT.

Endpoints
Método	Ruta	Descripción
POST	/queues	Crea una cola
DELETE	/queues/{name}	Elimina una cola
POST	/exchanges	Crea un exchange (direct o topic)
DELETE	/exchanges/{name}	Elimina un exchange
POST	/bindings	Crea un binding entre un exchange y una cola
DELETE	/bindings?exchange=&cola=&routingKey=	Elimina un binding

Los datos inválidos responden 400 con el detalle de cada campo.

Ejemplos (con un JWT de un usuario del grupo ADMIN):

bash
TOKEN=eyJ...
curl -X POST http://localhost:8090/queues \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"nombre":"q.demo","durable":true}'

curl -X POST http://localhost:8090/exchanges \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"nombre":"demo.topic","tipo":"topic","durable":true}'

curl -X POST http://localhost:8090/bindings \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"exchange":"demo.topic","cola":"q.demo","routingKey":"demo.#"}'

curl -X DELETE http://localhost:8090/queues/q.demo -H "Authorization: Bearer $TOKEN"
Variables de entorno

Copiar .env.example a .env (no se versiona).

Variable	Uso
SERVER_PORT	Puerto del servicio (8090 por defecto)
RABBITMQ_HOST, RABBITMQ_PORT, RABBITMQ_VHOST	Broker (en la nube, IP privada de la EC2 del clúster)
RABBITMQ_USERNAME, RABBITMQ_PASSWORD	Credenciales del broker
AWS_REGION, COGNITO_USER_POOL_ID	Validación del JWT (issuer de Cognito)
Ejecutar y probar
bash
mvn clean test       # pruebas
mvn spring-boot:run  # levanta el servicio en el puerto 8090