<h1 align="center">Trustless Academic Records</h1>
<p align="center">
  <em>Issue, approve, and verify student activity credentials on a permissioned blockchain, with certificate files on IPFS.</em>
</p>
<p align="center">
  Code behind the IEEE 3ICT 2025 paper<br>
  <a href="https://doi.org/10.1109/3ICT68299.2025.11442139"><strong>Towards Trustless Academic Records in Higher Education: Integrating Blockchain and IPFS for Verifiable Student Credentials</strong></a>
</p>
<p align="center">
  <img src="docs/verify.png" width="880" alt="Validate QR Code page showing a demo student, two approved activities, and a total of 25 credit points">
</p>
<p align="center">
  <sub>The public verification page reading demo records from a local four-node Besu network. No wallet is connected.</sub>
</p>

---

Certificates for competitions, seminars, and other non-curricular work are easy to forge and slow to check by hand. In this system a student submits a certificate, the student association approves it, and the record is written to a smart contract. Anyone given the student's QR code can then look up the approved records without an account.

> **Status:** research prototype, not maintained for production. Dependencies date from 2024, and GitHub reports several hundred dependency alerts across the npm lockfiles, about half of them in `frontend/`. Run it locally only.

## How it works

```mermaid
sequenceDiagram
    actor S as Student
    actor H as HMJ
    actor B as BEM
    actor V as Verifier
    participant W as React app
    participant I as IPFS (via thirdweb)
    participant C as SKKM contract on Besu

    Note over S,C: Issue
    S->>W: Certificate file and activity details
    W->>I: Upload file
    I-->>W: ipfs:// URI
    W->>C: submitSKKM(details, URI)
    H->>C: verifySKKM (accept or reject)
    H->>C: validateSKKM (set final credit points)
    S->>C: generateQRCode (needs the minimum points)
    S->>C: submitQRCode
    B->>C: validateQRCodeByBEM

    Note over V,C: Verify
    V->>W: Enter QR code
    W->>C: getSKKMByQRCode (read only)
    C-->>W: Approved records and IPFS URIs
    W-->>V: Student, activities, points, approval stage
```

**SKKM** is the student activity credit. **HMJ** is the departmental student association and **BEM** is the student executive board ("SEB" in the interface). Users sign their own transactions in the browser wallet, so there is no application server. The contract checks the caller's role on every write. Four Besu validators agree on blocks with QBFT, and gas is free.

## What is in each folder

| Path | Contents |
|---|---|
| `backend/web3/` | The `SKKM.sol` contract, Hardhat config, deploy script, and tests |
| `backend/QBFT-Network/scripts/` | Numbered scripts that create, start, check, and stop the Besu network |
| `backend/QBFT-Network/quorum-explorer/` | Third-party block explorer from [Consensys](https://github.com/Consensys/quorum-explorer), under its own [Apache 2.0 license](backend/QBFT-Network/quorum-explorer/LICENSE) |
| `frontend/` | The React app for students, HMJ, BEM, admins, and public verification |

**Stack:** Solidity 0.8.17, Hardhat, Hyperledger Besu (QBFT), React 18, Vite, Tailwind CSS, thirdweb SDK, ethers 5, IPFS.

## Run it

You need [Besu](https://besu.hyperledger.org/) with Java 21, Node.js with npm, `jq`, and `curl`. These steps were last run in December 2026 with Besu 24.9.1 and Node.js 24. MetaMask login and IPFS upload were not part of that run. Each step starts from the repository root.

**1. Start the network**

> [!WARNING]
> Run these from `backend/QBFT-Network`. `0_firstSetup.sh` deletes everything in the current directory except `scripts` and `quorum-explorer`. `5_stopAllNodes.sh` force-kills every process on the machine whose command line contains `besu` or `npm run dev`.

```bash
cd backend/QBFT-Network
export BESU_TX_POOL=sequenced BESU_TX_POOL_LIMIT_BY_ACCOUNT_PERCENTAGE=1
echo yes | bash scripts/0_firstSetup.sh   # default config: 4 nodes, chain ID 1337
bash scripts/1_generateNodeKeys.sh
bash scripts/2_setupQBFT.sh
bash scripts/3_startAllNodes.sh           # also installs and starts the explorer
bash scripts/4_confirmAllNetwork.sh       # expect 4 validators on every node
```

The two `BESU_` settings matter: with Besu's default pool, only Node-1 includes these zero-fee transactions, so each one can wait about 20 seconds. RPC is on port 8545 and the explorer is at `http://localhost:25000`.

**2. Test and deploy the contract**

Hardhat needs nine account keys. Throwaway ones are fine because gas is free:

```bash
cd backend/web3
npm ci
for role in SUPERADMIN STUDENT_TI STUDENT_AN HMJ_TI HMJ_AN ADMIN_TI ADMIN_AN BEM_TI BEM_AN; do
  export PRIVATE_KEY_$role=0x$(openssl rand -hex 32)
done
npx hardhat test test/function/*.js                     # in memory, a few seconds
npx hardhat test test/blockchain/*.js --network besu    # on the network, several minutes
npx hardhat run scripts/deploy.js --network besu        # prints the contract address
```

The `SUPERADMIN` account deploys the contract and adds the first users. Keep its key if you want to log in with it.

**3. Start the frontend**

```bash
cd frontend
npm ci
VITE_CONTRACT_ADDRESS=<address from step 2> npm run dev
```

Open `http://localhost:5173/skkm/validation` to verify a QR code. To submit certificates, also set `VITE_CLIENT_ID` to a [thirdweb](https://thirdweb.com/) client ID, which IPFS uploads use. To log in, import an account key into MetaMask and use chain ID 1337 at `http://localhost:8545`.

## Known issues

- **Loading screen hangs.** The app often misses the browser's `load` event, on reload and in production builds. Run `window.dispatchEvent(new Event("load"))` in the browser console to continue.
- **QR codes mix between students.** `submitQRCode` and `getQRCodeByStudent` use the newest QR code in the contract, not the caller's. If a second student generates a code before the first submits, the wrong record is updated.

## Cite

By Yan Watequlis Syaifudin, Abiyasa Putra Prasetya, Raihan Hidayatullah Djunaedi, Pramana Yoga Saputra, Hein Htet, Asep Sunandar, Salies Apriliyanto, Vipkas Al Hadid Firdaus, and Maskur.

```bibtex
@inproceedings{syaifudin2025trustless,
  author    = {Syaifudin, Yan Watequlis and Prasetya, Abiyasa Putra and Djunaedi, Raihan Hidayatullah and Saputra, Pramana Yoga and Htet, Hein and Sunandar, Asep and Apriliyanto, Salies and Firdaus, Vipkas Al Hadid and Maskur},
  title     = {Towards Trustless Academic Records in Higher Education: Integrating Blockchain and {IPFS} for Verifiable Student Credentials},
  booktitle = {2025 International Conference on Innovation and Intelligence for Informatics, Computing, and Technologies (3ICT)},
  year      = {2025},
  month     = nov,
  pages     = {1--8},
  publisher = {IEEE},
  doi       = {10.1109/3ICT68299.2025.11442139}
}
```
