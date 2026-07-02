# Travel Itinerary & Quotation Generator - Webapp

Branded front-end for the n8n workflow **Travel Itinerary & Quotation Generator v2**.

## Live form
- Webapp (GitHub Pages): serves `index.html`, which embeds the n8n form
- Direct n8n form: https://n8n-7mnx.srv1714377.hstgr.cloud/form/travel-quotation

## How it works
1. **Trip details** - client, company (logo auto-fetched from Drive), destination, dates, pax, hotel categories to quote, output channels (PDF / Email / WhatsApp).
2. **Optional components** - car, cruise, flight, train, entry tickets, food. Flight/train/entry details are asked on a follow-up page only when selected.
3. **Circuit taxi rates** - the destination's taxi workbook (Drive folder) is scanned across all vendor tabs; the lowest all-inclusive rate is used. If no rate matches, a manual taxi prompt appears.
4. **Costing** - hotel (per category, from Tariff_Master) + car + cruise (Andaman Cruise sheet) + flight + train + entry + food, then **5% GST**, then a **markup %** prompt.
5. **Output** - branded Google Doc -> PDF saved to Drive (link-shared), optional Gmail with PDF attached, optional WhatsApp click-to-send message.

## Data sources (Google Drive)
- Company logos: folder `1w1DS44YDE8b78CvMr2wj-IyL5y9hOg6Z`
- Cruise rates: folder `1Hc50ajn9cbhp2-gtQuSLwKw8tYyifMBP` (Andaman Cruise sheet, one tab per sector)
- Taxi circuit rates: folder `1PLJMS4SAD2tHGG3yE4fH1W262DFKhYq9` (one xlsx per destination, one tab per vendor)
- Hotel tariffs: `Tariff_Master` Google Sheet
- Packages (auto itinerary): folder `1iwj2Bjd8Ykb3jHFwLzzwgZZdu_EJFcnr`

## Maintenance
- **Add a company**: drop its logo in the logo folder and add the name to the Company dropdown in the form trigger (or choose "Other" and type the name - the logo is matched by first word).
- **Add a destination's taxi rates**: add `<State> Taxi.xlsx` to the taxi folder with one tab per vendor (`Tour Plan | Sedan | SUV | ... ` header rows).
- **Add hotels**: add rows to Tariff_Master.
