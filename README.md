<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showroom/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/showroom/banner-light.svg" />
  <img src="docs/showroom/banner-light.svg" width="100%" alt="DariWall — Digital Wallet Frontend" />
</picture>

<p align="center">
  <a href="https://sajjad-dehghan.ir/projects/dariwall"><b>INTERACTIVE SHOWROOM ↗</b></a> &nbsp;·&nbsp;
  <a href="#visual-tour"><b>VISUAL TOUR ↓</b></a> &nbsp;·&nbsp;
  <a href="#architecture--implementation"><b>ARCHITECTURE ↓</b></a> &nbsp;·&nbsp;
  <a href="#run-locally"><b>RUN LOCALLY ↓</b></a>
</p>

## Role & Project Context

**DariWall** is a mobile-first Persian digital wallet frontend commissioned by an **Australian client**.

- **My Role:** **Sole Flutter Developer** — built the entire cross-platform mobile frontend (`lib/features`) from onboarding and authentication through multi-asset wallet balances, transfers, swaps, reward missions, and referral invitations.
- **Collaboration:** [Sajjad Dehghan](https://sajjad-dehghan.ir/projects/dariwall) contributed on the product side and authored the opt-in offline `DARIWALL_SHOWROOM` fixture adapter (`lib/core/showroom/`) so reviewers can explore every screen locally without connecting to private backend infrastructure.

---

## Visual Tour

Actual mobile-web captures from the running Flutter client—**not Figma mockups**. In offline showroom mode, all accounts, balances, prices, invitations, and transactions are synthetic demo fixtures clearly labeled by an in-app banner.

<p align="center">
  <img src="docs/showroom/welcome.png" width="30%" alt="Welcome onboarding screen" />
  <img src="docs/showroom/home.png" width="30%" alt="Wallet dashboard with synthetic multi-asset balances" />
  <img src="docs/showroom/missions.png" width="30%" alt="Reward missions and progress tracking" />
</p>

<p align="center">
  <img src="docs/showroom/transactions.png" width="30%" alt="Transaction history list" />
  <img src="docs/showroom/swap-form.png" width="30%" alt="Asset swap form" />
  <img src="docs/showroom/receive.png" width="30%" alt="Receive view with synthetic demo address" />
</p>

<p align="center">
  <img src="docs/showroom/account.png" width="30%" alt="Account settings navigation" />
  <img src="docs/showroom/invitations.png" width="30%" alt="Referral invitation summary" />
  <img src="docs/showroom/login-options.png" width="30%" alt="Email and recovery login options" />
</p>

> **Non-Financial Demo Notice:** In showroom mode, wallet creation, financial mutations, and profile writes are intentionally blocked (`HTTP 403`). No real funds, seed phrases, bank rails, or blockchains are connected.

---

## Architecture & Implementation

The codebase is organized into feature-scoped **presentation / domain / data** layers under `lib/features/`, keeping UI widgets decoupled from transport and session state:

| Layer / Concern | Implementation |
| :--- | :--- |
| **Core & UI** | Flutter 3.29+ / Dart 3.7+ · Full right-to-left (RTL) Persian layout & responsive mobile breakpoint (`< 600px`) |
| **State & DI** | `Provider` state management + `GetIt` service locator |
| **Navigation** | `GoRouter` declarative route table and auth guards |
| **Networking** | `Dio` HTTP client with swappable transport (`https://demo.dariwall.com/api/` in normal mode vs. in-memory fixture adapter in showroom mode) |
| **Testing** | Unit and widget tests covering DTO parsing, blocked demo mutations, deterministic OTP verification, and welcome flow rendering |

---

## Run Locally

Verified with **Flutter 3.29+ / Dart 3.7+**:

```bash
flutter pub get --enforce-lockfile
flutter test
flutter run -d chrome --dart-define=DARIWALL_SHOWROOM=true
```

- Resize the browser viewport narrower than **600 CSS pixels** to match the mobile breakpoint.
- For offline email login, enter any synthetic address (for example `showroom@example.invalid`) and verification code **`123456`** (no real email is sent; never enter real recovery phrases).

### Connecting a Local Backend

To run against a local Django API instance instead of offline showroom fixtures:

```bash
flutter run -d chrome --dart-define=DARIWALL_API_BASE_URL=http://localhost:8000/api/
```

---

## Contact

**Muhammad Saleh** — Flutter Developer · Mobile Lead  
[Email](mailto:Muhammadsaleh1831@gmail.com) · [LinkedIn](https://www.linkedin.com/in/muhammad-saleh-95a80427b) · [GitHub](https://github.com/Muhammad1831)
