# Pet Bakery — API Gateway

Spring Cloud Gateway for the Pet Bakery microservices.

## Services & Ports

| Service         | Port   | Routes                                                                 |
|-----------------|--------|------------------------------------------------------------------------|
| **API Gateway** | `8090` | —                                                                      |
| **Order Service** | `8080` | `/api/v1/orders/**`, `/api/v1/admin/orders/**`, `/api/v1/operators/orders/**` |
| **User Service**  | `8081` | `/api/v1/users/**`, `/api/v1/admin/users/**`, `/api/v1/operators/users/**`   |
| **Auth Service**  | `8082` | `/api/v1/auth/**`                                                      |
| **Redis**         | `6379` | —                                                                      |

## Repositories

| Service         | Link |
|-----------------|------|
| API Gateway     |      |
| Order Service   |      |
| User Service    |      |
| Auth Service    |      |
