# Coinbase

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Coinbase is a leading cryptocurrency platform providing trading, custody, and payment infrastructure for individuals, businesses, and institutions. The Coinbase Developer Platform (CDP) exposes a wide product surface across retail trading (Advanced Trade), professional and institutional trading (Exchange and Prime), merchant payments (Commerce), fiat onboarding (Onramp), developer wallet integration (Wallet SDK), market and on-chain data (Data API), and AI agent toolkits (AgentKit). Authentication is performed using API keys with HMAC-SHA256 signatures (Advanced Trade, Exchange) or JWT bearer tokens (Prime, CDP), with WebSocket and FIX feeds available for low-latency market data and order management.

**Areas:** Blockchain · Cryptocurrency · Custody · Exchange · On-Ramp · Payments · Trading · Wallets · Web3 · Agentic Commerce · x402 · Real-Time

## Coinbase on APIs.io

Everything profiled for Coinbase is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/coinbase/](https://apis.io/providers/coinbase/)** — or go straight to one of the APIs or properties below.

### APIs (74)

- [Coinbase Wallet SDK](https://apis.io/apis/coinbase/wallet-sdk/) — The Coinbase Wallet SDK allows developers to integrate Coinbase Wallet connectivity into decentralized applications. It provides a streamlined interface for…
- [Coinbase Data API](https://apis.io/apis/coinbase/data-api/) — The Coinbase Data API provides developers with access to cryptocurrency market data, blockchain analytics, and pricing information. It delivers real-time…
- [Coinbase AgentKit](https://apis.io/apis/coinbase/agentkit/) — Coinbase AgentKit is a toolkit that enables AI agents to interact with blockchain networks through secure wallet management and comprehensive onchain…
- [Coinbase Accounts API](https://apis.io/apis/coinbase/coinbase-accounts-api/) — Manage user accounts and retrieve account information including balances and holds.
- [Coinbase Activities API](https://apis.io/apis/coinbase/coinbase-activities-api/) — View activity history for portfolios including trades, transfers, and other events.
- [Coinbase Address Book API](https://apis.io/apis/coinbase/coinbase-address-book-api/) — Manage approved withdrawal addresses in the address book.
- [Coinbase Allocations API](https://apis.io/apis/coinbase/coinbase-allocations-api/) — View and manage order allocations across sub-portfolios.
- [Coinbase Assets API](https://apis.io/apis/coinbase/coinbase-assets-api/) — Retrieve information about supported assets and products.
- [Coinbase Balances API](https://apis.io/apis/coinbase/coinbase-balances-api/) — Retrieve portfolio balance information across all assets.
- [Coinbase Buy API](https://apis.io/apis/coinbase/coinbase-buy-api/) — Endpoints for discovering buy options, generating buy quotes, and retrieving buy configuration for fiat-to-crypto purchases.
- [Coinbase Charges API](https://apis.io/apis/coinbase/coinbase-charges-api/) — Create and manage payment charges. A charge represents a request for cryptocurrency payment from a customer.
- [Coinbase Checkouts API](https://apis.io/apis/coinbase/coinbase-checkouts-api/) — Create and manage reusable checkout pages for accepting recurring or standardized payments.
- [Coinbase Events API](https://apis.io/apis/coinbase/coinbase-events-api/) — Retrieve webhook events that track the lifecycle of charges, checkouts, and invoices.
- [Coinbase Invoices API](https://apis.io/apis/coinbase/coinbase-invoices-api/) — Create and manage invoices for billing customers with cryptocurrency payment options.
- [Coinbase Orders API](https://apis.io/apis/coinbase/coinbase-orders-api/) — Create, cancel, and manage trading orders including market, limit, and stop-limit order types.
- [Coinbase Portfolios API](https://apis.io/apis/coinbase/coinbase-portfolios-api/) — Create and manage portfolios for organizing trading activity and asset allocation.
- [Coinbase Sell API](https://apis.io/apis/coinbase/coinbase-sell-api/) — Endpoints for discovering sell options and generating sell quotes for crypto-to-fiat transactions.
- [Coinbase Session API](https://apis.io/apis/coinbase/coinbase-session-api/) — Manage session tokens for embedded onramp widget authentication.
- [Coinbase Transactions API](https://apis.io/apis/coinbase/coinbase-transactions-api/) — View and create transactions including withdrawals and transfers.
- [Coinbase Users API](https://apis.io/apis/coinbase/coinbase-users-api/) — Manage users associated with a portfolio.
- [Coinbase Wallets API](https://apis.io/apis/coinbase/coinbase-wallets-api/) — Manage wallets within a portfolio for different asset types.
- [Coinbase Developer Platform (CDP) API](https://apis.io/apis/coinbase/coinbase-developer-platform-cdp-api/) — Core CDP API v2 for onchain wallets, payments, trading, faucets, policies, and JSON-RPC access, authenticated with short-lived JWTs.
- [Coinbase Advanced Trade API](https://apis.io/apis/coinbase/coinbase-advanced-trade-api/) — Programmatic spot trading, order management, and market data for the Coinbase retail exchange (Advanced Trade).
- [Coinbase App API (Sign in with Coinbase)](https://apis.io/apis/coinbase/coinbase-app-api-sign-in-with-coinbase/) — Retail Coinbase App API v2 for accounts, addresses, transactions, buys/sells, with OAuth2 and API-key HMAC authentication.
- [Coinbase Exchange API](https://apis.io/apis/coinbase/coinbase-exchange-api/) — Institutional/pro exchange REST and WebSocket API for order books, trading, and market data.
- [Coinbase Prime API](https://apis.io/apis/coinbase/coinbase-prime-api/) — Institutional trading, custody, and portfolio management API for Coinbase Prime.
- [Coinbase Commerce API](https://apis.io/apis/coinbase/coinbase-commerce-api/) — Crypto payments/checkout API for accepting cryptocurrency payments.
- [Coinbase Customers API](https://apis.io/apis/coinbase/coinbase-customers-api/) — The Customers APIs enable developers to create and manage their end-user customers. Customers can be individuals or businesses and have various capabilities…
- [Coinbase Deposit Destinations API](https://apis.io/apis/coinbase/coinbase-deposit-destinations-api/) — Deposit Destinations allow you to manage where funds can be deposited into your accounts. ## Crypto Deposit Destinations Crypto deposit destinations are…
- [Coinbase Disbursements API](https://apis.io/apis/coinbase/coinbase-disbursements-api/) — Send funds from a CDP account you own to a Coinbase user account or an onchain address. Use disbursements for standalone refunds, rebates, and other payouts…
- [Coinbase End User Account Management API](https://apis.io/apis/coinbase/coinbase-end-user-account-management-api/) — The End User Account Management APIs enable developers to manage the accounts belonging to their end users. End user accounts are typically created by end…
- [Coinbase End User Accounts API](https://apis.io/apis/coinbase/coinbase-end-user-accounts-api/) — The End User Accounts APIs enable end users to directly create, manage, and use their accounts. They are typically accessed via the CDP Web SDK, which…
- [Coinbase EVM Accounts API](https://apis.io/apis/coinbase/coinbase-evm-accounts-api/) — The EVM Account APIs enable you to create and use accounts across blockchains that are compatible with the Ethereum Virtual Machine (EVM). An **account** is…
- [Coinbase EVM Smart Accounts API](https://apis.io/apis/coinbase/coinbase-evm-smart-accounts-api/) — The EVM Smart Account APIs enable you to create and manage Smart Account wallets across EVM-compatible blockchains. A **Smart Account** is an EVM account…
- [Coinbase EVM Swaps API](https://apis.io/apis/coinbase/coinbase-evm-swaps-api/) — A swap refers to the act of exchanging one token for another. The EVM Swap APIs enable you to create and manage swaps. A swap process involves: 1. A user…
- [Coinbase EVM Token Balances API](https://apis.io/apis/coinbase/coinbase-evm-token-balances-api/) — The EVM Token Balances APIs enable you to retrieve the balances of EVM addresses. This includes tokens (i.e. ERC-20s) and the native gas token of the…
- [Coinbase Faucets API](https://apis.io/apis/coinbase/coinbase-faucets-api/) — The Faucet APIs enable you to request funds on supported test networks. Faucets are for testing purposes and make development easier by providing a source…
- [Coinbase Health API](https://apis.io/apis/coinbase/coinbase-health-api/) — The `health.*` webhook payloads describe health status changes and maintenance window events for a CDP service or operation.
- [Coinbase Mandates API](https://apis.io/apis/coinbase/coinbase-mandates-api/) — A mandate is a durable, revocable standing authorization to debit a funding `source`. It lets a merchant debit the same source repeatedly without the…
- [Coinbase Onchain Data API](https://apis.io/apis/coinbase/coinbase-onchain-data-api/) — Query and analyze blockchain data with high performance and reliability. Features include real-time token balances, token discovery, and transaction history…
- [Coinbase Onramp API](https://apis.io/apis/coinbase/coinbase-onramp-api/) — The v2 Onramp APIs are an evolution of our [v1 APIs](https://docs.cdp.coinbase.com/api-reference/rest-api/onramp-offramp/), designed to make the…
- [Coinbase Payment Methods API](https://apis.io/apis/coinbase/coinbase-payment-methods-api/) — The Payment Methods APIs enable you to create and manage payment methods for accounts. Payment methods represent ways to send and receive payments, such as…
- [Coinbase Payment Sessions API](https://apis.io/apis/coinbase/coinbase-payment-sessions-api/) — Payment Sessions track the full lifecycle of a merchant payment, from authorization through capture, void, or refund. Each session records every operation…
- [Coinbase Policy Engine API](https://apis.io/apis/coinbase/coinbase-policy-engine-api/) — The Policy Engine APIs evaluate policies (a set of rules) to govern the behavior of accounts or projects, such as enforce allowlists and denylists. - A…
- [Coinbase Solana Accounts API](https://apis.io/apis/coinbase/coinbase-solana-accounts-api/) — The Solana Account APIs enable you to create and use Solana accounts across SVM-compatible blockchains. An **account** is a private/public key pair that is…
- [Coinbase Solana Token Balances API](https://apis.io/apis/coinbase/coinbase-solana-token-balances-api/) — The Solana Token Balances APIs enable you to retrieve the balances of Solana addresses. This includes SPL tokens and the native SOL token of the network. ##…
- [Coinbase SQL API](https://apis.io/apis/coinbase/coinbase-sql-api-api/) — The SQL API enables you to write performant, high-freshness, and endlessly flexible SQL queries against onchain data.
- [Coinbase Top-Up Links API](https://apis.io/apis/coinbase/coinbase-top-up-links-api/) — A Top-Up Link is a shareable hosted URL that lets a payer add funds to their balance. Create a link with **Create a Top-Up Link** and share the returned…
- [Coinbase Transfers API](https://apis.io/apis/coinbase/coinbase-transfers-api/) — **Transfers** represent both the request and execution of fund transfers from a source to a target. They provide upfront fee quotes and track the complete…
- [Coinbase Wallet Webhooks API](https://apis.io/apis/coinbase/coinbase-wallet-webhooks-api/) — The `wallet.activity.*` webhook payloads describe wallet activity, transaction, delegation, and signing events emitted by CDP.
- [Coinbase Webhooks API](https://apis.io/apis/coinbase/coinbase-webhooks-api/) — Subscribe to real-time events across CDP products. Monitor onchain activity on Base mainnet, track onramp/offramp transactions, and receive instant…
- [Coinbase x402 Facilitator API](https://apis.io/apis/coinbase/coinbase-x402-facilitator-api/) — The x402 payment protocol is an HTTP-based payment protocol that enables developers running resource servers to accept payments from users using a variety…
- [Coinbase Account Management API](https://apis.io/apis/coinbase/coinbase-account-management-api/) — The Account Management API from Coinbase, for account management.
- [Coinbase Advanced Transfer API](https://apis.io/apis/coinbase/coinbase-advanced-transfer-api/) — The Advanced Transfer API from Coinbase, for advanced transfer.
- [Coinbase API Key Management API](https://apis.io/apis/coinbase/coinbase-api-key-management-api/) — The API Key Management API from Coinbase, for api key management.
- [Coinbase Authentication API](https://apis.io/apis/coinbase/coinbase-authentication-api/) — The Authentication API from Coinbase, for authentication.
- [Coinbase Combo Books API](https://apis.io/apis/coinbase/coinbase-combo-books-api/) — The Combo Books API from Coinbase, for combo books.
- [Coinbase Commission API](https://apis.io/apis/coinbase/coinbase-commission-api/) — The Commission API from Coinbase, for commission.
- [Coinbase Financing API](https://apis.io/apis/coinbase/coinbase-financing-api/) — The Financing API from Coinbase, for financing.
- [Coinbase Futures API](https://apis.io/apis/coinbase/coinbase-futures-api/) — The Futures API from Coinbase, for futures.
- [Coinbase Invoice API](https://apis.io/apis/coinbase/coinbase-invoice-api/) — The Invoice API from Coinbase, for invoice.
- [Coinbase Market Data API](https://apis.io/apis/coinbase/coinbase-market-data-api/) — The Market Data API from Coinbase, for market data.
- [Coinbase Onchain Address Book API](https://apis.io/apis/coinbase/coinbase-onchain-address-book-api/) — The Onchain Address Book API from Coinbase, for onchain address book.
- [Coinbase Positions API](https://apis.io/apis/coinbase/coinbase-positions-api/) — The Positions API from Coinbase, for positions.
- [Coinbase Products API](https://apis.io/apis/coinbase/coinbase-products-api/) — The Products API from Coinbase, for products.
- [Coinbase Session Management API](https://apis.io/apis/coinbase/coinbase-session-management-api/) — The Session Management API from Coinbase, for session management.
- [Coinbase Staking API](https://apis.io/apis/coinbase/coinbase-staking-api/) — The Staking API from Coinbase, for staking.
- [Coinbase Subscription Management API](https://apis.io/apis/coinbase/coinbase-subscription-management-api/) — Subscription works as [notifications](#notifications), so users will automatically (after subscribing) receive messages from the server. Overview for each…
- [Coinbase Supporting API](https://apis.io/apis/coinbase/coinbase-supporting-api/) — The Supporting API from Coinbase, for supporting.
- [Coinbase Trading API](https://apis.io/apis/coinbase/coinbase-trading-api/) — The Trading API from Coinbase, for trading.
- [Coinbase Travel Rule API](https://apis.io/apis/coinbase/coinbase-travel-rule-api/) — The Travel Rule API from Coinbase, for travel rule.
- [Coinbase Wallet API](https://apis.io/apis/coinbase/coinbase-wallet-api/) — The Wallet API from Coinbase, for wallet.
- [Coinbase Lend API](https://apis.io/apis/coinbase/coinbase-lend-api/) — Lend APIs let your end users earn yield through vaults you deploy in the CDP Portal on top of a catalog vault, such as Morpho's Steakhouse USDC vault. End…
- [Coinbase Onramp (App2App) API](https://apis.io/apis/coinbase/coinbase-onramp-app2app-api/) — Onramp APIs used by partner mobile apps for the app-to-app handoff into the Coinbase retail app. Both flows have the same shape: your backend mints a…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (4)

Event-driven and webhook contracts.

- [Coinbase Advanced Trade WebSocket](https://apis.io/asyncapis/coinbase/coinbase-advanced-trade-asyncapi/)
- [Coinbase Commerce Webhooks](https://apis.io/asyncapis/coinbase/coinbase-commerce-webhooks-asyncapi/)
- [Coinbase Exchange WebSocket Feed](https://apis.io/asyncapis/coinbase/coinbase-exchange-asyncapi/)
- [Coinbase Webhooks](https://apis.io/asyncapis/coinbase/coinbase-webhooks/)

#### Event channels (15)

Individual events and webhooks the provider emits.

- [/candles](https://apis.io/channels/coinbase/candles/)
- [/level2](https://apis.io/channels/coinbase/coinbase-exchange-websocket-feed-level2/)
- [/ticker](https://apis.io/channels/coinbase/coinbase-exchange-websocket-feed-ticker/)
- [/full](https://apis.io/channels/coinbase/full/)
- [/heartbeat](https://apis.io/channels/coinbase/heartbeat/)
- [/heartbeats](https://apis.io/channels/coinbase/heartbeats/)
- [/level2](https://apis.io/channels/coinbase/level2/)
- [/level2_batch](https://apis.io/channels/coinbase/level2-batch/)
- [/market_trades](https://apis.io/channels/coinbase/market-trades/)
- [/matches](https://apis.io/channels/coinbase/matches/)
- [/status](https://apis.io/channels/coinbase/status/)
- [/ticker](https://apis.io/channels/coinbase/ticker/)
- [/ticker_batch](https://apis.io/channels/coinbase/ticker-batch/)
- [/user](https://apis.io/channels/coinbase/user/)
- [/webhook](https://apis.io/channels/coinbase/webhook/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [coinbase](https://apis.io/servers/coinbase/coinbase/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Coinbase Agentic Access](https://apis.io/agentic-access/coinbase/coinbase-agentic-access/)

#### JSON Schema (102)

The data models the API reads and writes.

- [Account](https://apis.io/schemas/coinbase/coinbase-account/)
- [Activity](https://apis.io/schemas/coinbase/coinbase-activity/)
- [AddressBookEntry](https://apis.io/schemas/coinbase/coinbase-address-book-entry/)
- [AddressBookEntry](https://apis.io/schemas/coinbase/coinbase-addressbookentry/)
- [Allocation](https://apis.io/schemas/coinbase/coinbase-allocation/)
- [Balance](https://apis.io/schemas/coinbase/coinbase-balance/)
- [BuyConfig](https://apis.io/schemas/coinbase/coinbase-buy-config/)
- [BuyQuote](https://apis.io/schemas/coinbase/coinbase-buy-quote/)
- [BuyQuoteRequest](https://apis.io/schemas/coinbase/coinbase-buy-quote-request/)
- [BuyConfig](https://apis.io/schemas/coinbase/coinbase-buyconfig/)
- [BuyQuote](https://apis.io/schemas/coinbase/coinbase-buyquote/)
- [BuyQuoteRequest](https://apis.io/schemas/coinbase/coinbase-buyquoterequest/)
- [Candle](https://apis.io/schemas/coinbase/coinbase-candle/)
- [Coinbase Commerce Charge](https://apis.io/schemas/coinbase/coinbase-charge/)
- [Checkout](https://apis.io/schemas/coinbase/coinbase-checkout/)
- [coinbase.public_rest_api.ActivityCreationResponse](https://apis.io/schemas/coinbase/coinbase-coinbase-public-rest-api-activity-creation-response/)
- [coinbase.public_rest_api.AddressGroup](https://apis.io/schemas/coinbase/coinbase-coinbase-public-rest-api-address-group/)
- [coinbase.public_rest_api.AdvancedTransfer](https://apis.io/schemas/coinbase/coinbase-coinbase-public-rest-api-advanced-transfer/)
- [coinbase.public_rest_api.beta.GetRewardsRateResponse](https://apis.io/schemas/coinbase/coinbase-coinbase-public-rest-api-beta-get-rewards-rate-response/)
- [coinbase.public_rest_api.CancelAdvancedTransferResponse](https://apis.io/schemas/coinbase/coinbase-coinbase-public-rest-api-cancel-advanced-transfer-response/)
- [coinbase.public_rest_api.CreateAdvancedTransferResponse](https://apis.io/schemas/coinbase/coinbase-coinbase-public-rest-api-create-advanced-transfer-response/)
- [Candle response structure](https://apis.io/schemas/coinbase/coinbase-coinbase-public-rest-api-get-candles-response/)
- [coinbase.public_rest_api.GetCrossMarginPrimeOverviewResponse](https://apis.io/schemas/coinbase/coinbase-coinbase-public-rest-api-get-cross-margin-prime-overview-response/)
- [coinbase.public_rest_api.GetCrossMarginRiskParametersResponse](https://apis.io/schemas/coinbase/coinbase-coinbase-public-rest-api-get-cross-margin-risk-parameters-response/)
- [coinbase.public_rest_api.GetDerivativePositionsResponse](https://apis.io/schemas/coinbase/coinbase-coinbase-public-rest-api-get-derivative-positions-response/)
- …and 77 more published on APIs.io

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [Coinbase Structure](https://apis.io/json-structure/coinbase/coinbase-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Coinbase Context](https://apis.io/jsonld/coinbase/coinbase-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Coinbase Domain Vocabulary](https://apis.io/vocabularies/coinbase/coinbase-vocabulary/)

#### Collections (57)

Postman and Open Collection request collections.

- [Coinbase Advanced Trade Accounts API](https://apis.io/collections/coinbase/open-coinbase-accounts-api/)
- [Coinbase Advanced Trade Accounts Activities API](https://apis.io/collections/coinbase/open-coinbase-activities-api/)
- [Coinbase Advanced Trade Accounts Address Book API](https://apis.io/collections/coinbase/open-coinbase-address-book-api/)
- [Coinbase Advanced Trade API](https://apis.io/collections/coinbase/open-coinbase-advanced-trade/)
- [Coinbase Advanced Trade Accounts Allocations API](https://apis.io/collections/coinbase/open-coinbase-allocations-api/)
- [Coinbase Advanced Trade Accounts Assets API](https://apis.io/collections/coinbase/open-coinbase-assets-api/)
- [Coinbase Advanced Trade Accounts Balances API](https://apis.io/collections/coinbase/open-coinbase-balances-api/)
- [Coinbase Advanced Trade Accounts Buy API](https://apis.io/collections/coinbase/open-coinbase-buy-api/)
- [Coinbase Advanced Trade Accounts Charges API](https://apis.io/collections/coinbase/open-coinbase-charges-api/)
- [Coinbase Advanced Trade Accounts Checkouts API](https://apis.io/collections/coinbase/open-coinbase-checkouts-api/)
- [Coinbase Commerce API](https://apis.io/collections/coinbase/open-coinbase-commerce/)
- [Coinbase Advanced Trade Accounts Conversions API](https://apis.io/collections/coinbase/open-coinbase-conversions-api/)
- [Coinbase Advanced Trade Accounts Currencies API](https://apis.io/collections/coinbase/open-coinbase-currencies-api/)
- [Coinbase Advanced Trade Accounts Deposits API](https://apis.io/collections/coinbase/open-coinbase-deposits-api/)
- [Coinbase Advanced Trade Accounts Events API](https://apis.io/collections/coinbase/open-coinbase-events-api/)
- [Coinbase Exchange API](https://apis.io/collections/coinbase/open-coinbase-exchange/)
- [Coinbase Advanced Trade Accounts Fees API](https://apis.io/collections/coinbase/open-coinbase-fees-api/)
- [Coinbase Advanced Trade Accounts Invoices API](https://apis.io/collections/coinbase/open-coinbase-invoices-api/)
- [Coinbase Advanced Trade Accounts Market Data API](https://apis.io/collections/coinbase/open-coinbase-market-data-api/)
- [Coinbase Onramp API](https://apis.io/collections/coinbase/open-coinbase-onramp/)
- [Coinbase Advanced Trade Accounts Orders API](https://apis.io/collections/coinbase/open-coinbase-orders-api/)
- [Coinbase Advanced Trade Accounts Portfolios API](https://apis.io/collections/coinbase/open-coinbase-portfolios-api/)
- [Coinbase Prime API](https://apis.io/collections/coinbase/open-coinbase-prime/)
- [Coinbase Advanced Trade Accounts Products API](https://apis.io/collections/coinbase/open-coinbase-products-api/)
- [Coinbase Advanced Trade Accounts Profiles API](https://apis.io/collections/coinbase/open-coinbase-profiles-api/)
- …and 32 more published on APIs.io

#### Overlays (41)

OpenAPI overlays, including conversational phrasing for each operation.

- [Coinbase Accounts Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-accounts-api-phrasing-overlay/)
- [Coinbase Activities Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-activities-api-phrasing-overlay/)
- [Coinbase Address Book Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-address-book-api-phrasing-overlay/)
- [Coinbase Allocations Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-allocations-api-phrasing-overlay/)
- [Coinbase Assets Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-assets-api-phrasing-overlay/)
- [Coinbase Balances Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-balances-api-phrasing-overlay/)
- [Coinbase Buy Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-buy-api-phrasing-overlay/)
- [Coinbase Charges Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-charges-api-phrasing-overlay/)
- [Coinbase Checkouts Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-checkouts-api-phrasing-overlay/)
- [Coinbase Customers Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-customers-api-phrasing-overlay/)
- [Coinbase Deposit Destinations Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-deposit-destinations-api-phrasing-overlay/)
- [Coinbase Disbursements Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-disbursements-api-phrasing-overlay/)
- [Coinbase End User Account Management Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-end-user-account-management-api-phrasing-overlay/)
- [Coinbase End User Accounts Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-end-user-accounts-api-phrasing-overlay/)
- [Coinbase Events Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-events-api-phrasing-overlay/)
- [Coinbase Evm Accounts Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-evm-accounts-api-phrasing-overlay/)
- [Coinbase Evm Smart Accounts Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-evm-smart-accounts-api-phrasing-overlay/)
- [Coinbase Evm Swaps Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-evm-swaps-api-phrasing-overlay/)
- [Coinbase Evm Token Balances Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-evm-token-balances-api-phrasing-overlay/)
- [Coinbase Faucets Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-faucets-api-phrasing-overlay/)
- [Coinbase Invoices Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-invoices-api-phrasing-overlay/)
- [Coinbase Mandates Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-mandates-api-phrasing-overlay/)
- [Coinbase Onchain Data Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-onchain-data-api-phrasing-overlay/)
- [Coinbase Onramp Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-onramp-api-phrasing-overlay/)
- [Coinbase Orders Api Phrasing Overlay](https://apis.io/overlays/coinbase/coinbase-orders-api-phrasing-overlay/)
- …and 16 more published on APIs.io

#### Governance rules (3)

Spectral rulesets for the provider's contracts.

- [Coinbase — asyncapi rules](https://apis.io/rules/coinbase/coinbase-asyncapi-spectral-rules/)
- [Coinbase — jsonschema rules](https://apis.io/rules/coinbase/coinbase-jsonschema-spectral-rules/)
- [Coinbase API Rules](https://apis.io/rules/coinbase/coinbase-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Coinbase Authentication](https://apis.io/security/coinbase/coinbase-authentication/)
- [Coinbase Domain Security](https://apis.io/security/coinbase/coinbase-domain-security/)
- [Coinbase Vulnerability Disclosure](https://apis.io/security/coinbase/coinbase-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Coinbase Scopes](https://apis.io/scopes/coinbase/coinbase-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Coinbase Plans Pricing](https://apis.io/plans/coinbase/coinbase-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Coinbase Rate Limits](https://apis.io/rate-limits/coinbase/coinbase-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Coinbase Finops](https://apis.io/finops/coinbase/coinbase-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.coinbase.com/)
- [Documentation](https://docs.cdp.coinbase.com/)
- [Getting started](https://docs.cdp.coinbase.com/wallets/quickstart/user-auth)
- [Support](https://help.coinbase.com/)
- [Blog](https://www.coinbase.com/blog)
- [Privacy policy](https://www.coinbase.com/legal/privacy)

## API Evangelist rating

**Kin Score 54.9** — strong · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 71.7 |
| Contract quality | 76.0 |
| Contract governance | 31.8 |
| Operational transparency | 28.6 |
| Developer ergonomics | 67.9 |
| Access clarity | 29.8 |

**Agent readiness 62.4** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | platform (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | yes |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | yes |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | — |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | mostly (partial credit) |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 27.7** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/coinbase/](https://apis.io/providers/coinbase/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Coinbase: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/coinbase/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
