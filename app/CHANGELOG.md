# Changelog

## [1.52.1-beta](https://github.com/santiabe04/onaks_system/compare/v1.52.0-beta...v1.52.1-beta) (2026-12-24)


### Bug Fixes

* **deps:** override vulnerable effect and mysql2 ([#144](https://github.com/santiabe04/onaks_system/issues/144)) ([d955459](https://github.com/santiabe04/onaks_system/commit/d9554598880151d5150bf5d0a8df9f001b4974bf))

## [1.52.0-beta](https://github.com/santiabe04/onaks_system/compare/v1.51.0-beta...v1.52.0-beta) (2026-11-10)


### Features

* **orders:** email customers when their order changes state ([#130](https://github.com/santiabe04/onaks_system/issues/130)) ([99f2483](https://github.com/santiabe04/onaks_system/commit/99f2483d27ab74d48705cd8e928f931a1fbb411c))

## [1.51.0-beta](https://github.com/santiabe04/onaks_system/compare/v1.50.0-beta...v1.51.0-beta) (2026-11-10)


### Features

* **stock:** count inventory from the phone with barcode scanning ([#128](https://github.com/santiabe04/onaks_system/issues/128)) ([2a8817c](https://github.com/santiabe04/onaks_system/commit/2a8817cf23d2e7206b1b91f9830abf7346c49016))

## [1.50.0-beta](https://github.com/santiabe04/onaks_system/compare/v1.49.0-beta...v1.50.0-beta) (2026-11-10)


### Features

* **stock:** track lots and expiry dates with first-expired-first-out ([#126](https://github.com/santiabe04/onaks_system/issues/126)) ([88e6b5d](https://github.com/santiabe04/onaks_system/commit/88e6b5d55c801bb90a78d642ef957309f00bf2fc))

## [1.49.0-beta](https://github.com/santiabe04/onaks_system/compare/v1.48.0-beta...v1.49.0-beta) (2026-11-09)


### Features

* **checkout:** pay by bank transfer with a proof the admin validates ([#124](https://github.com/santiabe04/onaks_system/issues/124)) ([832a9c9](https://github.com/santiabe04/onaks_system/commit/832a9c93292fc55345da237b8edc10a66d2950f0))

## [1.48.0-beta](https://github.com/santiabe04/onaks_system/compare/v1.47.0-beta...v1.48.0-beta) (2026-11-09)


### Features

* **reports:** subtract returns from sales and margin reports ([#122](https://github.com/santiabe04/onaks_system/issues/122)) ([0a01f60](https://github.com/santiabe04/onaks_system/commit/0a01f60ab796f1503a708af251593d50f744967a))

## [1.47.0-beta](https://github.com/santiabe04/onaks_system/compare/v1.46.0-beta...v1.47.0-beta) (2026-11-09)


### Features

* **shop:** add repeat order, company favorites and most-ordered products ([#118](https://github.com/santiabe04/onaks_system/issues/118)) ([220cb29](https://github.com/santiabe04/onaks_system/commit/220cb295ab9a9604fd387e544d0da06be884831c))


### Bug Fixes

* **shop:** make the most-ordered ranking stable and scope the shop e2e ([#120](https://github.com/santiabe04/onaks_system/issues/120)) ([fe2e567](https://github.com/santiabe04/onaks_system/commit/fe2e567711cb0a9901c529a0d39be4c4c2091998))

## [1.46.0-beta](https://github.com/santiabe04/onaks_system/compare/v1.45.0-beta...v1.46.0-beta) (2026-11-06)


### Features

* **orders:** add customer credit notes and returns ([#116](https://github.com/santiabe04/onaks_system/issues/116)) ([3f2b49e](https://github.com/santiabe04/onaks_system/commit/3f2b49e751c668f47479ef8b1edc7acb3fc9d603))

## [1.45.0-beta](https://github.com/santiabe04/onaks_system/compare/v1.44.0-beta...v1.45.0-beta) (2026-10-30)


### Features

* **credit:** hold orders over the customer's credit limit or with overdue debt ([#113](https://github.com/santiabe04/onaks_system/issues/113)) ([bee337e](https://github.com/santiabe04/onaks_system/commit/bee337e64e88991b2870d186fa16bb396137b1a5))

## [1.44.0-beta](https://github.com/santiabe04/onaks_system/compare/v1.43.0-beta...v1.44.0-beta) (2026-10-30)


### Features

* **reports:** add sales and margin report ([#111](https://github.com/santiabe04/onaks_system/issues/111)) ([56331e1](https://github.com/santiabe04/onaks_system/commit/56331e1fa18b442841a939567c9521971bf84aed))

## [1.43.0-beta](https://github.com/santiabe04/onaks_system/compare/v1.42.0-beta...v1.43.0-beta) (2026-10-30)


### Features

* **pricing:** add price lists and per-customer discounts ([#109](https://github.com/santiabe04/onaks_system/issues/109)) ([5bb0b12](https://github.com/santiabe04/onaks_system/commit/5bb0b12214665c544bc30549e26b0e20219892bb))

## [1.42.0-beta](https://github.com/santiabe04/onaks_system/compare/v1.41.0-beta...v1.42.0-beta) (2026-10-30)


### Features

* **orders:** let admins place orders on behalf of customers ([#107](https://github.com/santiabe04/onaks_system/issues/107)) ([926f1c4](https://github.com/santiabe04/onaks_system/commit/926f1c4879986519b68afdf40011ac264b5347a0))

## [1.41.0-beta](https://github.com/santiabe04/onaks_system/compare/v1.40.0-alpha...v1.41.0-beta) (2026-10-29)


### Features

* **admin:** show the installed version and release the beta ([#105](https://github.com/santiabe04/onaks_system/issues/105)) ([e5d21eb](https://github.com/santiabe04/onaks_system/commit/e5d21ebfa44b4d2c77ad8b87b2e60ac0577db706))

## [1.40.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.39.0-alpha...v1.40.0-alpha) (2026-10-29)


### Features

* **deploy:** add production compose with caddy and automatic backups ([#102](https://github.com/santiabe04/onaks_system/issues/102)) ([4361bb1](https://github.com/santiabe04/onaks_system/commit/4361bb1b057a50f8faed915767d3502f7b108e07))

## [1.39.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.38.2-alpha...v1.39.0-alpha) (2026-10-29)


### Features

* **seed:** add demo data behind SEED_DEMO ([#100](https://github.com/santiabe04/onaks_system/issues/100)) ([86358e2](https://github.com/santiabe04/onaks_system/commit/86358e2e7de044dca49f72cd0469c21f455dadb9))

## [1.38.2-alpha](https://github.com/santiabe04/onaks_system/compare/v1.38.1-alpha...v1.38.2-alpha) (2026-10-29)


### Bug Fixes

* **ui:** improve layout on phones ([#98](https://github.com/santiabe04/onaks_system/issues/98)) ([8f73fce](https://github.com/santiabe04/onaks_system/commit/8f73fce3e0628575b928c464f2c9f257f62133e4))

## [1.38.1-alpha](https://github.com/santiabe04/onaks_system/compare/v1.38.0-alpha...v1.38.1-alpha) (2026-10-29)


### Bug Fixes

* **security:** add security headers and harden csv export and delivery files ([#96](https://github.com/santiabe04/onaks_system/issues/96)) ([67bcab3](https://github.com/santiabe04/onaks_system/commit/67bcab30dababd6bea9880bc33fd536c353237e2))

## [1.38.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.37.0-alpha...v1.38.0-alpha) (2026-10-29)


### Features

* **picking:** add picking lists with confirmation and product locations ([#93](https://github.com/santiabe04/onaks_system/issues/93)) ([b32888f](https://github.com/santiabe04/onaks_system/commit/b32888f27610310d60c2fc5f789b2c648544791e))

## [1.37.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.36.0-alpha...v1.37.0-alpha) (2026-10-29)


### Features

* **purchases:** add supplier account with payment orders and credit notes ([#91](https://github.com/santiabe04/onaks_system/issues/91)) ([3ce3a55](https://github.com/santiabe04/onaks_system/commit/3ce3a550175a08e2a25fbc4d8bf7f85190bbd2b4))

## [1.36.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.35.0-alpha...v1.36.0-alpha) (2026-10-29)


### Features

* **purchases:** add supplier invoices with three-way match ([#89](https://github.com/santiabe04/onaks_system/issues/89)) ([dbde9ed](https://github.com/santiabe04/onaks_system/commit/dbde9edac25f1ce9bdd01b6d4d1b60b966d41c47))

## [1.35.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.34.0-alpha...v1.35.0-alpha) (2026-10-29)


### Features

* **purchases:** add goods receipts with stock entry and differences ([#87](https://github.com/santiabe04/onaks_system/issues/87)) ([397f28d](https://github.com/santiabe04/onaks_system/commit/397f28d14d9a5d86a594040e0dc4876c9182ade7))

## [1.34.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.33.0-alpha...v1.34.0-alpha) (2026-10-28)


### Features

* **purchases:** add minimum stock and purchase orders with suggestions ([#85](https://github.com/santiabe04/onaks_system/issues/85)) ([1d2a96a](https://github.com/santiabe04/onaks_system/commit/1d2a96a3136ae0fbf03b8b5a0254dc2fcc97d445))

## [1.33.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.32.0-alpha...v1.33.0-alpha) (2026-10-28)


### Features

* **delivery:** close route sheets with cash reconciliation ([#83](https://github.com/santiabe04/onaks_system/issues/83)) ([4ccac48](https://github.com/santiabe04/onaks_system/commit/4ccac48dab32ab8845b3876d318b274431f5448f))

## [1.32.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.31.0-alpha...v1.32.0-alpha) (2026-10-28)


### Features

* **delivery:** support partial deliveries with stock returns and write-offs ([#81](https://github.com/santiabe04/onaks_system/issues/81)) ([e83df38](https://github.com/santiabe04/onaks_system/commit/e83df38acbb6aaea594eb0b9c84f9ac3541703b7))

## [1.31.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.30.0-alpha...v1.31.0-alpha) (2026-10-28)


### Features

* **delivery:** record each stop from the phone with signature, photo and payment ([#79](https://github.com/santiabe04/onaks_system/issues/79)) ([a444d47](https://github.com/santiabe04/onaks_system/commit/a444d473a1099e3eb27fbf07f215608fac2b1508))

## [1.30.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.29.0-alpha...v1.30.0-alpha) (2026-10-28)


### Features

* **delivery:** add route sheets with stops, departure and printing ([#77](https://github.com/santiabe04/onaks_system/issues/77)) ([9ad9006](https://github.com/santiabe04/onaks_system/commit/9ad9006bc4ad76df887640704028ef15b6e3b566))

## [1.29.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.28.0-alpha...v1.29.0-alpha) (2026-10-28)


### Features

* **delivery:** add driver role, drivers and vehicles ([#75](https://github.com/santiabe04/onaks_system/issues/75)) ([2683758](https://github.com/santiabe04/onaks_system/commit/268375876bf4eb961433e684ccbd41d17ad21b62))

## [1.28.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.27.0-alpha...v1.28.0-alpha) (2026-10-28)


### Features

* **orders:** add bulk order state change ([#73](https://github.com/santiabe04/onaks_system/issues/73)) ([3356eb4](https://github.com/santiabe04/onaks_system/commit/3356eb4131ec8eb5a185eda0fbb2132fe04b6104))

## [1.27.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.26.0-alpha...v1.27.0-alpha) (2026-10-28)


### Features

* **orders:** let customers cancel pending orders and change them whe… ([#71](https://github.com/santiabe04/onaks_system/issues/71)) ([f745c27](https://github.com/santiabe04/onaks_system/commit/f745c27fc907f9200d1d769f2bbc33f768915933))
* **orders:** let customers cancel pending orders and change them when allowed ([f745c27](https://github.com/santiabe04/onaks_system/commit/f745c27fc907f9200d1d769f2bbc33f768915933))

## [1.26.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.25.0-alpha...v1.26.0-alpha) (2026-10-28)


### Features

* **account:** add debtors list and customer balance in my orders ([#69](https://github.com/santiabe04/onaks_system/issues/69)) ([995a152](https://github.com/santiabe04/onaks_system/commit/995a152533c002451c9e2f9101ad0dc7909bc902))

## [1.25.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.24.0-alpha...v1.25.0-alpha) (2026-10-28)


### Features

* **account:** add customer account with payments, refunds and voids ([#67](https://github.com/santiabe04/onaks_system/issues/67)) ([8526fdf](https://github.com/santiabe04/onaks_system/commit/8526fdfba8b51747211dac7ec64a3f1369fca2f4))

## [1.24.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.23.0-alpha...v1.24.0-alpha) (2026-10-28)


### Features

* **orders:** manage order states with stock deduction and history ([#65](https://github.com/santiabe04/onaks_system/issues/65)) ([16f0692](https://github.com/santiabe04/onaks_system/commit/16f06926b9d1d6ca50d6835381279d0f57b1ae65))

## [1.23.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.22.0-alpha...v1.23.0-alpha) (2026-10-28)


### Features

* **orders:** apply order filters to the by-zone view and CSV export ([#63](https://github.com/santiabe04/onaks_system/issues/63)) ([d3c50b1](https://github.com/santiabe04/onaks_system/commit/d3c50b1a41ed2050824ce7a10029924b77aebaaa))

## [1.22.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.21.0-alpha...v1.22.0-alpha) (2026-10-28)


### Features

* **orders:** add admin orders list with filters ([#61](https://github.com/santiabe04/onaks_system/issues/61)) ([23ff1e0](https://github.com/santiabe04/onaks_system/commit/23ff1e07a63b1a2e277dfd6d2a67a90fcaefa0e2))

## [1.21.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.20.0-alpha...v1.21.0-alpha) (2026-10-28)


### Features

* **orders:** add print view, CSV export and weekly orders widget ([#58](https://github.com/santiabe04/onaks_system/issues/58)) ([76a859e](https://github.com/santiabe04/onaks_system/commit/76a859eab86e19cf03e0770cc5515437d4499535))

## [1.20.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.19.0-alpha...v1.20.0-alpha) (2026-10-28)


### Features

* **orders:** add admin orders by zone and order detail ([#55](https://github.com/santiabe04/onaks_system/issues/55)) ([f56819f](https://github.com/santiabe04/onaks_system/commit/f56819f66dce84e4b2ab4b2aff9419ed8518fdc7))

## [1.19.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.18.0-alpha...v1.19.0-alpha) (2026-10-28)


### Features

* **orders:** add checkout, customer order history and reserved stock ([#53](https://github.com/santiabe04/onaks_system/issues/53)) ([f5c935d](https://github.com/santiabe04/onaks_system/commit/f5c935db692bc1c0fbcca17d3152c7f40e371ccb))

## [1.18.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.17.0-alpha...v1.18.0-alpha) (2026-10-28)


### Features

* **cart:** add customer cart and decimal flag for measurement units ([#51](https://github.com/santiabe04/onaks_system/issues/51)) ([59f395d](https://github.com/santiabe04/onaks_system/commit/59f395df4fea89cb1b3a8f2e93bd81efd3e2b308))

## [1.17.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.16.0-alpha...v1.17.0-alpha) (2026-10-28)


### Features

* **catalog:** add customer catalog with search, categories and product detail ([#49](https://github.com/santiabe04/onaks_system/issues/49)) ([b21c29d](https://github.com/santiabe04/onaks_system/commit/b21c29d3133105473f232733aa4ee3e624255f1f))

## [1.16.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.15.0-alpha...v1.16.0-alpha) (2026-10-28)


### Features

* **users:** manage user accounts with generated passwords ([#47](https://github.com/santiabe04/onaks_system/issues/47)) ([5ccfcfc](https://github.com/santiabe04/onaks_system/commit/5ccfcfc97f0e0f8ab07d4bb17ad9c4abfcbf0c8c))

## [1.15.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.14.0-alpha...v1.15.0-alpha) (2026-10-28)


### Features

* **customers:** add customers, people and delivery addresses ([#45](https://github.com/santiabe04/onaks_system/issues/45)) ([384e0d9](https://github.com/santiabe04/onaks_system/commit/384e0d9b81511e671b87b455f594b67129f6f5de))

## [1.14.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.13.0-alpha...v1.14.0-alpha) (2026-10-27)


### Features

* **purchasing:** add suppliers and the products they supply ([#43](https://github.com/santiabe04/onaks_system/issues/43)) ([c8c7c8f](https://github.com/santiabe04/onaks_system/commit/c8c7c8faef4f6824a7cc467b6cabf45e7f5e5ccd))

## [1.13.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.12.0-alpha...v1.13.0-alpha) (2026-10-27)


### Features

* **customers:** add states and cities management ([#41](https://github.com/santiabe04/onaks_system/issues/41)) ([3f493e4](https://github.com/santiabe04/onaks_system/commit/3f493e413f3981e7b99a0a74913fd384b9499850))

## [1.12.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.11.0-alpha...v1.12.0-alpha) (2026-10-27)


### Features

* **inventory:** add per-warehouse stock with movement ledger ([#39](https://github.com/santiabe04/onaks_system/issues/39)) ([c215173](https://github.com/santiabe04/onaks_system/commit/c215173279be70255819a77d1707fb494b553856))

## [1.11.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.10.0-alpha...v1.11.0-alpha) (2026-10-27)


### Features

* **catalog:** add products with images, search and filters ([#37](https://github.com/santiabe04/onaks_system/issues/37)) ([9056309](https://github.com/santiabe04/onaks_system/commit/905630988dcc699c8e1bb69db4384eb6cafef856))

## [1.10.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.9.0-alpha...v1.10.0-alpha) (2026-10-27)


### Features

* **catalog:** add VAT rates catalog ([#35](https://github.com/santiabe04/onaks_system/issues/35)) ([dc67a90](https://github.com/santiabe04/onaks_system/commit/dc67a90f20260c638a9e72e00c518158fb26b30c))

## [1.9.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.8.0-alpha...v1.9.0-alpha) (2026-10-27)


### Features

* **catalog:** add warehouses ([#33](https://github.com/santiabe04/onaks_system/issues/33)) ([620ea1a](https://github.com/santiabe04/onaks_system/commit/620ea1add31a11ed94f68a5c78cfc66dd7c1f119))

## [1.8.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.7.0-alpha...v1.8.0-alpha) (2026-10-27)


### Features

* **catalog:** add hierarchical product categories ([#31](https://github.com/santiabe04/onaks_system/issues/31)) ([0846692](https://github.com/santiabe04/onaks_system/commit/084669246bbebeb593a281ac53c05541a4dc0594))

## [1.7.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.6.0-alpha...v1.7.0-alpha) (2026-10-27)


### Features

* **admin:** add sidebar layout, theme selector and dashboard ([#29](https://github.com/santiabe04/onaks_system/issues/29)) ([fdfe5c9](https://github.com/santiabe04/onaks_system/commit/fdfe5c92ec8c4179fabfe579beff560b15b85f12))

## [1.6.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.5.0-alpha...v1.6.0-alpha) (2026-10-27)


### Features

* **security:** add audit log, login lockout and session revocation ([#27](https://github.com/santiabe04/onaks_system/issues/27)) ([07c9848](https://github.com/santiabe04/onaks_system/commit/07c984861a288745a6507a8cc5ac017f5130ee8a))

## [1.5.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.4.0-alpha...v1.5.0-alpha) (2026-10-27)


### Features

* **i18n:** add Spanish and English support selected by APP_LOCALE ([#25](https://github.com/santiabe04/onaks_system/issues/25)) ([d4f1511](https://github.com/santiabe04/onaks_system/commit/d4f1511af80aaa6d8cb0209b4680d5e81041205b))

## [1.4.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.3.0-alpha...v1.4.0-alpha) (2026-10-27)


### Features

* **auth:** force password change on first login ([#21](https://github.com/santiabe04/onaks_system/issues/21)) ([9b09b29](https://github.com/santiabe04/onaks_system/commit/9b09b29c81527a20770ac5782310a82f4088bba1))

## [1.3.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.2.0-alpha...v1.3.0-alpha) (2026-10-27)


### Features

* **auth:** add permissions and route proxy ([#18](https://github.com/santiabe04/onaks_system/issues/18)) ([7961aa5](https://github.com/santiabe04/onaks_system/commit/7961aa5d82a4a7c44663d804f06aed1baa90cd56))

## [1.2.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.1.0-alpha...v1.2.0-alpha) (2026-10-27)


### Features

* **auth:** add session, login and logout ([#14](https://github.com/santiabe04/onaks_system/issues/14)) ([f8c645d](https://github.com/santiabe04/onaks_system/commit/f8c645dbaa781b106229646ccaaacd40695d3414))

## [1.1.0-alpha](https://github.com/santiabe04/onaks_system/compare/v1.0.0-alpha...v1.1.0-alpha) (2026-10-23)


### Features

* basic measurement units crud ([#12](https://github.com/santiabe04/onaks_system/issues/12)) ([707f758](https://github.com/santiabe04/onaks_system/commit/707f758d8047373bb1225a720250129aea10ff59))

## 1.0.0-alpha (2026-10-23)


### Features

* alter default page and layout view of the web ([#9](https://github.com/santiabe04/onaks_system/issues/9)) ([d93fd1e](https://github.com/santiabe04/onaks_system/commit/d93fd1e633a753338c67a96e4142e9ac7c56eb50))
* initial project setup ([0c36bc3](https://github.com/santiabe04/onaks_system/commit/0c36bc377e2c63f42a28b134f637f7a9463e0f06))
