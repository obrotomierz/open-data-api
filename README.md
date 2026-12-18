# obrotomierz.pl open data API

Open data about safe savings in Poland, served as CSV files, JSON files and a remote MCP server
for AI assistants. Read-only, no key, no sign-up. License: CC BY 4.0.

This repository holds only the public description of the API: the OpenAPI file, the list of
datasets and this README. The service itself runs on obrotomierz.pl.

## Addresses

| What | URL |
|---|---|
| MCP server (Streamable HTTP, JSON-RPC 2.0, stateless) | `https://obrotomierz.pl/mcp` |
| OpenAPI 3.1 description | https://obrotomierz.pl/dane/api/openapi.json |
| API page (EN) | https://obrotomierz.pl/en/data/api/ |
| API page (PL) | https://obrotomierz.pl/dane/api/ |
| Dataset catalog (JSON) | https://obrotomierz.pl/dane/katalog.json |
| Current bonuses and deposits (JSON) | https://obrotomierz.pl/dane/api/oferty.json |

Both API pages have a small form that sends a `tools/call` request to the server and shows the answer.

## Connect

Add `https://obrotomierz.pl/mcp` as a remote MCP server (custom connector) in your assistant.
No authentication. The server answers `initialize`, `tools/list` and `tools/call`; every
`tools/call` result names its source page on obrotomierz.pl and, where one exists, the dataset DOI.

```bash
curl -s https://obrotomierz.pl/mcp -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_bank_deposit_guarantee","arguments":{"bank":"Inbank"}}}'
```

## Tools (server version 1.3.0)

| Tool | What it returns |
|---|---|
| `get_polish_savings_bonds_offer` | Polish retail treasury savings bonds (obligacje oszczędnościowe Skarbu Państwa: OTS, ROR, DOR, TOS, COI, EDO, ROS, ROD) currently on sale: series code, term, first-period interest rate, inflation margin and early redemption fee, from the official issue letters of the Polish Ministry of Finance. |
| `get_polish_savings_bond_series` | Details of one Polish retail treasury savings bond series by its code (for example EDO1136 or COI1130): terms, margin, early redemption fee and the interest rate in every interest period that has started. |
| `get_retail_government_bonds_by_country` | Whether a country sells government bonds to individuals at issue and how they pay (inflation plus a fixed margin, market real rate, fixed, floating, step-up or prize), for all 195 countries, with the official source for each. |
| `get_eu_bank_account_opening_bonuses` | Banks in the 27 EU countries that pay a cash bonus for opening a personal current account, read one by one from bank websites, with the amount, deadline and source page. |
| `search_datasets` | Catalog of all open datasets on obrotomierz.pl (Polish banks, deposits, fees, bonds, local governments, schools, healthcare): identifier, title, short description, files with columns and row counts, license (CC BY 4.0), link and DOI. |
| `get_dataset` | Rows of one file of an obrotomierz.pl open dataset (identifier from search_datasets), exactly as in the published CSV. |
| `get_polish_deposit_rates` | Interest rates on term deposits (lokata) and savings accounts (konto_oszczednosciowe) from the rate tables of Polish cooperative and commercial banks, highest first, with the promo flag, conditions, table date and source document. |
| `get_polish_personal_account_fees` | Fees for personal accounts in Polish banks, quoted word for word from the official fee information documents (dokument dotyczący opłat): account maintenance, cards, cash, transfers and more, with the document link. |
| `get_knf_uokik_decisions_on_banks` | Decisions of the Polish Financial Supervision Authority (KNF) and the Office of Competition and Consumer Protection (UOKiK) against banks since 2020, newest first: date, bank, topic, fine in PLN, whether final, and a link to the official decision. |
| `get_polish_bank_fx_rates` | Monthly averages of buy and sell rates for CHF, EUR, USD and GBP in the exchange rate tables of 22 Polish banks since 2000, with the NBP mid rate, median spread and median sell markup over NBP in percent. |
| `get_polish_local_government_interest` | Interest that a Polish municipality (gmina), county (powiat), city or voivodeship earned on its cash in 2024 and 2025, from Ministry of Finance reports (Rb-27S, Rb-N): interest, average cash, the implied rate and a quality class with its reason. |
| `get_polish_bank_bonuses_and_deposits` | Current offers of Polish banks from the obrotomierz.pl catalog, each checked at the bank: cash bonuses for opening a personal or business account (maximum amount, the part paid just for using the account, bonus parts, enrollment deadline) and term deposits and savings accounts (annual rate, term, amount limit, rate conditions, deposit guarantee), each with a link to its page on obrotomierz.pl. |
| `calculate_polish_savings_bonds` | How much Polish retail treasury savings bonds from the current offer (ROR, DOR, TOS, COI, EDO; with family_800_plus also ROS and ROD) pay out after a given number of months on a regular account, net of the 19% capital gains tax (podatek Belki) and early redemption fees, family by family. |
| `get_polish_municipality_profile` | Profile of a Polish municipality (gmina) or city, also a county (powiat) or voivodeship, by name or TERYT code, from obrotomierz.pl open datasets: debt, cash and deposits and revenue at the end of each year since 2014 (Ministry of Finance reports), interest earned on cash in 2024 and 2025, the bank holding most of its accounts and recent tenders for budget banking services, with a link to the municipality page on obrotomierz.pl. |
| `get_bank_deposit_guarantee` | Whether money in a given bank is covered by a deposit guarantee, and by which country: about 4,600 banks in all 27 EU countries, searched by name, with the scheme that covers up to EUR 100,000. Also tells banks apart from about 1,100 payment and e-money institutions (such as Wise or ZEN), which are not banks and have no deposit guarantee. For Poland it covers cooperative banks, credit unions (SKOK) and branches, with the Polish BFG or the scheme of the home country. Sources: ECB and KNF lists, EBA register of payment institutions. |

Argument schemas and one example per tool are in `openapi.json` (`components.schemas` and the
examples of `POST /mcp`).

### What the tools do not return

- No eligibility rules for bonuses (who counts as a new client), no waiting periods between
  bonuses, no dates when a bonus is possible again, no account-fee clocks after a promotion
  and no history of past promotion editions. Those stay on the offer pages and in the bank rules.
- No affiliate links. Offer links point to the offer page on obrotomierz.pl.
- No advice. The numbers describe offers and public data; they are not a recommendation.
- Deposit guarantee: the Polish BFG covers banks licensed in Poland, cooperative banks and
  credit unions (SKOK). Branches of banks from other EU countries are covered by the scheme of
  their home country, not by BFG. For an institution with no retail offer the tool makes no claim.
- Money of local governments is not covered by BFG; the municipality profile says so in its note.

## Datasets

See [DATASETS.md](DATASETS.md): 36 datasets, 30 of them with a DOI.
Among the newer ones is the public warnings list of the Polish Financial Supervision Authority (KNF),
the firms it reported to prosecutors, as a CSV refreshed every month:
https://obrotomierz.pl/dane/ostrzezenia-knf/

## Privacy

The server stores no request contents. It keeps only an hourly count of calls per tool and
client type (for example `claude` or `openai`). Details: https://obrotomierz.pl/en/data/privacy/

## License and citation

Data: CC BY 4.0. On a web page or in an app, link the dataset page on obrotomierz.pl given in each result,
with the DOI next to it; in a paper, cite the DOI.
Contact: https://obrotomierz.pl/kontakt/

---

## Po polsku

Otwarte dane obrotomierz.pl o bezpiecznych oszczędnościach: pliki CSV i JSON oraz serwer MCP dla
czatów AI pod adresem `https://obrotomierz.pl/mcp`. Bez klucza i bez rejestracji, licencja CC BY 4.0.
Opis w OpenAPI: https://obrotomierz.pl/dane/api/openapi.json, strona: https://obrotomierz.pl/dane/api/.

Narzędzia podają obligacje skarbowe z kalkulatorem kwoty na rękę po podatku Belki, bieżące premie
za konto i lokaty, gwarancję depozytu (BFG albo system kraju centrali), finanse gmin, opłaty kont,
kursy walut w bankach i decyzje KNF i UOKiK. Nie podają reguł kwalifikacji do premii, karencji,
dat powrotu do banku, zegarów bezpłatności konta, historii edycji promocji ani linków
afiliacyjnych. Serwis nie udziela porad.

W tym repozytorium jest tylko opis API (OpenAPI, lista zbiorów, ten plik), bez kodu serwisu.
