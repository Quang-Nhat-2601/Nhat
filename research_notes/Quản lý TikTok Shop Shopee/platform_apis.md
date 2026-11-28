# Developer/API Side of TikTok Shop, Shopee (and Lazada) in Vietnam: Feasibility for a Solo Power Platform Developer

Research date: 2026-11-28. Method note: the official doc portals **partner.tiktokshop.com**, **open.shopee.com**, plus daynhauhoc.com, wizlynxgroup.com and hookdeck.com were **unreachable from the research sandbox** (DNS blocked). Facts from those sites come from search-engine snippets only, not from reading the full pages. Treat them as "snippet-level" evidence and re-verify against the live portals. Third-party sources are flagged as such; dates are given where known.

## 1. TikTok Shop Partner Center / Open API: capabilities, auth, limits, VN onboarding, App Store

### Takeaway
TikTok Shop has a mature Open API (versioned "202309" and later) with two developer tracks. **Seller (in-house) developers** build custom apps for their own shop data only. **App developers/ISVs** build public apps that other sellers authorize, and must register with a company business certificate matching the registration region. A solo developer without a company can realistically use only the seller-developer route, building for their own or a client's verified shop. Being an ISV listed in the App & Service Store needs a registered business.

### Cited Findings
**Developer tracks and registration**
- Two tracks. A "seller developer" builds custom apps limited to the developer's own seller data. An "app developer / system integrator (ISV)" builds public apps that can request authorization to access other sellers' data. — [TikTok Shop Partner Center: developer onboarding (snippet)](https://partner.tiktokshop.com/docv2/page/developer-onboarding)
- Seller developers: the seller account must first pass business (KYB) or **individual (KYC)** verification. The shop must be activated and bound to an Account Manager before registering as a developer. The developer registration email should match the shop's registration email, a common cause of failed applications. — [Partner Center doc (snippet)](https://partner.tiktokshop.com/docv2/page/64f19899cb677b0286e75d67); [Seller developer onboarding one-pager (snippet)](https://partner.tiktokshop.com/docv2/page/seller-developer-onboarding-onepager)
- ISVs must use a **different email** from any seller account; a shop email makes the system treat you as a seller developer only. The registration region must match the company's business certification, and the company's **business certificate and registration info** must be uploaded. Local partners should choose only the local market as target market. — [Partner Center developer onboarding (snippet)](https://partner.tiktokshop.com/docv2/page/developer-onboarding)
- Compliance & legal review: "US/UK and some markets" require it, so budget 3+ weeks. Vietnam is not named in the snippet. — [Partner Center developer onboarding (snippet)](https://partner.tiktokshop.com/docv2/page/developer-onboarding)
- Partners in markets other than US/UK are assessed case by case before an app goes live (third-party summary). — [oski.site overview](https://oski.site/blog/tiktok-shop-api-integration-companies)
- The Developer Terms of Service govern API use. — [TikTok Shop Developer ToS](https://partner.tiktokshop.com/docv2/page/6506bc942f024f02be400315)
- Partner Center ToS: for partners in Singapore, Malaysia or **Vietnam**, TikTok does not process payments/refunds on the partner's behalf. This means app fees are billed partner-to-seller, not through TikTok. — [TikTok Shop Partner Center ToS (snippet)](https://partner.tiktokshop.com/docv2/page/6506bbf2de672602b7bc0697)

**Distribution / App Store**
- Partner Center is the portal for developers, talent agencies and service partners. It offers API, widget and webhook documentation, a development (test) shop, and a route to list apps in the App Store. — [TikTok Shop Partner Center (Tokopedia instance)](https://partner.tokopedia.com/)
- A "public service" can be found by any seller through the App and Service Store; TikTok Shop reviews partners before go-live. — [oski.site](https://oski.site/blog/tiktok-shop-api-integration-companies)
- TikTok Shop ranks ISVs in tiers. BigSeller claims it was ranked "#1 Class S ISV in Southeast Asia" (2025), with Vietnam sellers among its users. This is a vendor self-claim. — [BigSeller blog](https://www.bigseller.pro/blog/articleDetails/4126/bigseller-malaysia-tiktok-shop.htm)
- Creator authorization exists as a separate flow (affiliate/creator APIs). — [Creator authorization guide](https://partner.tiktokshop.com/docv2/page/creator-authorization-guide)

**API modules**
- The Open API covers orders & fulfillment, product catalog & inventory, financial settlement, and other areas. — [oski.site](https://oski.site/blog/tiktok-shop-api-integration-companies); [AppSeConnect ERP guide](https://www.appseconnect.com/knowledgebase/complete-technical-guide-integrating-tiktok-shop-with-erp-systems-for-proper-e-commerce-operations)
- APIs before version 202309 are legacy. Current paths look like `/order/202309/orders`. — [tiktok-shop npm README](https://cdn.jsdelivr.net/npm/tiktok-shop@2.0.0/README.md)
- Webhooks are available, and they are signed differently from API requests: HMAC-SHA256 over `app_key` + raw request body, keyed with `app_secret`, delivered in the Authorization header. — [Hookdeck: Verify TikTok Shop webhooks (snippet)](https://hookdeck.com/webhooks/tiktok-shop/verify); [Hookdeck guide (snippet)](https://hookdeck.com/webhooks/platforms/guide-to-tiktok-shop-webhooks-features-and-best-practices)

**Auth model and token lifetimes**
- OAuth 2.0. The developer registers an app (app key + app secret); merchants authorize the app and grant specific API scopes. — [oski.site](https://oski.site/blog/tiktok-shop-api-integration-companies); [Apideck: create an app in TikTok Shop Partner Center](https://developers.apideck.com/connectors/tiktok/docs/application_owner+oauth_credentials)
- The token exchange is a GET to `auth.tiktok-shops.com/api/v2/token/get`, with a separate refresh endpoint (`grant_type=refresh_token`). `access_token_expire_in` is an absolute Unix timestamp, and the default validity is **7 days**. TikTok suggests refreshing about every 7 days. — [UseResponse/Hemi TikTok auth doc](https://help.useresponse.com/hemi/knowledge-base/article/marketplaces-tiktok-marketplace-integration-v2-tiktok-authentication-database-structure_1)
- Conflicting figures: general TikTok (non-Shop) v2 OAuth docs say 24 h or 2 h access tokens and 180-day refresh tokens. These apply to TikTok Login/Display APIs, not the Shop API. — [TikTok for Developers: user access token management](https://developers.tiktok.com/docs/en/oauth-user-access-token-management)
- A third-party guide says the refresh-token expiry is tied to the authorization period the seller granted, so a connection can lapse earlier than a fixed schedule suggests. — [EchoTik blog](https://echotik.live/blog/tiktok-shop-api-errors-authentication-integration-guide)
- Request signing for 202309: sort the query params (excluding sign and access_token), concatenate them with the path and body, wrap the result with app_secret, and take the HMAC-SHA256 lowercase hex digest. Chilkat publishes C# and Python samples. — [Chilkat C# sample](https://example-code.com/csharp/tiktok_shop_authorized_shops.asp); [Chilkat Python sample](https://example-code.com/chilkat2-python/tiktok_shop_authorized_shops.asp)

**Rate limits**
- No official Shop-specific numbers were retrievable. Third-party guides cite error code `20001` / HTTP 429 for throttling and recommend exponential backoff. — [EchoTik blog](https://echotik.live/blog/tiktok-shop-api-errors-authentication-integration-guide); [TikTok v2 rate-limit page (general API)](https://developers.tiktok.com/docs/en/tiktok-api-v2-rate-limit)

**Vietnam seller-side context**
- TikTok Shop VN seller registration: third-party guides disagree. One says a sole proprietor can register with CCCD plus residence proof. Another requires a household business (hộ kinh doanh) or company registration, a VN bank account, and KYC. — [vnmarketinsights.com](https://vnmarketinsights.com/guides/how-to-sell-on-tiktok-shop-vietnam/); [alibaba.com product insights](https://www.alibaba.com/product-insights/vietnam-tiktok-registration-guide-2026.html)
- VN seller fees (2026) also conflict between sources: 12.5% marketplace / 15.5% Mall plus a 6% transaction fee (from 9 May 2026) vs 14% / 16%. — [tiklytics](https://www.tiklytics.com/data/tiktok-shop-fees/vietnam); [vnmarketinsights](https://vnmarketinsights.com/guides/how-to-sell-on-tiktok-shop-vietnam/)

### Inferences
- **Vietnam is a supported market.** VN is explicitly referenced in the Partner Center ToS and VN sellers use ISV tools. The ISV region must match the business certificate, so a VN-registered company or household business is needed to be a VN ISV.
- **An individual can access the API only as a seller developer**, since individual KYC is allowed for seller accounts. That covers a single shop, or the shops of a client whose credentials the developer is given. A public multi-seller app (ISV) appears to require a company business certificate.
- The 7-day access token means a scheduled refresh flow is needed, e.g. a daily Power Automate recurrence or Azure Function timer, with tokens stored in Dataverse or Key Vault.
- From background knowledge, not verified this session: the 202309 API family includes Authorization, Shop, Product, Order, Fulfillment, Logistics, Return & Refund, Finance, Promotion, Customer Service (IM conversations), Affiliate (seller/creator), Analytics/Data, and Event/Webhook modules, with webhook topics such as ORDER_STATUS_CHANGE and PRODUCT_STATUS_CHANGE. Livestream-specific APIs exist mainly as analytics for LIVE sessions. Verify on partner.tiktokshop.com.

### Gaps
- Official per-endpoint rate limits (QPS) for TikTok Shop are unknown; the portal was unreachable.
- App Store listing fees and revenue share: nothing found. The ToS snippet implies no TikTok-processed payment in VN, i.e. no rev-share collection mechanism, but this is unconfirmed.
- Whether VN ISVs need the compliance/legal review (3+ weeks) or a security assessment: not confirmed.
- Exact refresh-token lifetime for Shop API: not confirmed from an official page.
- Whether KiotViet, Sapo, Haravan or Pancake are official TikTok Shop VN partners: not found.

## 2. Shopee Open Platform: partner types, API v2, push, VN access, licensing, review, Service Market

### Takeaway
Shopee Open Platform (API v2; v1 was fully deprecated 26 Dec 2022) uses partner_id + partner_key with HMAC-SHA256 signing, a 4-hour access token and a 30-day refresh token. Account types include Seller in-house systems and Third-party Partner Platform (ISV). ISV approval requires a registered business, a live product with demonstrable integrations, and trial access for reviewers. A VN developer was reportedly rejected three times in late 2026 for lacking a live product. Data-protection rules include annual security assessments (pentest/code review) for internet-facing apps.

### Cited Findings
**Partner types and onboarding**
- Third-party Partner Platform (ISV) criteria (third-party guide, about 2024, possibly dated): a registered business with valid documents; an existing live product with e-commerce integrations; HTTPS with TLS 1.2; and trial-account login details for reviewers. Apply via Open Platform Console → App Management → choose account type → business info. — [Rollout: Shopee API essentials](https://rollout.com/integration-guides/shopee/api-essentials)
- **Vietnam case (Nov 2026, forum, unverified):** an applicant for the ISV type (Third-party Partner Platform) was rejected 3 times for not having a live product with identifiable integrations via a trial account. They asked whether showing one client's live system would count as serving a single seller and push them to the "seller in-house" type. — [daynhauhoc.com thread (snippet; site unreachable)](https://daynhauhoc.com/t/hoi-kinh-nghiem-dang-ky-shopee-open-platform-loai-isv-third-party-partner-platform-bi-tu-choi-3-lan-can-chuan-bi-tai-khoan-dung-thu-the-nao/137146)
- VN Business Seller registration requires a business registration certificate and VN tax ID with exactly matching name/tax info. This applies to seller accounts, not the ISV track. — [Zibird: start selling on Shopee VN](https://www.zibird.com/blog/start-selling-on-shopee-vietnam)

**Auth and signing**
- Access token about 4 hours; refresh token about 30 days. — [InlineX Shopee API guide](https://developer.inlinex.com.sg/blog/shopee-api-integration-guide-sellers); [singaporeapi.com](https://singaporeapi.com/apis/shopee-open-platform)
- Signature = hex HMAC-SHA256 (key = partner_key) over `partner_id + api_path + timestamp + access_token + shop_id` for shop-level calls. Token get/refresh calls omit access_token from the base string. — [Shopee official TW PDF, API v1/v2 auth (2020-09)](https://deo.shopeemobile.com/shopee/seller/seller_cms/c575929f948611337e1249564c2b8ff6/[TW][Open%20API]API%20v1_v2%E6%8E%88%E6%AC%8A%E6%96%B9%E6%B3%95%20(2020_09)_newnew.pdf); [automationnocode.com](https://automationnocode.com/guidelines-for-creating-sign-and-retrieving-access-token-for-shopee-api/)
- Every API call must be signed. — [api2cart Shopee guide](https://api2cart-com.translate.goog/api-technology/shopee-api/?_x_tr_sl=en&_x_tr_tl=id&_x_tr_hl=id&_x_tr_pto=tc)

**Push notifications**
- The push URL is set in the Open Platform console. SDKs dispatch events on receipt and validate the Authorization signature of push requests. — [laraditz/shopee](https://root.packagist.org/packages/laraditz/shopee); [minchao/shopee-php](https://github.com/minchao/shopee-php)

**Data scope and security**
- The API restricts data strictly to a shop's internal operations; reviews are only accessible for the shop's own orders. — [DEV Community / EasyData](https://dev.to/easydata123/shopee-data-collection-with-api-what-data-you-can-and-cannot-access-4b1b); [easydata.io.vn](https://easydata.io.vn/blog/shopee-data-collection-with-api/)
- Shopee Open Platform Data Protection Policy (copy of unverified provenance): **annual security assessments** for internet-facing apps (application security incl. penetration test and code review), a separate review for mobile apps, and PCI-DSS audit evidence if requested before access to relevant APIs. — [Studocu copy](https://www.studocu.com/in/document/university-of-kerala/history-of-english-literature/shopee-open-platform-data-protection-policy-overview/161812030)
- A security vendor says current Shopee guidance ties pentest requirements to specific conditions (e.g. Thailand sellers, buyer PII) and advises confirming with Shopee. — [wizlynx group (snippet)](https://www.wizlynxgroup.com/news/shopee-penetration-testing-requirements/)

### Inferences
- **For a solo developer without a company, the Seller in-house route** (for one's own or a client's shop) is the realistic entry point. ISV/Third-party Partner Platform needs a registered business and an already-live product, which creates a chicken-and-egg problem for new ISVs.
- The 4-hour access token means refresh must run at least every ~3.5 h. The 30-day refresh token means a shop that goes un-synced for 30 days must be re-authorized.
- If the app stores buyer PII (names, addresses, phones) on an internet-facing endpoint, expect Shopee to ask for a security assessment or pentest at some point.
- From background knowledge, not verified this session: v2 modules include product, mediaspace, shop, merchant, order, logistics, returns, payment (escrow/income), discount, bundle_deal, add_on_deal, voucher, shop_flash_sale, follow_prize, top_picks, shop_category, account_health, ads, public, push, global_product (CBSC), first_mile, sellerchat (whitelist), livestream (newer, limited). Push codes include order status push, tracking-number push, and shop authorization/deauthorization push. Shopee also runs an "App Store"/Service Market where ISVs list apps. Verify on open.shopee.com.

### Gaps
- Official rate limits for Shopee v2: not retrieved.
- Shopee Service Market/App Store listing requirements and revenue share: not found.
- Whether the Seller in-house type caps the number of shops, and whether an individual seller (non-business) can register as in-house: not confirmed.
- Whether sellerchat/livestream APIs are open to VN in-house developers: not confirmed.
- Official 2024–2026 policy-change notices (API tightening, mandatory assessments): no official announcement found.

## 3. Lazada Open Platform (brief comparison)

### Takeaway
Lazada Open Platform (Alibaba-style API) supports Vietnam. The developer account is separate from the seller account, and app creation needs approval (about 24 h per one integrator). It uses app key/secret with a signed request, an auth code that must be exchanged within 30 minutes, and refresh tokens valid 30 days (Testing apps) or 180 days (Online apps). Lazada also has a Service Market for listing apps.

### Cited Findings
- Open Platform account is separate from seller account; app creation takes about 24 h after approval; Development → App Management → Create App. — [Odoo Lazada connector docs](https://www.odoo.com/documentation/master/applications/sales/sales/lazada_connector/setup.html)
- Developer account requires the "Software Developer" role chosen at sign-up. — [Anchanto: get API keys for Lazada](https://support.anchanto.com/hc/en-us/articles/25927647483537-How-to-Get-API-Keys-for-Lazada-A-Quick-Guide)
- Auth code must be exchanged within 30 minutes for access + refresh tokens. Refresh token is valid for 30 days (Testing) or 180 days (Online). — [API2Cart](https://api2cart.com/?p=45030)
- Supported regions: ID, MY, PH, SG, TH, **VN**. — [API2Cart: connect Lazada](https://api2cart.com/how-to-connect-lazada-to-api2cart/)
- Lazada Service Market exists for ISV apps, e.g. Anchanto OM. — [Anchanto: subscribe on Lazada Service Market](https://support.anchanto.com/hc/en-us/articles/33143972605073-How-to-Subscribe-to-the-Anchanto-OM-App-on-Lazada-Service-Market)
- A Node.js SDK exists. — [lazada-open-platform-sdk (npm)](https://npmjs.com/package/lazada-open-platform-sdk)

### Inferences
- Lazada's longer refresh-token lifetime (180 d) makes it operationally easier than Shopee (30 d). Its signing (HMAC-SHA256 over sorted params) is similar to TikTok's, so one signing helper could serve both.

### Gaps
- VN-specific business-license requirements for Lazada ISV: not found. Access-token lifetime: not stated in the sources.

## 4. Recent policy changes 2024–2026 (platform + Vietnam law)

### Takeaway
Three Vietnamese legal changes directly affect a sales-management app:
1. **Decree 117/2025** (from 1 Jul 2025): platforms withhold VAT and PIT for household and individual sellers.
2. **Personal Data Protection Law 91/2025/QH15 + Decree 356/2025** (from 1 Jan 2026): replaces Decree 13/2023, with fines up to 5% of revenue.
3. **E-commerce Law 122/2025/QH15 + Decree 248/2026** (from 1 Jul 2026): livestream identity verification and at least 12-month livestream data retention by platforms.

Platform-side, TikTok Shop moved all integrations to the 202309+ API versions, and Shopee enforces data-protection assessments.

### Cited Findings
**Tax: Decree 117/2025/NĐ-CP**
- Effective 01/07/2025. It covers resident and non-resident households and individuals selling on e-commerce and digital platforms. Platforms with payment functions must withhold, declare and pay VAT and PIT for sellers on every successful transaction regardless of value. — [MISA AMIS](https://amis.misa.vn/228691/moi-nghi-dinh-117-2025/); [VCCI](https://vcci.com.vn/tin-tuc/san-giao-dich-thuong-mai-dien-tu-nop-thue-thay-cho-ho-kinh-doanh-tu-ngay-1-7); [EY Vietnam](https://www.ey.com/vi_vn/technical/tax/tax-and-law-updates/tin-nhanh-tu-van-thue-nhan-su-thang-6-nam-2025-nghi-dinh-117-ve-quan-ly-thue-doi-voi-hoat-dong-kinh-doanh-tren-nen-tang-thuong-mai-dien-tu-nen-tang-so)
- Withholding occurs when a transaction is confirmed successful and payment is accepted. Rates depend on business sector. If goods vs services is unclear, the higher rate applies. Withheld amounts need not be re-declared by the seller, and sellers may authorize platforms to issue e-invoices. Forms: 01/CNKD-TMĐT, 01-1/BK-CNKD-TMĐT, 03/CNKD-TMĐT (refund). — [Luật Việt An](https://luatvietan.vn/thue-kinh-doanh-thuong-mai-dien-tu-cua-ho-ca-nhan-theo-nghi-dinh-117-2025-nd-cp.html); [VnEconomy](https://vneconomy.vn/san-da-nop-thue-thay-ho-kinh-doanh-online-co-can-ke-khai-va-phat-hanh-hoa-don.htm); [thuvienphapluat](https://thuvienphapluat.vn/documents/law.aspx?id=o%3DpReE9URXTm)

**Personal data: Law 91/2025/QH15 + Decree 356/2025/NĐ-CP**
- The law was passed 26/6/2025 and took effect 1/1/2026 (5 chapters, 39 articles), repealing Decree 13/2023. Decree 356/2025, issued 31/12/2025, is effective 1/1/2026. — [PwC Vietnam (Jan 2026)](https://www.pwc.com/vn/vn/publications/legal-news-brief/20260128-new-rules-personal-data-protection.html); [EY legal alert (Mar 2026)](https://www.ey.com/content/dam/ey-unified-site/ey-com/vi-vn/technical/tax/documents/ey-vietnam-legal-alert-march-2026-decree-no356-2025-nd-cp-providing-detailed-guidance-for-implementation-of-personal-data-protection-law-viet.pdf); [thuvienphapluat: Decree 356](https://thuvienphapluat.vn/van-ban/Quyen-dan-su/Nghi-dinh-356-2025-ND-CP-huong-dan-Luat-Bao-ve-du-lieu-ca-nhan-687428.aspx)
- Art. 41 of Decree 356 gives small enterprises and startups a 5-year compliance grace period from 1/1/2026, reportedly not extended to household businesses or micro-enterprises; others must comply immediately. Administrative fines go up to 5% of revenue; Decree 330 sets sanctions. — [VCCI](https://vcci.com.vn/tin-tuc/luat-bao-ve-du-lieu-ca-nhan-luu-y-ve-hanh-lang-phap-ly-moi-cho-doanh-nghiep); [EY: Decree 330](https://www.ey.com/content/dam/ey-unified-site/ey-com/vi-vn/technical/tax/documents/ey-vn-decree-330-providing-sanctions-for-personal-data-protection.pdf)
- Processing sensitive data requires a data-processing impact assessment dossier, and the small-business exemption does not apply to it. — [Luật Việt An: Decree 356 vs 13](https://luatvietan.vn/diem-moi-cua-nghi-dinh-356-2025-so-voi-nghi-dinh-13-2023-ve-huong-dan-bao-ve-du-lieu-ca-nhan.html)
- Note: the grace-period scope (who counts as "small", and whether micro/household are excluded) was not checked against the original Art. 41 text.

**E-commerce Law 122/2025/QH15 (effective 1/7/2026) + Decree 248/2026/NĐ-CP**
- Passed 10/12/2025; 7 chapters, 42 articles; the first law to regulate livestream selling and affiliate marketing. — [thuvienphapluat](https://thuvienphapluat.vn/van-ban/Thuong-mai/Luat-Thuong-mai-dien-tu-2025-so-122-2025-QH15-662035.aspx?tab=7); [lsvn.vn](https://lsvn.vn/trach-nhiem-nguoi-livestream-ban-hang-phai-tuan-thu-a168346.html)
- Livestreamers must complete electronic identity verification before broadcasting (Art. 24) and meet tax and invoice obligations. Platforms must verify livestreamer identity and store livestream audio/video for at least 12 months. — [MOJ infographic](https://moj.gov.vn/portal/tin-tuc/infographic/tu-ngay-0172026-nguoi-lam-livestream-ban-hang-bat-buoc-phai-xac-thuc-danh-tinh-tfs1wv50f7.html); [Cần Thơ PBGDPL](https://pbgdpl.cantho.gov.vn/trach-nhiem-cua-chu-quan-nen-tang-thuong-mai-dien-tu-trong-hoat-dong-livestream-ban-hang); [thuvienphapluat Q&A](https://thuvienphapluat.vn/hoi-dap-phap-luat/du-lieu-livestream-ban-hang-phai-luu-tru-toi-thieu-bao-nhieu-thang-tu-0172026-138084453.html)
- Decree 248/2026/NĐ-CP details the law, including livestream rules. — [Tiền Phong](https://tienphong.vn/nguoi-livestream-phai-xac-thuc-danh-tinh-chiu-trach-nhiem-voi-noi-dung-quang-cao-post1862410.tpo)
- Foreign-element platforms must have a legal presence or authorized representative in VN. Online sellers can no longer be anonymous. — [VnEconomy](https://vneconomy.vn/luat-thuong-mai-dien-tu-2025-cam-cuong-va-minh-bach-hoa-thi-truong.htm); [Báo Văn hóa](https://baovanhoa.vn/phap-luat/ban-hang-online-khong-con-duoc-an-danh-nguoi-ban-can-lam-gi-de-khong-vi-pham-242177.html)

**Platform-side**
- TikTok Shop: all APIs before 202309 are legacy. — [tiktok-shop npm README](https://cdn.jsdelivr.net/npm/tiktok-shop@2.0.0/README.md); [EcomPHP README](https://github.com/EcomPHP/tiktokshop-php)
- Shopee: v1 fully deprecated after 26 Dec 2022. The data protection policy requires annual security assessments. — [minchao/shopee-php](https://github.com/minchao/shopee-php); [Studocu copy of policy](https://www.studocu.com/in/document/university-of-kerala/history-of-english-literature/shopee-open-platform-data-protection-policy-overview/161812030)

### Inferences
- **Decree 117 is a feature opportunity.** Finance/settlement APIs (TikTok Finance statements, Shopee escrow/income) should expose the withheld VAT/PIT lines, letting the app reconcile payouts vs gross sales and prepare tax records for household sellers. Verify the field names in each API.
- **PDPL applies to the app developer as a data processor.** Syncing buyer names, phones and addresses into Dataverse makes the developer (or the seller's business) a processor/controller. That requires a processing agreement with the seller, a privacy notice, and likely a data-processing impact assessment dossier. Masking or minimizing buyer PII reduces exposure and also helps with Shopee/TikTok security reviews.
- The E-commerce Law's livestream obligations fall on platforms and livestreamers, not on third-party management apps. Livestream analytics features remain feasible via API.

### Gaps
- No official TikTok Shop or Shopee announcements found on 2025–2026 API access tightening or mandatory audits for VN ISVs specifically.
- Whether Decree 117 withholding appears as explicit fields in the TikTok/Shopee finance APIs: not verified.
- Full text of Decree 248/2026 and Decree 356 Art. 41: not read directly.

## 5. Practical integration notes: SDKs, connectors, Power Automate / Azure Functions and HMAC signing

### Takeaway
There are no official Microsoft/Power Platform connectors for TikTok Shop or Shopee. Community SDKs exist mainly in PHP and Node.js; a C# or Python implementation is straightforward because both platforms use plain HMAC-SHA256. Power Automate custom connectors support a C# custom-code script, but it is limited to under 5 seconds, a single file, and under 1 MB. The more robust pattern is an **Azure Function (C# or Python)** as a signing proxy and token-refresh service, called from Power Automate via HTTP or a custom connector. Third-party unified-API vendors (Apideck, Truto, API2Cart) are a paid alternative.

### Cited Findings
**SDKs and libraries**
- TikTok Shop PHP: EcomPHP/tiktokshop-php (v2.x targets 202309+). — [GitHub](https://github.com/EcomPHP/tiktokshop-php); [Packagist](https://root.packagist.org/packages/ecomphp/tiktokshop-php)
- TikTok Shop Node: `tiktok-shop` npm (app_key/app_secret config, signature by URL or path+params), plus `tiktok-shop-client`. — [npm](https://npmjs.com/package/tiktok-shop); [socket.dev](https://socket.dev/npm/package/tiktok-shop-client)
- TikTok Shop C#/Python signing samples (Chilkat, commercial library): sort params, append secret, HMAC-SHA256 lowercase hex. — [Chilkat C#](https://example-code.com/csharp/tiktok_shop_authorized_shops.asp)
- TikTok Shop Go: jianjungki/tiktok. — [pkg.go.dev](https://beta.pkg.go.dev/github.com/jianjungki/tiktok)
- Shopee PHP: minchao/shopee-php (includes push signature validation), dilneiss/shopee-php, laraditz/shopee (Laravel, webhooks), syscage/sdk-shopee-php, mu-hanz/shoapi (v2). — [minchao](https://github.com/minchao/shopee-php); [laraditz](https://root.packagist.org/packages/laraditz/shopee); [mu-hanz/shoapi](https://github.com/mu-hanz/shoapi)
- Shopee MCP server package (Node): @codespar/mcp-shopee. — [npm](https://www.npmjs.com/package/@codespar/mcp-shopee)
- Lazada Node SDK: lazada-open-platform-sdk. — [npm](https://npmjs.com/package/lazada-open-platform-sdk)
- Unified API vendors with TikTok Shop connectors: Apideck, Truto, Stacksync, Celigo, API2Cart (Shopee/Lazada). Odoo apps exist for TikTok Shop and Lazada. — [Apideck](https://www.apideck.com/integrations/tiktok); [Truto](https://truto.one/integrations/detail/tiktokshoppartner/); [Celigo](https://celigo.com/integrations/tiktok-shop); [Odoo tiktok_shop_ept](https://apps.odoo.com/apps/modules/18.0/tiktok_shop_ept); [API2Cart](https://api2cart.com/how-to-connect-lazada-to-api2cart/)

**Power Platform custom code limits**
- One script file per connector, under 1 MB total; must finish in **under 5 seconds**; class `Script : ScriptBase` with `ExecuteAsync`; .cs/.csx upload only; testable only in Power Automate/Power Apps; feature launched as public preview. — [Microsoft Learn: Write code in a custom connector](https://learn.microsoft.com/en-us/connectors/custom-connectors/write-code); [Power Platform blog](https://www.microsoft.com/en-us/power-platform/blog/power-automate/add-code-to-your-custom-connector/); [Microsoft Learn training](https://learn.microsoft.com/en-us/training/modules/custom-code-connectors/build-script-class)
- One community report says custom code stopped executing (requests went straight to backend). This is anecdotal. — [Power Users forum](https://powerusers.microsoft.com/t5/Connector-Development/C-code-in-custom-connector-not-executing/m-p/1299696)

### Inferences
- **HMAC in a custom connector is possible.** From background knowledge, not verified this session: the Microsoft "write code" page lists System.Security.Cryptography among supported namespaces, so `HMACSHA256` can be used in the script. The partner secret must still live somewhere, either hardcoded in the script or passed as a connection parameter. Token refresh (stateful) cannot be done in the script, so it needs a flow plus Dataverse or Key Vault.
- **Recommended architecture for a solo developer:**
  1. An Azure Function (consumption plan; C# or Python) handles signing, token storage and refresh (TikTok ~7 d, Shopee 4 h/30 d, Lazada), and webhook/push receivers with signature verification.
  2. Data lands in Dataverse or SQL.
  3. Power Automate/Power Apps call the Function via a custom connector without needing secrets.

  Power Automate's "When an HTTP request is received" trigger could receive webhooks directly, but it cannot verify HMAC signatures natively. Native expressions lack an HMAC function (background knowledge; verify).
- Raw-body-sensitive webhook verification (TikTok: app_key + raw body) is fragile in Power Automate because JSON re-serialization changes the body. This is another reason to put an Azure Function in front.
- Premium licensing: custom connectors and the HTTP action require Power Automate Premium per user/flow. Factor this into cost (pricing not researched here).

### Gaps
- No Power Automate custom connector or community connector specific to TikTok Shop/Shopee VN was found.
- No official TikTok-maintained or Shopee-maintained SDK repos were confirmed in search results. TikTok Partner Center reportedly offers downloadable SDKs, but this was unverified because the portal was unreachable.
- No Vietnamese developer blog post walking through TikTok Shop/Shopee API onboarding was retrieved beyond the daynhauhoc thread snippet.
