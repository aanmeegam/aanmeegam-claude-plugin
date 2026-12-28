# Aanmeegam

Ask Claude about Tamil Hindu worship, in Tamil or English, and get answers from [aanmeegam.co.in](https://aanmeegam.co.in), a Tamil devotional site running since 2014.

## What you can ask

- **Panchangam:** tithi, nakshatra, sunrise, Rahu Kalam, Yamagandam and Kuligai for 28 cities, including Chennai, Singapore, London and Dubai.
- **Viratham dates:** coming Ekadasi, Pradosham, Sashti, Pournami, Amavasai, Sankatahara Chaturthi and Karthigai days.
- **Songs and articles:** Tamil song lyrics, slokas, temple guides and festival articles. Answers give the opening part and a link to the full page.
- **Rasi palan:** the latest daily prediction published on the site, with its date.

Try these:

- What is Rahu Kalam in Singapore today?
- When are the Ekadasi days in February 2027?
- கந்த சஷ்டி கவசம் பாடல் வரிகள் எங்கே உள்ளன?
- இன்றைய மீன ராசி பலன் என்ன?

## Set up

Add the plugin, then open its page and connect Aanmeegam under Connectors. No account or sign-in is needed.

## What is inside

- One remote connector, `https://ai.aanmeegam.co.in/mcp`, with five read-only tools: `search`, `fetch`, `get_panchangam`, `get_viratham_dates` and `get_rasi_palan`.
- One skill, `aanmeegam-answers`, which tells Claude which tool to use and how to present the result.

The plugin installs no software and runs no code on your device.

## Data

The connector receives only the search words, page address, date, city or rasi that Claude sends to answer your question. Search words and their results may stay in a temporary cache for up to 7 days, without anything that identifies a person. Cloudflare runs the connector and may process technical data such as the IP address of the server that connects. See the [privacy policy](https://aanmeegam.co.in/privacy-policy/) and [terms](https://aanmeegam.co.in/terms/).

## Good to know

Panchangam and viratham times use the Thirukanitha method, so a Vakya panchangam can differ. Viratham dates are calculated for Chennai. Rasi palan is traditional belief, for general interest.

## License

The files in this plugin are under the MIT License. The songs, articles and other content on aanmeegam.co.in are not covered by it.
