# RabbitMQ Management avec Docker

Gestion complète de RabbitMQ : Exchange, Queue, Binding, Publish, Consume.

## Technologies

- **RabbitMQ 3.x**
- **Docker & Docker Compose**
- **Management Plugin**

## Fonctionnalités

- Configuration d'Exchanges (Direct, Topic, Fanout, Headers)
- Création et gestion de Queues
- Binding Queue-Exchange
- Publication de messages
- Consommation de messages
- Interface de management Web

## Démarrage

```bash
docker-compose up -d
```

## Accès

**RabbitMQ Management UI:**
- URL : `http://localhost:15672`
- User : `guest`
- Password : `guest`

**AMQP Port:** `5672`

## Types d'Exchanges

### 1. Direct Exchange
Routage par clé exacte.

### 2. Topic Exchange
Routage par pattern (wildcards : `*`, `#`).

### 3. Fanout Exchange
Broadcast à toutes les queues liées.

### 4. Headers Exchange
Routage par headers de message.

## Opérations Basiques

### Créer un Exchange

Via UI Management ou API :
```bash
curl -u guest:guest -X PUT http://localhost:15672/api/exchanges/%2F/my_exchange \
  -H "content-type:application/json" \
  -d '{"type":"direct","durable":true}'
```

### Créer une Queue

```bash
curl -u guest:guest -X PUT http://localhost:15672/api/queues/%2F/my_queue \
  -H "content-type:application/json" \
  -d '{"durable":true}'
```

### Créer un Binding

```bash
curl -u guest:guest -X POST http://localhost:15672/api/bindings/%2F/e/my_exchange/q/my_queue \
  -H "content-type:application/json" \
  -d '{"routing_key":"my_key"}'
```

## Monitoring

L'interface de management permet de :
- Visualiser les messages en temps réel
- Surveiller les connexions
- Analyser les performances
- Gérer les utilisateurs et permissions

## Auteur

**MECHACH MAROUANE**
