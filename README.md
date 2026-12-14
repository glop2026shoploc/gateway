# gateway

**Point d'entrée unique** de l'application glop (Spring Cloud Gateway).
Le navigateur ne parle qu'à la gateway, qui redirige chaque requête vers le bon service selon l'URL.

| Chemin | Redirigé vers |
|---|---|
| `/api/users/**` | users |
| `/api/fidelity/**` | fidelity |
| `/api/statistiques/**` | statistiques |
| `/api/commande/**` | commande |
| `/api/catalogue/**` | catalogue |
| `/**` (tout le reste) | front |

Les routes sont définies dans `src/main/resources/application.yaml`.

### Son rôle, concrètement

- **Sur le serveur**, c'est le **seul conteneur qui ouvre un port** (8080, `glop-infra/gateway/compose.server.yaml`) : les API, le front et les bases ne sont joignables que dans le réseau Docker.
- Elle **transmet** sans rien vérifier : pas de contrôle du JWT (chaque service le fait), pas de limite de débit.
- Les **appels du front vers les API ne passent pas par elle** : le serveur Next.js appelle directement `http://<service>-api:8080/api/<service>` dans le réseau Docker. Ce qui passe par elle : les pages du site, les **photos des produits** (`/api/catalogue/images/{id}`) et les appels faits depuis Bruno / Postman.
- En local, on peut s'en passer (chaque service a son port), mais tester par http://localhost:8080 reproduit le chemin du serveur.

## Lancer en local

```bash
./mvnw spring-boot:run      # → http://localhost:8080
```

Par défaut, la gateway redirige vers les services sur `localhost:8081` à `8085` et le front sur `localhost:3000`
(lancés depuis IntelliJ ou depuis glop-infra).

Exemple : http://localhost:8080/api/users/swagger-ui.html → http://localhost:8081/api/users/swagger-ui.html

## Eureka

Depuis la racine du projet, lancer les deux applications eureka-server et gateway

```bash
.\mvnw.cmd spring-boot:run
```

Interface Eureka : http://localhost:8761

Eureka est facultatif : les routes utilisent des URL fixes (variables ci-dessous). Sans eureka-server lancé, la gateway fonctionne mais écrit des erreurs de connexion à Eureka dans ses logs.


## Dans Docker (glop-infra / serveur)

Les adresses sont remplacées par des variables d'environnement :

| Variable | Valeur dans Docker |
|---|---|
| `USERS_URL` | `http://users-api:8080` |
| `FIDELITY_URL` | `http://fidelity-api:8080` |
| `STATISTIQUES_URL` | `http://statistiques-api:8080` |
| `COMMANDE_URL` | `http://commande-api:8080` |
| `CATALOGUE_URL` | `http://catalogue-api:8080` |
| `FRONT_URL` | `http://front:3000` |
| `CORS_ALLOWED_ORIGINS` | origines autorisées pour `/api/**` (dev) |
