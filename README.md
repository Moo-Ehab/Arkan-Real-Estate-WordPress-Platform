# Arkan — Editorial Architectural Real Estate WordPress Platform

A clean **light-editorial Arabic RTL real estate advisory platform** built on **WordPress**, **Breakdance Builder**, and the **AqarCore** engine (`Northlight` appearance)—combining calm architectural typography, destination & typology discovery, interactive unit galleries, and **Cloudflare Turnstile**-protected viewing & consultation workflows.

> **Portfolio Showcase Notice:** This repository documents the platform architecture and visual UI through full-page screenshots only. Live site URLs and proprietary plugin source code are intentionally excluded.

![WordPress](https://img.shields.io/badge/WordPress-Real%20Estate%20Portal-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![Breakdance](https://img.shields.io/badge/Breakdance-Visual%20Builder-6D28D9?style=for-the-badge)
![AqarCore](https://img.shields.io/badge/AqarCore-Northlight%20UI-0F766E?style=for-the-badge)
![Cloudflare Turnstile](https://img.shields.io/badge/Cloudflare-Turnstile%20Protected-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

---

## Visual UI Showcase

### 1. Homepage — Light-Editorial Hero, Typology Explorer & Consultation Intake
![Arkan Homepage](./assets/01-homepage-editorial.png)

### 2. Compounds & Projects Portfolio
![Projects Directory](./assets/02-projects-directory.png)

### 3. Compound Detail Page — Masterplan, Construction Progress & Available Spaces
![Project Detail Page](./assets/03-project-detail.png)

### 4. Property Unit Detail Page — Gallery, Floor Breakdown, Financing & Turnstile Inquiry
![Unit Detail Page](./assets/04-unit-detail.png)

### 5. Turnstile-Protected Viewing Appointment Modal
![Viewing Booking Turnstile Modal](./assets/05-viewing-booking-turnstile.png)

---

## Key Features & Experience

- **Northlight Editorial Identity:** Spacious light-mode layout with clean slate typography, soft architectural cards, expandable mobile unit specs, and a multi-image gallery & masterplan viewer.
- **Destination & Architectural Typology Discovery:** Interactive regional tabs (New Cairo, Sheikh Zayed & New Zayed, North Coast, New Administrative Capital, El Gouna) paired with residential typology cards (villas, luxury apartments, penthouses, coastal chalets, studios).
- **Comprehensive Unit & Compound Detail Views:** Displays full architectural narratives, floor-level space breakdowns, down-payment/installment plans, nearby travel-time landmarks, and consultant assignment cards.
- **Anti-Spam Protected Lead Generation:** Both the embedded unit consultation form and the viewing-appointment modal enforce **Cloudflare Turnstile** verification alongside per-phone active request quotas before writing to the CRM.
- **Buyer Utility Suite:** Live property filtering, saved favorites, side-by-side unit comparison, and instant WhatsApp/phone advisor links.

---

## Platform Architecture

```mermaid
flowchart LR
    subgraph UI["Editorial Presentation (Breakdance + Northlight)"]
        LAND["Editorial Hero & Typologies"]
        DEST["Destination Explorer"]
        DET["Project & Unit Detail Layouts"]
    end

    subgraph CORE["AqarCore Engine & Protection"]
        SEARCH["AJAX Property Search & Filters"]
        TURN["Cloudflare Turnstile Verification"]
        QUOTA["Per-Phone Booking Quota & Conflict Check"]
    end

    subgraph CRM["Advisory Operations"]
        LEADS["WordPress Leads CRM & CSV Export"]
        ADV["Advisor WhatsApp & Call Routing"]
    end

    LAND --> SEARCH
    DEST --> SEARCH
    DET --> TURN --> QUOTA --> LEADS
    DET --> ADV
```

---

## Integrations & Tech Stack

| Component | Role in Platform |
| :--- | :--- |
| **WordPress** | Core CMS, custom post types, taxonomies, and media management |
| **Breakdance Builder** | Editorial header/footer, destination & typology sections, and responsive page structure |
| **AqarCore Engine** | Northlight appearance system, project/unit shortcodes, favorites, comparison, and CRM |
| **Cloudflare Turnstile** | Bot/spam mitigation on viewing-booking modals and property consultation forms |

---

## Project Structure

```text
.
├── assets/
│   ├── 01-homepage-editorial.png
│   ├── 02-projects-directory.png
│   ├── 03-project-detail.png
│   ├── 04-unit-detail.png
│   └── 05-viewing-booking-turnstile.png
├── .gitignore
└── README.md
```
