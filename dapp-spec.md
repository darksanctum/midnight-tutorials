# Sentinel DeFi Dashboard - dApp Specification

## 1. Overview
Sentinel is a comprehensive Solana DeFi portfolio dashboard. It empowers users to monitor their assets, track yields, discover trending tokens, and execute trades seamlessly from a unified interface.

## 2. Feature Specifications
- **Wallet Integration:** Secure connection exclusively via Solflare wallet.
- **Portfolio Tracking:** Display all SPL token balances with real-time valuation using Jupiter DEX prices.
- **Yield Tracking:** Monitor Kamino Finance vault positions, including deposited amounts, earned yields, and APY/APR.
- **Performance Analytics:** Visualize portfolio Profit and Loss (P&L) over time with interactive charts (e.g., 24h, 7d, 30d, All Time).
- **Market Discovery:** Show trending Solana tokens sourced from DexScreener, highlighting volume, price changes, and liquidity.
- **Integrated Trading:** Enable one-click token swaps directly within the dashboard using the Jupiter Terminal/SDK.
- **Alerts & Notifications:** Allow users to set custom price alerts for specific tokens and receive in-app or browser notifications.

## 3. Tech Stack
- **Frontend Framework:** React 18+
- **Language:** TypeScript
- **Styling:** Tailwind CSS (Vanilla CSS preferred for custom components, dark mode default)
- **Solana Interaction:** `@solana/web3.js`, `@solana/wallet-adapter-react`, `@solana/wallet-adapter-solflare`
- **Swaps:** Jupiter React Hook / Jupiter Core SDK
- **Charts:** Recharts or Chart.js

## 4. API Integrations
- **Solflare Wallet:** Utilizing `@solana/wallet-adapter-solflare` for authentication, transaction signing, and connection state management.
- **Jupiter API/SDK:** 
  - *Prices API:* Fetching real-time USD values for SPL tokens in the user's wallet.
  - *Quote & Swap API:* Finding the best routes and executing swaps.
- **Kamino Finance API / SDK:** Reading on-chain state or using Kamino's public APIs to fetch user vault balances, global vault stats, and historical APY.
- **DexScreener API:** Fetching the latest trending pairs on the Solana network via `https://api.dexscreener.com/latest/dex/tokens/{solana-token-addresses}` or the trending endpoint.
- **RPC Node:** Helius or Alchemy for reliable RPC connection to read wallet balances and token accounts.

## 5. Component Architecture
```text
src/
├── components/
│   ├── layout/
│   │   ├── Sidebar.tsx        # Navigation links
│   │   ├── Header.tsx         # Wallet connect button, Global search
│   │   └── DashboardLayout.tsx
│   ├── portfolio/
│   │   ├── PortfolioOverview.tsx # Total balance, 24h change
│   │   ├── TokenList.tsx      # Table of assets
│   │   └── PnLChart.tsx       # Historical performance chart
│   ├── defi/
│   │   ├── KaminoPositions.tsx # Vault cards
│   │   └── YieldMetrics.tsx
│   ├── market/
│   │   ├── TrendingTokens.tsx # DexScreener data feed
│   │   └── TokenCard.tsx
│   ├── trading/
│   │   └── JupiterSwapWidget.tsx
│   └── alerts/
│       ├── AlertManager.tsx
│       └── NotificationToast.tsx
├── hooks/
│   ├── useTokenBalances.ts
│   ├── useJupiterPrices.ts
│   ├── useKaminoYields.ts
│   └── useTrendingTokens.ts
├── context/
│   ├── WalletContextProvider.tsx
│   └── NotificationContext.tsx
└── utils/
    ├── formatters.ts
    └── constants.ts
```

## 6. Data Flow Diagram

```mermaid
graph TD
    User([User]) -->|Connects| Solflare[Solflare Wallet Adapter]
    Solflare -->|Pubkey| AppState[React Context / Store]
    
    AppState --> RPC[Solana RPC Node]
    RPC -->|Token Accounts| TokenParser[Token Balance Hook]
    
    TokenParser --> JupAPI[Jupiter Price API]
    JupAPI -->|Real-time Prices| PortfolioUI[Portfolio Overview UI]
    
    AppState --> KaminoSDK[Kamino SDK/API]
    KaminoSDK -->|Vault Data| YieldUI[Kamino Positions UI]
    
    DexScreener[DexScreener API] -->|Trending Data| MarketUI[Trending Tokens UI]
    
    User -->|Initiates Swap| SwapUI[Jupiter Swap Widget]
    SwapUI --> JupSDK[Jupiter Core API]
    JupSDK -->|Route & Tx| Solflare
    Solflare -->|Sign & Send| RPC
```

## 7. UI Wireframe Descriptions

**1. Dashboard Home (Portfolio View)**
- **Top Bar:** Sentinel Logo (left), Solflare 'Connect Wallet' button (right), Network Status indicator.
- **Hero Section:** Large typography displaying Total Portfolio Value ($). Underneath, a smaller text showing 24h P&L (+/- % and $). To the right, a sleek Area Chart visualizing the 30-day portfolio trend.
- **Main Content (Left Column - 60%):** 'Your Assets' table. Columns: Asset (Icon + Symbol), Balance, Price, Value, 24h Change.
- **Main Content (Right Column - 40%):** 'Trending on Solana' list (via DexScreener). Compact rows showing Token Symbol, Price, and 24h Volume.

**2. Yield & DeFi Page**
- **Header:** "DeFi Positions"
- **Content:** Grid of Kamino Vault cards. Each card shows:
  - Vault Name (e.g., SOL-USDC)
  - Current APY (%)
  - User's Deposited Amount
  - Earned Yield ($)
  - 'Manage' button to open deposit/withdraw modal.

**3. Trade Page**
- Centered, focused UI containing the Jupiter Swap Widget.
- Minimalist design ensuring no distractions during trade execution.
- Slippage settings and route information visible below the input fields.

**4. Alerts Panel (Slide-out or Modal)**
- Accessible via a 'Bell' icon in the Top Bar.
- Interface to add new alert: Select Token -> Set Condition (Above/Below) -> Enter Target Price.
- List of active alerts with toggles to enable/disable.
