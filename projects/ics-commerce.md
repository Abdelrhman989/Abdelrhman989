# ICS Commerce · one commerce engine, many stores

**Role:** Backend Developer at ICS · core contributor (260+ of ~760 commits) · 05/2026 – 09/2026
**Stack:** NestJS, TypeScript, PostgreSQL, TypeORM, Redis, Socket.IO, Docker, Jest
**Code:** private (ICS Group)

## The product
One NestJS codebase (40+ modules) that powers many online stores. It was built mostly for pharmacies, but it sells any product. Each deployment picks its mode at deploy time:

- **Multi-vendor or single store:** a marketplace with vendor wallets and commissions, or one shop
- **Multi-branch or single branch:** stock and orders per branch
- **B2C or B2B:** an open storefront, or a wholesale channel where every buyer is a licensed pharmacy approved by an admin

## What I built
- **Multi-currency:** full currency system with automatic exchange rates, used across checkout, reports, invoices and WhatsApp totals
- **Cart stock reservation:** holds items for 24 hours during checkout and releases them on timeout, so nothing is oversold
- **Quotations:** request-for-quote flow with platform offers
- **Wallets:** vendor wallets and withdrawals, delivery-driver wallets, customer wallet with loyalty points and referrals
- **Delivery:** driver assignment, OTP sent automatically when an order goes out for delivery, location-based shipping fees
- **SEO:** public SEO settings, sitemap generation, 404 log management
- **Quality:** Arabic and English localization, separate Swagger docs for admins, vendors and customers, e2e regression tests

## Live deployments
- [Ghanem Pharmacy](https://ghanempharmacy.com)
- [Jose Pharmacy](https://josepharmacy.online)
- [MedicaPlus storefront](https://pharmacy.bya3online.com/ar)
- [MG+ Care](https://mgpluscare.vercel.app/en): single-product store (Dead Sea magnesium oil) running on the same engine
- White-label demos: [Health](https://front-health.bya3online.com/ar) · [Vitcare](https://front-vitcare.bya3online.com/ar) · [Alshifa](https://front-alshifa.bya3online.com/ar) · [Pharmazon](https://front-pharmazon.bya3online.com/ar) · [Neomed](https://front-neomed.bya3online.com/ar)
