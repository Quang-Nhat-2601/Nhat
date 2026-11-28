# Existing software & operating models in Vietnam for managing TikTok Shop + Shopee (multi-channel)

Research date: 2026-11-28. Method note: in this session, fetching pages directly was blocked by the network (sapo.vn, bigseller.com and sheet.com.vn failed DNS), so every finding below comes from web-search results and their snippets/summaries, not from reading full pages. Prices are the most volatile data here. Vietnamese comparison blogs disagree a lot, and many are written by a vendor ranking itself first (AutoShopee, BigSeller, Sapo, MISA blogs). Re-check prices on the official pages before using them in a final recommendation. Older data is dated where known.

## Q1. Which products exist (Vietnamese and foreign) and what each does

### Takeaway
The VN market splits into four groups:
1. **Retail POS / omnichannel suites** that add marketplace connectors: Sapo, KiotViet, Haravan, Nhanh.vn, MISA eShop.
2. **Marketplace-native multi-store ERPs**, often free or cheap: BigSeller (foreign, the largest), AutoShopee/Shop Manager, Nav Shop Manager, Ginee.
3. **Social/chat-commerce tools**: Pancake/POS Pancake.
4. **Service-led platforms** that bundle software with operations: UpBase, Boxme.

No single tool clearly does everything. Typical stacks are: an omnichannel suite or BigSeller for orders and inventory, Pancake for chat, MISA/AMIS for accounting and e-invoices, and a fulfillment provider (3PL).

### Cited Findings

**Comparative inventory (prices in VND/month unless stated; verify on official pages)**

| Tool | Origin / type | Marketplace channels | Price signal (VND) | Segment | Notes |
|---|---|---|---|---|---|
| Sapo (Sapo Omni / Sapo GO) | VN, POS + omnichannel | Shopee, Lazada, TikTok Shop (+ Tiki) | Pro 249k, Omni 449k/month on the official price page, plus a setup fee; Pro = 5 marketplace shops, Omni = 10 shops and 2 stores (comparison dated 03/11/2026) | Retail SMEs with a physical store + online sales | Some blogs quote Omni at 600k–899k or Pro at 399k (older/inconsistent) |
| KiotViet | VN, retail POS | Shopee, TikTok Shop (by tier), Lazada | Official retail tiers: Hỗ trợ 270k, Chuyên nghiệp 330k, Cao cấp 490k; extra charges per branch/warehouse | Brick-and-mortar retail that adds online sales | Rated weaker for marketplace/TikTok specifics; competitor blog says annual payment + per-shop fees |
| Haravan (Omnichannel) | VN, website + omnichannel | Shopee, Lazada, Tiki, TikTok Shop | Standard ≈300k (3 marketplace shops, no website); Omni Pro ≈680k (12 shops, website, 2 stores, 10 staff) | Brands/D2C needing a website + marketplaces | Syncs products, inventory, orders and customers; maps warehouses to TikTok/Shopee warehouses; chat aggregation (Shopee, TikTok, FB, IG, Zalo OA) |
| Nhanh.vn (Nhanh.POS + Nhanh.Ecom) | VN, POS + ecom | Shopee, Lazada, TikTok Shop, Tiki | POS ≈250k + Nhanh.Ecom ≈100k per shop; combos ≈350k–800k; another source says 500k–1.5M+ by order volume (conflict) | SME retail/online sellers | No official price page found |
| MISA eShop (+ AMIS Kế toán, meInvoice) | VN, sales + accounting | Shopee, TikTok Shop, Lazada | No official price found; meInvoice estimated at ≈1–2.5M/year (third party); HexaSync's MISA AMIS–eCommerce integration from 19M/year | Household businesses / SMEs that need accounting and e-invoices | AMIS Kế toán has native Shopee and TikTok Shop connectors that generate accounting vouchers |
| Pancake / POS Pancake | VN, chat + POS | Shopee, TikTok Shop, Lazada, Tiki, Shopify (POS docs) | Priced by pages and staff; quoted ≈249k–1.5M/month, "from 3,000đ/day", 300k–500k (sources conflict) | Facebook/livestream/social sellers | Strongest at chat aggregation and order-taking; marketplace sync is secondary |
| BigSeller | Foreign (CN-origin, SEA ERP), VN office | Shopee, TikTok Shop, Lazada (+ others) | Free forever under 1,500 orders/month and up to 3 shops; VIP ≈700k–6.6M/month depending on usage (abroad: RM129–1,299/month) | Pure marketplace sellers, multi-shop, cross-border | Claims >1.1M SEA sellers and TikTok Shop "#1 Class S ISV" in 2025 (self-reported) |
| AutoShopee (Shop Manager + browser extension) | VN, marketplace tool | Shopee, TikTok Shop, Lazada | Pro 250k (≈200k on an annual plan), Unlimited 500k (400k annual); extension tiers 80k–150k; cross-listing 1,000đ per product | Small/medium Shopee/TikTok sellers | Flat price with no order/shop limit; chat aggregation; blog is vendor content |
| Nav Shop Manager | VN, Windows desktop | Shopee, TikTok (incl. affiliate) | 99k/month, 599k/year, 3M lifetime | Micro-sellers / affiliates | Desktop app |
| Ginee | Foreign (Indonesia), SEA omnichannel | Shopee, TikTok, Lazada; no Tiki found | From ≈US$25/month with a free tier; Shopify listing at US$297/year (12 stores, 10k orders/month) | SEA multi-market sellers | No VN-specific pricing or market data found |
| UpBase (UpS / UpBase SMEs) | VN, software + agency | Shopee, Lazada, TikTok Shop, social, website | No public price found | Brands that want software plus operations | Self-described official partner of TikTok Shop, Shopee and Lazada; TikTok Shop Partner (TSP) services; KOC/MCN network; Lark Platinum partner |
| SheetStore (Google Sheets) | VN template | none (no API) | 799k one-time | Micro shops | No marketplace or shipping-carrier connection |

Sources for the table:
- Sapo Pro 249k / Omni 449k, 5 vs 10 marketplace shops, comparison dated 03/11/2026 — [sapo.vn/bang-gia](https://www.sapo.vn/bang-gia.html); [sheet.com.vn comparison](https://sheet.com.vn/so-sanh/phan-mem-quan-ly-ban-hang-da-kenh); [quasa.io Sapo vs KiotViet](https://quasa.io/vi/media/sapo-hay-kiotviet-ban-da-kenh-co-the-dang-them-phi-hon-gia-goi-re)
- Conflicting Sapo prices (Omni 600k/899k, Pro 399k) — [exceltoapp.vn](https://exceltoapp.vn/blog/so-sanh-phan-mem-ban-hang-da-kenh-cho-shop-nho); [phuctdigital.com](https://phuctdigital.com/gia-phan-mem-quan-ly-ban-hang/); [dogoo.vn](https://dogoo.vn/so-sanh-gia-phan-mem-quan-ly-ban-hang-tai-viet-nam-day-du-nhat/)
- KiotViet official tiers 270k/330k/490k — [kiotviet.vn/phi-dich-vu](https://www.kiotviet.vn/phi-dich-vu); weaker online sales and fee critique (competitor source) — [blog.autoshopee.com KiotViet comparison](https://blog.autoshopee.com/so-sanh-autoshopee-va-kiotviet/); TikTok listing from KiotViet — [kiotviet.vn](https://www.kiotviet.vn/cach-dang-san-pham-len-tiktok-shop-tu-phan-mem-ban-hang-nhanh-nhat/)
- Haravan channels, sync, warehouse mapping, chat — [haravan.com/omnichannel](https://www.haravan.com/omnichannel); [haravan.com/pages/channels](https://www.haravan.com/pages/channels); [Haravan support](https://support.haravan.com/support/solutions/folders/42000098293); plan limits — [promotion.haravan.com](https://promotion.haravan.com/pages/haravan-ha-noi-8-nam); prices — [quasa.io Haravan vs Sapo](https://quasa.io/vi/media/haravan-hay-sapo-hai-cua-hang-khien-gia-niem-yet-chua-noi-het)
- Nhanh.vn prices and channels — [quasa.io KiotViet vs Nhanh.vn](https://quasa.io/vi/media/kiotviet-hay-nhanhvn-hop-hon-cho-shop-vua-ban-quay-vua-ban-san); [sheet.com.vn](https://sheet.com.vn/so-sanh/phan-mem-quan-ly-ban-hang-da-kenh)
- MISA eShop features and meInvoice link — [misaeshop.vn](https://www.misaeshop.vn/); AMIS–TikTok Shop connector — [helpact.misa.vn](https://helpact.misa.vn/kb/ket-noi-san-thuong-mai-dien-tu-tiktok-shop-voi-amis-ke-toan/); AMIS–Shopee connector (shop accounts only, no international shops) — [amis.misa.vn](https://amis.misa.vn/176599/ket-noi-san-tmdt-shopee-voi-amis-ke-toan/); HexaSync price — [hexasync.vn/bang-gia](https://www.hexasync.vn/bang-gia); meInvoice estimate — [blog.autoshopee.com MISA comparison](https://blog.autoshopee.com/so-sanh-autoshopee-va-misa-eshop/)
- Pancake POS channels — [docs.pos.pages.fm](https://docs.pos.pages.fm/pos/thiet-lap-shop/kenh-ban) (docs about 2.5 years old); pricing — [tanhungha.com.vn](https://tanhungha.com.vn/pancake-pos-la-gi-n2250.html); [miniai.vn](https://miniai.vn/phan-mem-pancake/); Pancake for Fanpage chat vs. a separate tool for marketplace chat — [blog.autoshopee.com](https://blog.autoshopee.com/dung-pancake-cung-shop-manager-truc-chat-fanpage-va-san/)
- BigSeller free tier and VIP price range — [bigseller.com/vi price](https://www.bigseller.com/vi/goods/price.htm); [BigSeller "Bảng giá" blog](https://www.bigseller.com/blog/articleDetails/bang-gia-bigseller.4826.htm); RM pricing — [BigSeller vs Ginee MY](https://www.bigseller.com/blog/articleDetails/bigseller-vs-ginee-malaysia.4446.htm); #1 Class S ISV claim — [BigSeller blog](https://www.bigseller.com/blog/articleDetails/4126/bigseller-malaysia-tiktok-shop.htm); 1.1M sellers — [BigSeller blog](https://www.bigseller.com/blog/articleDetails/bigseller-the-free-e-commerce-erp-trusted-by-over-1.1-million-local-sellers-in.4510.htm)
- AutoShopee pricing — [shop-manager.autoshopee.com/pricing](https://shop-manager.autoshopee.com/pricing); [autoshopee.com.vn/bang-gia](https://www.autoshopee.com.vn/bang-gia) (a 2-year Pro promo at 6M ran 1–31/10/2025 and has expired); [blog.autoshopee.com top 6](https://blog.autoshopee.com/top-phan-mem-quan-ly-ban-hang-da-san/)
- Nav Shop Manager pricing — [shopmanager.navtools.vn](https://shopmanager.navtools.vn/)
- Ginee — [software-listing.com/tools/ginee](https://software-listing.com/tools/ginee); [apps.shopify.com/genie-3](https://apps.shopify.com/genie-3) (the Shopify listing may not be the same Ginee product; low confidence)
- UpBase — [upbase.vn](https://upbase.vn/phan-mem-quan-ly-ban-hang-shopee-lazada-tiktokshop/); [Brands Vietnam](https://www.brandsvietnam.com/congdong/topic/upbase-va-hanh-trinh-5-nam-kien-tao-giai-phap-quan-tri-doanh-nghiep-ban-le-toan-dien); [upbase.asia end-to-end ops](https://upbase.asia/end-to-end-ecommerce-operation)
- SheetStore and Pancake ranges — [sheet.com.vn](https://sheet.com.vn/so-sanh/phan-mem-quan-ly-ban-hang-da-kenh)

**Strengths and weaknesses reported by sources**
- Haravan's marketplace sync is described as more complete and stable than Sapo's. KiotViet is "not optimized for TikTok Shop". Nhanh.vn and Sapo have TikTok integration but cost more — [blog.autoshopee.com](https://blog.autoshopee.com/top-phan-mem-quan-ly-ban-hang-da-san/); [storestarter.co Haravan vs Sapo](https://storestarter.co/vn-vi/ecommerce-platform-southeast-asia/haravan-vs-sapo-viet-nam/) (both secondary)
- A BigSeller-authored comparison calls Sapo strongest in retail/omnichannel and Haravan strong in Facebook + TikTok Shop sales — [BigSeller blog](https://www.bigseller.com/blog/articleDetails/4543/bigseller-la-gi-so-sanh-sapo-kiotviet-abit.htm) (self-interested)
- BSSCommerce notes that Sapo, Nhanh.vn and others rank their own products #1 in their blogs, so comparison content is unreliable — [bsscommerce.com](https://bsscommerce.com/vi/phan-mem-in-don-tiktok/)
- Platform fees matter more than software fees. From 2026, fees on Shopee and TikTok Shop reach about 25% of revenue (VnBusiness) or over 30% (datagent). TikTok Shop VN: 6% transaction fee (from 09/05/2026 per BigSeller), 3,000đ per order processing fee (from 27/10/2025, official), commission 1.5–19.8% by category — [VnBusiness](https://vnbusiness.vn/hai-ong-lon-shopee-va-tiktok-shop-cung-day-phi-san-cham-nguong-ky-luc-25-doanh-thu.html); [TikTok Seller University VN](https://seller-vn.tiktok.com/university/essay?knowledge_id=8858869405370113&lang=en); [dinhdai.tech calculator 10/2026](https://dinhdai.tech/calculator); [datagent.io](https://datagent.io/tiktok-shop-vs-shopee-fees-2026/)

### Inferences
- Rough price bands: tools built for marketplace sellers (BigSeller free tier, AutoShopee at 200–500k, Nav at 99k) are cheaper for pure-online multi-shop sellers. POS suites (Sapo 249–449k, KiotViet 270–490k, Haravan 300–680k) win when there is a physical store or a website. Chat tools (Pancake) are added on top.
- Accounting and e-invoices are a weak spot for most marketplace tools. MISA (eShop + AMIS + meInvoice) is the main native option, so a "sales tool + MISA" stack is likely common.
- Livestream and affiliate management is mostly absent from mainstream order/inventory tools. Pancake (social livestream order capture) and a few desktop tools (Nav Shop Manager for affiliates) partly cover it.

### Gaps
- No official, readable price pages for Nhanh.vn, MISA eShop, Pancake, Ginee VN or UpBase. Page fetching was blocked, so even Sapo/BigSeller numbers come from search snippets.
- Nothing found on GoSell, Bizfly, EcomEasy, SellerSmart or Anchanto in Vietnam (searches returned no relevant results). Anchanto is generally an enterprise SEA tool, but that is not verified here.
- No independent market-share data on which tool VN sellers use most. BigSeller's 1.1M figure covers all of SEA and is self-reported.
- Feature-level detail per tool (shipping label printing, livestream, reports) was not verified tool by tool from primary pages.

## Q2. Features coverage and official partner status

### Takeaway
Order sync, inventory sync, cross-listing and label printing are table stakes across Sapo, Haravan, Nhanh, KiotViet, BigSeller and AutoShopee. Chat aggregation is offered by Haravan, Pancake and AutoShopee. Accounting/e-invoice is offered mainly by MISA. Partner status is mostly self-claimed: BigSeller (TikTok Shop "Class S ISV") and UpBase ("official partner of TikTok Shop, Shopee, Lazada"). I found no primary partner list confirming Sapo, Haravan, KiotViet, Nhanh or Pancake.

### Cited Findings
- TikTok Shop Partner Center has an "Enterprise Service" category for SEA including VN, covering ERP management — [partner.tiktokshop.com](https://partner.tiktokshop.com/docv2/page/64f1989064ed2e0295f3c1b5)
- BigSeller is listed as a TikTok Marketing Partner on a third-party directory — [tuku.co](https://tuku.co/en/tiktok-partners/bigseller)
- UpBase claims to be an official TikTok Shop / Shopee / Lazada partner and offers TSP services — [upbase.vn](https://upbase.vn/phan-mem-quan-ly-ban-hang-shopee-lazada-tiktokshop/); [koctiktok.vn/upbase](https://koctiktok.vn/upbase/)
- Sapo partners with ONETIK, which describes itself as an official partner giving direct access to platform teams for disputes and policy issues. The claim is ONETIK's, not Sapo's — [sapo.vn blog](https://www.sapo.vn/blog/sapo-hop-tac-cung-onetik)
- Sapo markets dedicated TikTok Shop order and warehouse management pages — [sapo.vn TikTok](https://www.sapo.vn/ban-hang-tren-tiktokshop.html); [sapo.vn blog TikTok warehouse](https://www.sapo.vn/blog/phan-mem-quan-ly-kho-tiktok)
- MISA eShop syncs products, inventory, prices and order status, and links to meInvoice for e-invoices — [misaeshop.vn](https://www.misaeshop.vn/)
- Haravan aggregates chat from Shopee, TikTok, FB, IG and Zalo OA. On Omni Advanced and above it is said to capture orders from Facebook livestream comments (single third-party source) — [haravan.com/omnichannel](https://www.haravan.com/omnichannel); [sheet.com.vn](https://sheet.com.vn/so-sanh/phan-mem-quan-ly-ban-hang-da-kenh)
- Chat-aggregation comparison of 5 tools across Shopee, Lazada and TikTok — [blog.autoshopee.com](https://blog.autoshopee.com/phan-mem-gop-chat-shopee-tiktok-lazada-so-sanh/) (vendor)

### Inferences
- "Official partner" is a marketing claim in VN. Any tool selection should be checked against the TikTok Shop Partner Center / Shopee Open Platform app listing, and through the shop's own authorization screen.

### Gaps
- No access to the Shopee Open Platform partner list or the TikTok Shop VN ISV list. Partner status for Sapo, Haravan, KiotViet, Nhanh and Pancake is unconfirmed.
- A full feature matrix (affiliate/KOC management, livestream analytics, returns handling, reports) is not verified from primary sources.

## Q3. Operating models beyond software

### Takeaway
Besides software there are three main models:
- **3PL fulfillment** connected directly to the platforms: Boxme, plus the platforms' own programs (Shopee Xử Lý / FBS).
- **Outsourced shop operation agencies**: monthly fee of about 6–50M VND and/or 2–5% revenue share.
- **DIY Excel/Google Sheets**: free templates from MISA and Sapo, a 799k paid template, and Sheets add-ons.

Platform fees of about 25% or more are pushing sellers to compare these models.

### Cited Findings
- Boxme connects directly with Shopee, Lazada and TikTok Shop. It promises order processing within 2–4 hours, has fulfillment centers in Hanoi and HCMC, and a network of 6 FCs across VN, TH and PH. It appeared at TikTok Shop Vietnam Summit 2026 — [boxme.asia wiki](https://boxme.asia/wiki-category/claim-support/); [boxme.asia Summit 2026](https://boxme.asia/vi/boxme-tai-tiktok-shop-vietnam-summit-2026-4-bai-toan-van-hanh-khi-don-hang-tang-nhanh/)
- Boxme indicative pricing: 20–50k VND per order and 5–10k VND per pallet per month for storage (third-party listing, not official) — [merchize.com](https://merchize.com/top-cong-ty-fulfillment-viet-nam/)
- Shopee Xử Lý (FBS): Shopee stores, packs and ships the seller's goods — [sapo.vn blog fees 2026](https://www.sapo.vn/blog/phi-dich-vu-shopee-la-gi-tinh-phi-dich-vu-shopee)
- Seasonal warehouse service for sale peaks on Shopee, Lazada and TikTok — [toannhat.com](https://toannhat.com/dich-vu-kho-cho-nha-ban-hang-shopee-lazada-tiktok-shop-mua-sale/)
- Agencies:
  - LDH Media: 9.9/15/25M per month, or a 2–5% revenue-share partnership (excluding 8% VAT); TikTok Shop setup from 9M one-time — [ldhmedia.com](https://ldhmedia.com/dich-vu/van-hanh-shopee)
  - Height Media: 24M for 3 months + 2% revenue — [ecom24h.vn](https://ecom24h.vn/height-media-dan-dau-xu-huong-van-hanh-shopee-va-tiktok-shop-cho-doanh-nghiep-viet-a391.html)
  - Height Entertainment: 10–50M per month or revenue share — [ecom24h.vn](https://ecom24h.vn/height-entertainment-toi-uu-van-hanh-shopee-va-tiktok-shop-be-phong-tang-truong-cho-doanh-nghiep-a448.html)
  - Dinhdai.tech: about 6M per month for one platform, about 9M for multiple — [dinhdai.tech/services](https://dinhdai.tech/services)
- UpBase sells end-to-end eCommerce operations, combining software, TSP services and KOC/livestream — [upbase.asia](https://upbase.asia/end-to-end-ecommerce-operation)
- Excel/Sheets templates:
  - MISA: 10+ free Excel sales templates and an order template updated for 2026; the cosmetics template has Shopee and TikTok Shop channel columns — [amis.misa.vn](https://amis.misa.vn/?p=45106); [amis.misa.vn order template](https://amis.misa.vn/68376/); [amis.misa.vn cosmetics](https://amis.misa.vn/85436/file-excel-quan-ly-ban-hang-my-pham/)
  - MISA eShop: a file that calculates Shopee/TikTok fees — [misaeshop.vn](https://www.misaeshop.vn/?p=2939)
  - Fixeets: free Google Sheets order add-on — [Google Workspace Marketplace](https://workspace.google.com/marketplace/app/order_management_with_sheets/27861515857?hl=vi)
  - SheetStore: 799k one-time, with no marketplace API — [sheet.com.vn](https://sheet.com.vn/so-sanh/phan-mem-quan-ly-ban-hang-da-kenh)
- ERP integration: HexaSync (an integrator) sells MISA AMIS ↔ eCommerce integration from 19M VND/year — [hexasync.vn](https://www.hexasync.vn/bang-gia)
- Fee pressure: VN online sellers hit by Shopee/TikTok fee increases in 2026 — [VietnamNet](https://vietnamnet.vn/en/vietnam-s-online-sellers-hit-by-shopee-and-tiktok-shop-fee-increases-2380241.html); [VnExpress Intl](https://e.vnexpress.net/news/business/data-speaks/shopee-tiktok-shop-fee-hikes-to-squeeze-vendors-profits-4861224.html)

### Inferences
- Templates suit micro shops. Once there are several shops on both platforms, manual export/import of orders and inventory becomes the bottleneck (MISA's own pages say so — [misaeshop.vn](https://www.misaeshop.vn/?p=23421)). Template vendors have an incentive to say this, but it is a plausible threshold.
- Agency revenue-share (2–5%) on top of roughly 25–30% platform fees significantly erodes margin. A cheap software stack + in-house staff is likely the default for SMEs, with agencies used by brands.

### Gaps
- No official TikTok Shop VN fulfillment (FBT) or Shopee FBS rate card retrieved.
- No independent data on what share of VN sellers use agencies, 3PLs or Excel.

## Q4. Anything built on Microsoft Power Platform / Dynamics 365 for Shopee / TikTok Shop (VN/SEA)

### Takeaway
There is no Microsoft first-party Power Platform connector for Shopee or TikTok Shop. A few third-party Dynamics 365 Business Central connectors exist, some from SEA (Singapore) publishers, plus iPaaS options. I found nothing Vietnam-specific. Power Platform use is limited to custom builds (Dataverse reporting, Power Automate consulting).

### Cited Findings
- TikTok Shop Connector for D365 Business Central on Microsoft Marketplace, publisher Winspire Solutions (Singapore, per publisher ID). It syncs shops, items, orders and payments, and supports the Essential and Premium editions — [Microsoft Marketplace](https://marketplace.microsoft.com/en-us/product/pubid.winspiresolutions-sg|aid.tiktok|pappid.68cf002f-8f2a-4c4b-bf42-ffe4436c238f?tab=overview)
- NMatrix Shopee Connector for Business Central, publisher NMatrix Consulting Services Pte Ltd (Singapore). It pulls orders, updates order status and handles payout statements for reconciliation — [Microsoft Marketplace](https://marketplace.microsoft.com/en-us/product/pubid.nmatrixconsultingservicespteltd1615266682374|aid.nmxshpcon|pappid.9b7a9269-13d4-4e81-8b8d-a0289e2717f9?tab=overview)
- Ecosire offers BC extensions for TikTok Shop and Shopee (built to order, calling the Shopee Open Platform API). It mentions surfacing data via Dataverse — [ecosire TikTok](https://ecosire.com/apps/dynamics-365-business-central/d365bc-tiktok-shop-connector); [ecosire Shopee](https://ecosire.com/apps/dynamics-365-business-central/d365bc-shopee-marketplace-connector)
- iPaaS and managed integrations:
  - Workato: D365 ↔ TikTok Shop — [workato.com](https://www.workato.com/integrations/microsoft_dynamics_crm~tiktok-shop)
  - APIWORX: D365 ↔ TikTok Shop, live in 5–10 business days (vendor claim) — [apiworx.com](https://apiworx.com/flows/microsoft-dynamics-365-tiktok-shop)
  - OneCart: D365 ↔ 15+ channels including Shopee, Lazada and TikTok Shop — [getonecart.com](https://www.getonecart.com/integrations/d365/tiktokshop/)
- A consultancy page lists Power Apps / Power Automate work for Shopee, Lazada and TikTok Shop (about 3 years old) — [ireadcustomer.com](https://ireadcustomer.com/en/industry/microsoft-dynamics-customization-for-ecommerce)

### Inferences
- In VN, the Microsoft stack is a niche. The local SME default is Sapo/KiotViet/Haravan/BigSeller + MISA. A Power Platform solution would likely be a custom build using custom connectors to the Shopee Open Platform and TikTok Shop Partner APIs, or reuse of the SG-published BC connectors. That is a gap, and possibly an opportunity.

### Gaps
- No VN-specific Dynamics/Power Platform partner found doing Shopee/TikTok integration. Connector pricing was not retrieved. Not confirmed whether the marketplace connectors support VN shops or VND/e-invoice (Decree 123 / meInvoice-style) requirements.
