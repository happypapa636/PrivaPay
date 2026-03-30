# PrivaPay

## Encrypted On-Chain Payroll for Stablecoin Teams

PrivaPay is our WaveHack build for the privacy-by-design dApp buildathon, focused on confidential stablecoin payroll, encrypted salary execution, and selective disclosure for compliance.

PrivaPay is our privacy-first payroll application built for teams that want to pay employees, contractors, and contributors on-chain without exposing salary amounts publicly.

The core problem is simple: blockchains are transparent by default, but payroll should not be. Salary data is sensitive. Contractor payouts are sensitive. Treasury movements tied to compensation are sensitive. A company may want the speed and global settlement benefits of stablecoins, but it does not want every wallet, competitor, employee, or outsider to see exactly who got paid and how much.

That is the gap PrivaPay solves.

We are building PrivaPay as a confidential payroll system where payment logic runs on-chain, salary amounts stay encrypted, employees can privately verify that they received their payment, and auditors can get selective disclosure when compliance is required. Instead of choosing between transparency and usability, we are designing a system where privacy, compliance, and on-chain execution work together.

This project sits at the intersection of:

- Private Payments
- Stablecoin payroll
- RWA and compliance infrastructure
- Privacy-first financial applications

## What This App Does

PrivaPay allows a company to run payroll on-chain in a way that keeps compensation data private while still keeping the system auditable and verifiable.

With PrivaPay, a company can:

- fund a payroll treasury with stablecoins
- create payroll cycles for employees or contractors
- encrypt salary amounts before they are submitted
- execute payroll on-chain
- let each employee privately view or prove their own payout
- let auditors verify totals or approved records through selective disclosure

This means the payment event is real, settled, and on-chain, but the most sensitive piece of information, the amount tied to each person, does not become public forever.

## Why PrivaPay Exists

Most on-chain payment tools work well for treasury transfers, but they are not built for payroll. In payroll, transparency becomes a liability.

The existing pain points are clear:

- public wallets expose compensation patterns
- companies do not want salary benchmarks visible to the world
- employees do not want their compensation linked to their wallet activity
- contractors across borders need faster and cheaper payroll rails
- finance teams still need proof, reporting, and auditability
- compliance teams need selective access, not total public exposure

So the real challenge is not just sending money. The real challenge is sending money with privacy, correctness, role-based visibility, and compliance support.

That is exactly why this app matters.

## The Big Idea

The big idea behind PrivaPay is that payroll should be confidential by default and auditable by permission.

Instead of storing or transmitting raw salary information through a transparent flow, PrivaPay encrypts sensitive payroll values and uses privacy-preserving on-chain infrastructure to process those payments. Employees only see what they are allowed to see. Auditors only see what they are authorized to see. The company still gets the benefits of programmable stablecoin payroll, and the blockchain still acts as the final settlement layer.

This makes PrivaPay much more than a payment dashboard. It becomes a privacy-native payroll rail for web3-native companies, distributed teams, DAOs with contributors, and global organizations using stablecoins for operational finance.

## Who This Is For

PrivaPay is built for:

- web3 startups paying global teams in stablecoins
- remote-first companies managing contractor payroll across borders
- DAOs paying contributors without exposing every compensation amount
- treasury teams that want programmable payroll on-chain
- finance and compliance teams that need selective disclosure
- organizations that want privacy-first architecture from day one

## Why This Matters Now

Privacy has usually been treated as something teams try to bolt on later. That approach breaks down in products dealing with compensation, sensitive transactions, and internal financial operations.

PrivaPay is being designed from the beginning as a privacy-by-design application. That matters because once a payroll system exposes payment data publicly, that exposure is permanent. We are not trying to patch confidentiality onto a transparent system after the fact. We are building the confidentiality model into the product architecture itself.

This is also why PrivaPay fits the Fhenix ecosystem so well. Fhenix enables computation on encrypted data, and Privara extends privacy-preserving application design for payment flows. Together, they make it possible to build a payroll system where privacy is not a UI trick or off-chain promise, but part of the actual system design.

## Product Vision

Our vision for PrivaPay is to become the private payroll operating layer for internet-native companies.

In the short term, PrivaPay helps companies run confidential stablecoin payroll in a secure and compliant way.

In the long term, the same architecture can expand into:

- contractor invoice settlement
- confidential vendor payments
- private treasury disbursements
- internal bonus distributions
- cross-border team compensation
- selective-disclosure financial reporting

Payroll is the first use case, but the architecture is broader than payroll alone.

## How PrivaPay Works

PrivaPay follows a privacy-first payroll flow:

1. A company admin creates an organization or payroll workspace.
2. The company funds a treasury wallet or payroll vault with stablecoins.
3. Employee or contractor payment data is prepared for a payroll cycle.
4. Sensitive salary amounts are encrypted before on-chain submission.
5. The payroll contract records encrypted payment data and executes the payroll cycle.
6. Employees can privately access their own payment information using authorized decryption or proof-based access.
7. Auditors or compliance reviewers can access scoped records using selective disclosure permissions instead of broad public visibility.

The important design principle is that plaintext salary information never becomes the thing that gets casually exposed through the app, the chain, or a public explorer.

## End-to-End User Flow

### 1. Company Admin Flow

The admin logs into the dApp, connects a wallet, and creates a payroll cycle. They add recipients, assign payroll amounts, choose the payout asset, and confirm the cycle. Before the transaction is finalized, the sensitive values are encrypted through the privacy layer. The payroll cycle is then submitted and executed on-chain.

The admin can still see company-level summaries, cycle status, total funded amount, and payroll completion state, but they do not need every downstream view to be public.

### 2. Employee Flow

The employee connects their wallet to the PrivaPay app and opens their payroll record. The app verifies that they are the intended recipient, and only then shows the relevant confidential payout data. The employee can confirm receipt, access their own payment history, and prove they were paid without publicly revealing the amount to everyone else.

### 3. Auditor or Compliance Flow

An authorized auditor receives selective disclosure access instead of global visibility. That means the system can expose exactly what is required for review, such as cycle totals, approved records, or a controlled set of salary entries, without turning the entire payroll system into a public spreadsheet on-chain.

This is one of the strongest parts of the product design: privacy and auditability are not enemies here. They are both part of the system.

## What Stays Private and What Becomes Visible

| Data | Visibility | Reason |
| --- | --- | --- |
| Employee wallet address | Limited / role-based | Needed for payout routing, but must not expose full compensation context |
| Salary amount | Encrypted | This is the most sensitive payroll field |
| Payroll cycle metadata | Partially visible | Needed for operational tracking and settlement |
| Company treasury funding | Visible at settlement level | Funding and on-chain movement can remain verifiable |
| Employee payout proof | Private or selectively shareable | Employees may need to prove payment without revealing salary publicly |
| Audit records | Selective disclosure | Only authorized reviewers should see regulated details |

## Best Architecture for PrivaPay

The best architecture for PrivaPay is a modular privacy-first architecture with client-side encryption, encrypted on-chain state, selective disclosure controls, and only lightweight off-chain services for indexing and UX support.

This architecture is the right fit because:

- payroll requires confidentiality at the data level
- settlement remains verifiable and programmable on-chain
- the app minimizes trust in any backend
- auditors need scoped access rather than public exposure
- employees need private self-service access

So the architecture is built around four clear layers:

1. Client application layer
2. Privacy and encryption layer
3. On-chain payroll execution layer
4. Compliance, indexing, and reporting layer

## Architecture Overview

```mermaid
flowchart TB
    A["Company Admin Dashboard"] --> B["Client-side Encryption Layer"]
    H["Employee Portal"] --> B
    I["Auditor Portal"] --> J["Selective Disclosure Access"]
    B --> C["Fhenix / CoFHE Integration"]
    B --> D["Privara Payment Flow Layer"]
    C --> E["Encrypted Payroll Contracts"]
    D --> E
    E --> F["Stablecoin Treasury / Payroll Vault"]
    E --> G["Access Control + Payroll Records"]
    G --> H
    G --> I
    K["Optional Indexer / Notifications / Reporting Cache"] --> A
    K --> H
    K --> I
```

## Layer-by-Layer Architecture

### 1. Client Application Layer

This is the user-facing dApp used by admins, employees, and auditors.

Its job is to:

- handle wallet connections
- create payroll cycles
- collect recipient and payment details
- trigger encryption before submission
- display private payroll views based on role and permission
- surface payroll status, summaries, and historical activity

The frontend is role-aware from the start. The app is not one generic dashboard. It is three product surfaces inside one system:

- company admin dashboard
- employee self-service portal
- auditor and compliance review interface

### 2. Privacy and Encryption Layer

This is the most important layer in the whole product.

Sensitive values such as salary amounts are encrypted before they are committed into the confidential payroll flow. This is where Fhenix tooling and the CoFHE stack are critical. They allow the application to work with encrypted state instead of forcing every important payroll value into plaintext.

This layer is responsible for:

- encrypting salary inputs client-side
- managing user permissions for decryption or access
- enforcing selective visibility across roles
- supporting proof of payment without public disclosure

This layer is also where Privara fits naturally, because Privara is aligned with confidential payment flows and compliant financial primitives at the application layer.

### 3. On-Chain Payroll Execution Layer

This layer contains the smart contracts that actually run the payroll logic.

The contracts handle:

- payroll cycle creation
- funding validation
- recipient registration
- encrypted salary references or encrypted values
- batch payroll execution
- payment state tracking
- access control for payroll records
- audit permit handling

This layer is where we preserve the core promise of the app: payroll is not just simulated in a backend database, it is actually settled and recorded on-chain.

### 4. Compliance, Indexing, and Reporting Layer

This layer stays lightweight and non-custodial.

Its job is not to own trust. Its job is to make the product usable.

This layer can support:

- transaction indexing
- payroll history aggregation
- notifications
- export views for authorized teams
- filtered dashboards
- search and pagination
- optional reporting caches

This layer never becomes the place where raw sensitive salary data lives in plaintext by default. If we use off-chain support services, they stay minimal, scoped, and privacy-aware.

## Smart Contract Architecture

The smart contract design for PrivaPay is modular instead of putting everything into one monolithic contract.

The cleanest contract architecture is:

### `OrganizationRegistry`

Stores company-level registration, admin roles, and organization metadata.

### `PayrollTreasury`

Holds or manages the stablecoin treasury used to fund payroll cycles. This contract can validate available funds before payroll execution.

### `PayrollManager`

Creates payroll cycles, stores encrypted payroll references, maps recipients to payroll entries, and triggers execution.

### `AccessController`

Manages which wallet can access which confidential payroll view. This is where employee-level access and auditor-level scoped permissions are enforced.

### `AuditModule`

Handles selective disclosure workflows for compliance, reporting, and review access without exposing every record to everyone.

This modular design makes the system easier to secure, upgrade, test, and reason about.

## Technical Stack

PrivaPay is built around a stack that matches the privacy-first goal instead of forcing a normal web2 architecture onto a confidential app.

### Frontend

- Next.js with React for the dApp interface
- TypeScript for type safety
- wagmi-style wallet integration patterns
- role-aware dashboards for admins, employees, and auditors

### Privacy Stack

- Fhenix encrypted smart contract infrastructure
- `@cofhe/sdk` for encryption, decryption, and permits
- `@cofhe/react` for frontend integration

### Payment and Confidential App Layer

- `@reineira-os/sdk` for confidential payment flow design
- stablecoin-based payroll rails
- programmable transfer and compliance-oriented payment patterns

### Smart Contract Development

- Solidity
- Hardhat
- Fhenix Hardhat plugin for local development and testing

### Optional Off-Chain Services

- indexing service for transaction and payroll history
- notification service for payroll updates
- export and reporting service for authorized users

The most important technical principle is this: the backend supports the app, but it does not become the trust anchor of the product.

## Why This Architecture Is the Right One

This architecture is the right one for PrivaPay because it balances four things at the same time:

- privacy
- verifiability
- usability
- compliance

If we built this as a fully transparent payroll app, it would fail the confidentiality requirement.

If we built this as a fully off-chain payroll app, it would lose the benefits of trust-minimized on-chain settlement.

If we built this as a heavy centralized backend system, it would weaken the privacy and trust model.

So the strongest architecture is a privacy-native hybrid where:

- encryption happens before sensitive data is broadly exposed
- execution happens on-chain
- permissions are role-based
- audit access is selective
- off-chain systems stay optional and lightweight

## Key Product Features

- Confidential payroll cycles
- Encrypted salary amounts
- Stablecoin treasury funding
- Batch payroll execution
- Employee self-service payout verification
- Selective disclosure for auditors
- Role-based privacy controls
- On-chain proof of settlement
- Cross-border payroll readiness
- Privacy-first architecture from day one

## Core Use Cases

### 1. Startup Payroll

A web3 startup pays a distributed team in stablecoins every month without exposing salary data on a public chain.

### 2. Contractor Payouts

A company manages recurring contributor payouts while keeping each contractor's compensation private.

### 3. DAO Operations

A DAO pays contributors through a structured payroll cycle instead of ad hoc treasury transfers, while avoiding full public salary transparency.

### 4. Compliance Reporting

A finance or audit team needs proof of disbursement and authorized reporting without publishing every salary to the public.

## Security and Privacy Principles

PrivaPay is designed around these principles:

- privacy by default
- least-privilege access
- selective disclosure
- minimal trusted backend
- verifiable settlement
- encrypted state wherever sensitive data exists

The system avoids these anti-patterns:

- storing raw salary amounts in public contract state
- exposing payroll details in cleartext events
- relying on a centralized server to hold all sensitive payroll data
- giving auditors broader access than they actually need

## How Employees Can Prove They Were Paid

One important part of PrivaPay is that an employee can prove that they received payroll without making their entire compensation history public.

That can be handled through controlled decryption, permits, or proof-based disclosure tied to the employee's authorized view. In practice, this means the employee can access a private record of payment and share that proof only when needed, instead of the whole world automatically seeing every payroll detail by default.

This is a major upgrade over public payment systems where proving receipt automatically means exposing amount information to anyone who knows the wallet.

## Why Auditors Need Selective Disclosure

Payroll is one of the best examples of where public transparency is too blunt an instrument.

Auditors do not always need unrestricted access to every personal payroll detail forever. What they need is controlled, authorized, reviewable access to exactly the information required for audit or compliance.

That is why PrivaPay includes selective disclosure as a core product feature instead of treating it as an afterthought.

## Why This Can Scale

This is not a niche feature for one demo. Confidential payroll has real market potential.

Global teams already use stablecoins for operations, contractor payouts, and treasury distribution. The missing piece is a payroll-grade system that combines privacy and compliance with on-chain execution. PrivaPay is designed to fill that gap.

The market opportunity is strong because:

- global payroll is massive
- cross-border stablecoin payments are growing
- web3-native teams need better internal financial tooling
- institutions and regulated teams need confidentiality
- privacy-first infrastructure is becoming usable now

## Why This Project Is Strong for the Buildathon

PrivaPay directly fits the privacy-by-design theme because the privacy model is not decorative. It is core to the product.

The project uses privacy in a way that is practical and easy to understand:

- salary values stay confidential
- payroll execution stays on-chain
- employees retain private visibility
- auditors receive selective disclosure
- the full system shows a real financial use case for encrypted compute

This makes the project technically meaningful, commercially relevant, and easy to communicate in a demo.

## MVP Scope

The first strong version of PrivaPay includes:

- company onboarding
- treasury funding
- payroll cycle creation
- encrypted salary submission
- batch payout execution
- employee private payout view
- basic audit disclosure flow

That is enough to prove the product concept end to end.

## Future Scope

After the MVP, PrivaPay can expand into:

- recurring payroll automation
- invoice-based contractor payouts
- private bonus distribution
- vendor disbursement workflows
- multi-token payroll support
- compliance export tooling
- private analytics for treasury teams
- integrations with HR and accounting systems

## Product Summary

PrivaPay is our encrypted on-chain payroll application for confidential stablecoin compensation.

It solves a very real problem: companies want the speed, programmability, and borderless benefits of on-chain payments, but they do not want payroll data exposed on public rails.

By combining encrypted state, privacy-preserving payment flows, selective disclosure, and verifiable on-chain settlement, PrivaPay creates a payroll system that is private where it should be private, transparent where it should be verifiable, and structured for real-world compliance.

This is not just a payroll dashboard on top of crypto rails.

This is privacy-native payroll infrastructure.
