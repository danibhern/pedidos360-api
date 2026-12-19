# Pedidos360 · API (Backend)

![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-Node.js-FF9900?style=flat&logo=awslambda&logoColor=white)
![DynamoDB](https://img.shields.io/badge/AWS_DynamoDB-NoSQL-4053D6?style=flat&logo=amazonynamodb&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat&logo=node.js&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=flat)

Backend de **Pedidos360**, una plataforma de gestión de pedidos en la nube.
Contiene las funciones **AWS Lambda** que exponen la API REST protegida
mediante **Microsoft Entra ID** (JWT/OAuth2) y la interfaz con **DynamoDB**.

> ⚠️ **Estado del despliegue:** las funciones ya existen y fueron probadas
> directamente en AWS Lambda. Este repositorio **no** configura un despliegue
> automático desde GitHub; los cambios subidos no se despliegan automáticamente.

---

## 🏗️ Arquitectura del ecosistema Pedidos360

Este repositorio es la capa de negocio/API de **Pedidos360**, un ecosistema
de gestión de pedidos en la nube:

| Repositorio | Rol en el ecosistema |
|---|---|
| **[pedidos360-frontend](https://github.com/danibhern/pedidos360-frontend)** | 🖥️ Frontend — SPA React que consume esta API |
| **[pedidos360-api](https://github.com/danibhern/pedidos360-api)** | ⚙️ **Este repo** — API REST (Lambda + DynamoDB) |
| **[pedidos360-kafka](https://github.com/danibhern/pedidos360-kafka)** | 📨 Mensajería — Eventos asíncronos (Kafka + SNS/SQS) |
| **[pedidos360-entra-id-starter](https://github.com/danibhern/pedidos360-entra-id-starter)** | 🚀 Starter kit con MSAL + API Gateway (archivado) |

### Flujo de la API

```
┌──────────────────┐   JWT (Entra ID)    ┌─────────────────────────┐
│   Frontend SPA   │ ──────────────────▶ │  AWS API Gateway (HTTP) │
│  (React + Vite)  │ ◀────────────────── │  Authorization: Bearer  │
└──────────────────┘      JSON           └───────────┬─────────────┘
                                                     │ Invoke
                                                     ▼
                                          ┌─────────────────────┐
                                          │  AWS Lambda (Node)  │
                                          │  src/*.mjs          │
                                          └───────────┬─────────┘
                                                      │ Put/Get/Scan/Update
                                                      ▼
                                          ┌─────────────────────┐
                                          │  DynamoDB           │
                                          │  · Pedidos360Catalog│
                                          │  · Pedidos360Orders │
                                          └─────────────────────┘
```

- El **API Gateway** valida el JWT emitido por Entra ID antes de invocar la
  función; el Lambda recibe los roles/claims ya resueltos.
- Cada archivo `src/*.mjs` es un handler independiente desplegable como
  Lambda (un Lambda por operación de catálogo o pedido).

---

## 📁 Estructura

```
pedidos360-api/
├── src/
│   ├── catalog-create.mjs     # Crear producto (Admin)
│   ├── catalog-update.mjs     # Actualizar producto (Admin)
│   ├── catalog-delete.mjs     # Desactivar producto (Admin)
│   ├── catalog-list.mjs       # Listar catálogo (Scan + sort)
│   ├── orders-create.mjs      # Crear pedido (Cliente)
│   └── orders-list.mjs        # Listar pedidos (por rol/estado)
├── package.json
└── package-lock.json
```

### Tablas DynamoDB

| Tabla | Uso |
|---|---|
| `Pedidos360Catalog` | Productos del catálogo (productId, nombre, stock, active) |
| `Pedidos360Orders` | Pedidos con su estado y trazabilidad |

### Convenciones del código

- **CommonJS** (`type: "commonjs"`) con módulos `.mjs` de ES Modules.
- Manejo de errores con `jsonResponse(statusCode, payload)`.
- Roles normalizados con `getRoles()` (acepta array o string separados por
  coma) para la autorización por claim.

---

## 🛠️ Stack tecnológico

| Tecnología | Función |
|---|---|
| AWS Lambda | Ejecución serverless de cada operación |
| Amazon API Gateway | Front-door HTTP + validación de JWT |
| Amazon DynamoDB | Persistencia NoSQL |
| Microsoft Entra ID | Identidad, OAuth2 y claims de roles |
| Node.js + AWS SDK v3 | Lógica de negocio y acceso a datos |

![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat&logo=node.js&logoColor=white)
![AWS SDK](https://img.shields.io/badge/AWS_SDK-v3-FF9900?style=flat&logo=amazonaws&logoColor=white)

---

## 🚀 Instalación y ejecución

> Las funciones fueron diseñadas para ejecutarse **dentro de AWS Lambda** con
> credenciales temporales (roles IAM). Para probarlas localmente se requiere
> configurar credenciales de AWS con permisos sobre las tablas.

```bash
# 1. Clonar el repositorio
git clone https://github.com/danibhern/pedidos360-api.git
cd pedidos360-api

# 2. Instalar dependencias
npm install

# 3. Verificar sintaxis de cada handler
for f in src/*.mjs; do node --check "$f"; done
```

Para el despliegue individual, empaqueta cada archivo con sus dependencias y
súbelo a Lambda como handler `index.handler`:

```bash
zip function.zip src/orders-create.mjs node_modules -r
```

---

## 🔐 Seguridad

- Los secretos y credenciales **nunca** se suben al repositorio (ver
  `.gitignore`).
- La autorización se resuelve por claims del JWT (roles) en el API Gateway.
- Las credenciales de Lambda se obtienen del rol de ejecución (IAM), no de
  variables locales.

---

## 📄 Licencia

MIT — ver archivo [LICENSE](LICENSE) si se agrega.