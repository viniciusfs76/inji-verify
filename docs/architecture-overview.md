# Inji Verify — Visao Geral da Arquitetura

## 1. O que e o Inji Verify

O Inji Verify e uma solucao completa para **verificacao de credenciais digitais verificaveis (Verifiable Credentials)**, desenvolvida pelo MOSIP. Ele permite que organizacoes verifiquem a autenticidade de documentos digitais apresentados por cidadaos, seja por QR code fisico ou por wallet digital.

O projeto e composto por tres camadas principais:

```
+---------------------+
|   inji-verify-sdk   |   Biblioteca React reutilizavel
+---------------------+
          |
          v
+---------------------+
|   verify-service    |   Backend Spring Boot (API REST)
+---------------------+
          |
          v
+---------------------+
|   vcverifier-jar    |   Biblioteca Java de verificacao criptografica
+---------------------+
```

---

## 2. Funcionalidades Suportadas

### 2.1 Metodos de Entrada

| Metodo | Descricao |
|---|---|
| Camera (scan) | Escaneamento de QR code em tempo real via camera do dispositivo |
| Upload de arquivo | Aceita imagens (PNG, JPEG, JPG) e documentos PDF com QR code |
| OpenID4VP (wallet) | Verificacao via wallet digital usando protocolo padronizado |

### 2.2 Fluxos de Verificacao

#### QR Code Direto

A credencial esta embutida no proprio QR code. O fluxo e simples e pode funcionar offline:

```
Usuario apresenta QR --> SDK decodifica --> Backend verifica assinatura --> Resultado
```

#### OpenID4VP (Cross-device)

A credencial esta na wallet digital do usuario, em outro dispositivo:

```
1. App solicita verificacao ao backend
2. Backend gera QR com authorization request
3. Usuario escaneia QR com a wallet (outro dispositivo)
4. Wallet submete VP diretamente ao backend (direct_post)
5. Backend verifica e persiste resultado
6. App obtem resultado via polling
```

#### OpenID4VP (Same-device)

A credencial esta na wallet digital do mesmo dispositivo:

```
1. App solicita verificacao ao backend
2. Backend gera deep link para a wallet
3. App redireciona para a wallet no mesmo dispositivo
4. Wallet submete VP diretamente ao backend
5. App obtem resultado via polling
```

### 2.3 Formatos de Credenciais

| Formato | Algoritmos Suportados |
|---|---|
| LDP-VP (Linked Data Proofs) | Ed25519Signature2018, Ed25519Signature2020, RsaSignature2018 |
| VC+SD-JWT (Selective Disclosure) | RS256, ES256, ES256K, EdDSA |
| DC+SD-JWT | RS256, ES256, ES256K, EdDSA |

### 2.4 Funcionalidades Adicionais

- **Internacionalizacao (i18n)** com suporte a RTL
- **Temas customizaveis**
- **Modo offline** para cenarios sem conectividade
- **DID:web** para identidade descentralizada do verificador

---

## 3. Componentes do Sistema

### 3.1 `inji-verify-sdk` (Frontend)

**Pacote:** `@mosip/react-inji-verify-sdk`
**Tecnologia:** React + TypeScript
**Distribuicao:** npm

O SDK exporta dois componentes React reutilizaveis:

#### `QRCodeVerification`

Componente para verificacao via escaneamento ou upload de QR codes.

```tsx
import { QRCodeVerification } from "@mosip/react-inji-verify-sdk";

<QRCodeVerification
  verifyServiceUrl="https://verifier.example.com"
  clientId="minha-app"
  onVCReceived={(txnId) => buscarResultado(txnId)}
  onError={(err) => tratarErro(err)}
  triggerElement={<button>Escanear Documento</button>}
/>
```

**Props principais:**

| Prop | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| `verifyServiceUrl` | `string` | Sim | URL do backend de verificacao |
| `clientId` | `string` | Sim | Identificador da aplicacao |
| `onError` | `(error) => void` | Sim | Callback de erro |
| `onVCReceived` | `(txnId) => void` | Um dos dois | Recebe transaction ID (recomendado) |
| `onVCProcessed` | `(result) => void` | Um dos dois | Recebe resultado completo |
| `isEnableScan` | `boolean` | Nao | Habilitar camera (default: true) |
| `isEnableUpload` | `boolean` | Nao | Habilitar upload (default: true) |
| `isEnableZoom` | `boolean` | Nao | Habilitar zoom (default: true) |

#### `OpenID4VPVerification`

Componente para verificacao via wallet digital usando OpenID4VP.

```tsx
import { OpenID4VPVerification } from "@mosip/react-inji-verify-sdk";

<OpenID4VPVerification
  verifyServiceUrl="https://verifier.example.com"
  clientId="minha-app"
  presentationDefinitionId="carteira-motorista"
  onVPReceived={(txnId) => buscarResultado(txnId)}
  onQrCodeExpired={() => alert("QR expirou")}
  onError={(err) => tratarErro(err)}
  triggerElement={<button>Verificar com Wallet</button>}
/>
```

**Props principais:**

| Prop | Tipo | Obrigatorio | Descricao |
|---|---|---|---|
| `verifyServiceUrl` | `string` | Sim | URL do backend |
| `clientId` | `string` | Sim | Identificador da aplicacao |
| `onError` | `(error) => void` | Sim | Callback de erro |
| `onQrCodeExpired` | `() => void` | Sim | Callback de QR expirado |
| `onVPReceived` | `(txnId) => void` | Um dos dois | Recebe transaction ID (recomendado) |
| `onVPProcessed` | `(result) => void` | Um dos dois | Recebe resultado completo |
| `presentationDefinitionId` | `string` | Um dos dois | Template predefinido |
| `presentationDefinition` | `object` | Um dos dois | Definicao customizada |
| `protocol` | `string` | Nao | Protocolo (default: `openid4vp://`) |
| `isSameDeviceFlowEnabled` | `boolean` | Nao | Fluxo same-device (default: true) |
| `qrCodeStyles` | `object` | Nao | Customizacao visual do QR |

**Nota de seguranca:** Prefira `onVCReceived`/`onVPReceived` em vez de `onVCProcessed`/`onVPProcessed`. Obtenha os resultados diretamente do backend para garantir integridade dos dados.

---

### 3.2 `verify-service` (Backend)

**Tecnologia:** Java 21, Spring Boot 3
**Distribuicao:** Docker (`mosipid/inji-verify-service`)
**Banco de dados:** PostgreSQL 13

#### Endpoints REST

Contexto base: `/v1/verify`

| Metodo | Endpoint | Descricao |
|---|---|---|
| `POST` | `/vp-request` | Criar VP request (authorization request) |
| `GET` | `/vp-request/{requestId}` | Obter JWT da requisicao |
| `GET` | `/vp-request/{requestId}/status` | Polling de status (long-polling ~55s) |
| `POST` | `/vp-submission/direct-post` | Receber VP da wallet |
| `GET` | `/vp-result/{transactionId}` | Obter resultado da verificacao |
| `GET` | `/vp-definition/{id}` | Obter presentation definition |
| `POST` | `/vc-verification` | Verificar credencial individual |
| `POST` | `/vc-submission` | Submeter credencial para verificacao |
| `GET` | `/did.json` | Servir DID document do verificador |

#### Responsabilidades do Backend

| Responsabilidade | Detalhe |
|---|---|
| Verificacao criptografica | Valida assinaturas Ed25519/RSA via `vcverifier-jar` |
| Checagem de revogacao | Consulta endpoints de status do emissor |
| Gestao de estado | Persiste requests, submissions e resultados no PostgreSQL |
| Long-polling | Mantem conexao aberta ate wallet responder (~55s timeout) |
| Assinatura JWT | Assina authorization requests com chave Ed25519 do keystore P12 |
| DID document | Serve documento DID:web para resolucao de identidade |
| Presentation definitions | Armazena e serve templates de verificacao |

#### Configuracao (Variaveis de Ambiente)

| Variavel | Descricao |
|---|---|
| `DATABASE_HOST` | Hostname do PostgreSQL |
| `DATABASE_PORT` | Porta do PostgreSQL (default: 5432) |
| `DATABASE_NAME` | Nome do banco (default: inji_verify) |
| `INJI_VP_SUBMISSION_BASE_URL` | URL publica do servico |
| `INJI_DID_VERIFY_URI` | URI DID do verificador |
| `INJI_KEYSTORE_FILE_PASS` | Senha do keystore P12 |
| `INJI_VP_REQUEST_LONG_POLLING_TIMEOUT` | Timeout do polling (default: 55000ms) |

---

### 3.3 `vcverifier-jar` (Biblioteca de Verificacao)

**Pacote:** `io.mosip:vcverifier-jar:1.6.0`
**Tipo:** Biblioteca Java standalone (sem dependencia de Spring)

Esta e a camada mais baixa da stack. Executa a verificacao criptografica pura:

```java
CredentialsVerifier verifier = new CredentialsVerifier();
VerificationResult result = verifier.verifyAndGetCredentialStatus(vc);
```

**Capacidades:**
- Verificacao de assinaturas digitais (Ed25519, RSA)
- Parsing de credenciais JSON-LD e SD-JWT
- Validacao de formato e estrutura
- Checagem de status de revogacao (via endpoint do emissor)

---

## 4. SDK vs Backend: Separacao de Responsabilidades

### O que cada camada faz

| Aspecto | SDK (Frontend) | Backend (Servidor) |
|---|---|---|
| **Executa onde** | Browser do usuario | Servidor (Docker/K8s) |
| **Linguagem** | TypeScript / React | Java 21 / Spring Boot |
| **Criptografia** | Nenhuma | Assinaturas, JWT, DID |
| **Persistencia** | Nenhuma (stateless) | PostgreSQL |
| **I/O de hardware** | Camera, filesystem | Nenhum |
| **Verificacao** | Delega ao backend | Fonte de verdade |

### Por que o backend nao pode ser apenas um SDK

O protocolo OpenID4VP e **fundamentalmente distribuido** — envolve tres partes (app, servidor, wallet) comunicando-se via HTTP:

```
+--------+          +-----------+          +--------+
|  App   | --(1)--> |  Servidor | <--(3)-- | Wallet |
| (SDK)  | <--(5)-- | (backend) | --(2)--> |(holder)|
+--------+          +-----------+          +--------+
```

**Requisitos que exigem servidor:**

1. **URL publica para wallets** — a wallet precisa de um endpoint acessivel na internet para submeter a VP
2. **DID resolvivel** — `did:web:example.com` exige que `https://example.com/did.json` esteja acessivel
3. **Persistencia de estado** — o estado precisa sobreviver entre a geracao do QR e a resposta da wallet
4. **Long-polling** — o SDK frontend espera resposta por ate 55 segundos

**Excecao:** Para verificacao de QR code direto (credencial embutida), a `vcverifier-jar` resolve tudo localmente, sem servidor.

---

## 5. Estrutura do Repositorio

```
inji-verify/
|-- inji-verify-sdk/          # SDK React (npm package)
|   |-- src/
|   |   |-- components/       # QRCodeVerification, OpenID4VPVerification
|   |   |-- utils/            # API calls, data processing, constants
|   |   |-- types/            # TypeScript type definitions
|   |   +-- assets/           # SVG icons
|   +-- __tests__/            # Testes unitarios
|
|-- verify-service/            # Backend Spring Boot
|   +-- src/main/java/io/inji/verify/
|       |-- controller/       # REST controllers
|       |-- services/         # Business logic
|       |-- models/           # JPA entities
|       |-- dto/              # Data transfer objects
|       |-- enums/            # Enumerations
|       |-- exception/        # Exception handling
|       +-- utils/            # Utilities (DID, security, etc.)
|
|-- inji-verify/               # Aplicacao web principal (React)
|   |-- src/
|   |   |-- components/       # UI components
|   |   |-- pages/            # Paginas (Home, Scan, Upload, etc.)
|   |   |-- utils/            # Helpers e configuracao
|   |   +-- locales/          # Arquivos de traducao (i18n)
|   +-- themes/               # Temas customizaveis
|
|-- docker-compose/           # Docker Compose para deploy local
|-- db_scripts/               # Scripts DDL do banco de dados
|-- helm/                     # Charts Helm para Kubernetes
|-- api-test/                 # Testes automatizados de API
|-- ui-test/                  # Testes automatizados de UI
+-- utilities/                # Utilitarios (geracao de QR codes de teste)
```

---

## 6. Deploy

### Docker Compose (Desenvolvimento Local)

```yaml
services:
  verify-service:              # Backend (porta 8080)
  verify-ui:                   # Frontend (porta 3000)
  postgres:                    # Banco de dados (porta 5432)
```

### Kubernetes (Producao)

- Charts Helm disponiveis em `helm/`
- Imagens Docker publicadas no registry MOSIP
- Configuracao via ConfigMaps e Secrets

---

## 7. Stack Tecnologica

### Frontend (SDK + App Web)

| Tecnologia | Uso |
|---|---|
| React 18 | Framework UI |
| TypeScript | Tipagem estatica |
| zxing-wasm | Leitura de QR code (WebAssembly) |
| pdfjs-dist | Parsing de PDF no browser |
| qrcode.react | Geracao de QR code |
| i18next | Internacionalizacao |
| MUI + Ant Design | Componentes de UI |

### Backend

| Tecnologia | Uso |
|---|---|
| Java 21 | Linguagem |
| Spring Boot 3 | Framework web |
| Spring Data JPA | Persistencia |
| Nimbus JOSE JWT | Assinatura e verificacao JWT |
| Bouncy Castle | Criptografia (Ed25519) |
| vcverifier-jar | Verificacao de credenciais |
| PostgreSQL 13 | Banco de dados |
