# MedChain

Blockchain-based medical records system built with Java/Spring Boot, Solidity, and React.js. Patient data is AES-256 encrypted off-chain; access control is enforced by an Ethereum smart contract on a local Ganache network.

## What it does

- Doctors create patient records — the encrypted data goes into an H2/MySQL database, and the SHA-256 hash of that encrypted data is written to the blockchain
- Access control is role-based: only the creating doctor, the assigned nurse, and the patient can read a record
- Inter-hospital transfers work through a two-step flow (initiate → accept) with a 72-hour expiry window
- Every read and write is logged on-chain as an audit trail

## Stack

| Layer | Tech |
|-------|------|
| Smart contract | Solidity 0.8.19, Hardhat, Ganache |
| Backend | Java 17, Spring Boot 3, Web3j, JPA |
| Encryption | AES-256/CBC + SHA-256 hash on-chain |
| Database | H2 (dev) / MySQL (prod) |
| Frontend | React.js |

## Project structure

```
medchain/
├── contracts/          # Solidity smart contract
│   └── MedChain.sol
├── hardhat/            # Deployment scripts
│   ├── hardhat.config.js
│   └── scripts/deploy.js
├── backend/            # Spring Boot API
│   └── src/main/java/com/example/demo/
│       ├── MedChainApplication.java
│       ├── MedicalRecordService.java
│       ├── blockchain/     # Web3j contract wrapper
│       ├── controller/     # REST endpoints
│       ├── encryption/     # AES-256 + hash
│       ├── model/          # JPA entities
│       ├── dto/
│       └── repository/
└── frontend/           # React dashboard
    └── src/
        ├── pages/DoctorDashboard.js
        ├── pages/LoginPage.js
        ├── context/AuthContext.js
        └── api/api.js
```

## Running locally

### 1. Start Ganache

Download [Ganache desktop](https://trufflesuite.com/ganache/) and start a new workspace on port `8545`.

### 2. Deploy the contract

```bash
cd hardhat
npm install
npx hardhat run scripts/deploy.js --network ganache
```

Copy the contract address from the output.

### 3. Configure the backend

Open `backend/src/main/resources/application.properties` and set:

```properties
ethereum.contract.address=<address from step 2>
ethereum.wallet.private-key=<Account 0 private key from Ganache>
ethereum.mock.enabled=false
```

The private key icon next to each account in the Ganache UI shows the key.

### 4. Start the backend

```bash
cd backend
./mvnw spring-boot:run
```

API runs on `http://localhost:8080`. H2 console at `http://localhost:8080/h2-console`.

### 5. Start the frontend

```bash
cd frontend
npm install
npm start
```

App runs on `http://localhost:3000`.

## Demo accounts (auto-seeded)

| Role    | Email                   | Password    | Wallet |
|---------|-------------------------|-------------|--------|
| Doctor  | doctor@hospital.com     | doctor123   | 0xE4d9... |
| Nurse   | nurse@hospital.com      | nurse123    | 0x79D8... |
| Patient | patient@email.com       | patient123  | 0x0F85... |
| Admin   | admin@medchain.com      | admin123    | 0x3C45... |

These wallet addresses map to accounts 0–3 in Ganache by default. If your Ganache workspace has different addresses, update them in `MedChainApplication.java` and `deploy.js`.

## Mock mode

If Ganache is not running, the backend defaults to `ethereum.mock.enabled=true`. In mock mode all blockchain calls return fake IDs so you can test the REST API and encryption flow without a running chain.

## API endpoints

```
POST   /api/login
GET    /api/health

POST   /api/records                          # create record
GET    /api/records/{blockchainRecordId}      # get record (checks access on-chain)
GET    /api/records/patient/{walletAddress}   # list patient records
POST   /api/records/{id}/transfer            # initiate inter-hospital transfer
POST   /api/records/transfer/{id}/accept     # accept transfer

GET    /api/users
GET    /api/users/wallet/{walletAddress}
```

All record endpoints require an `X-User-Email` header for identity.

## How the encryption works

1. Doctor submits medical data as JSON
2. Backend encrypts it with AES-256/CBC using the key in `application.properties`
3. SHA-256 hash of the encrypted blob is computed
4. The hash is written to the smart contract (`createRecord`)
5. Encrypted data is stored in the database
6. On read, the backend fetches the on-chain hash and compares it to the stored data — any tampering fails this check

## Switching to MySQL

Uncomment the MySQL section in `application.properties` and comment out the H2 section. Change `ddl-auto` to `update` so the schema persists between restarts.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/medchain?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```
