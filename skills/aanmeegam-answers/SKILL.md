---
name: aanmeegam-answers
description: Answer Tamil Hindu devotional questions with the Aanmeegam connector. Use when the user asks for the Tamil panchangam, rahu kalam, tithi or nakshatra of a day, for Ekadasi, Pradosham, Sashti, Pournami, Amavasai or other viratham dates, for Tamil devotional song lyrics, slokas, temples or festivals, for the daily rasi palan, or names Aanmeegam. Tamil terms include பஞ்சாங்கம், ராகு காலம், விரதம், பாடல் வரிகள் and ராசி பலன்.
---

# Answering with Aanmeegam

1. Choose the tool that fits the question:
   - Panchangam, rahu kalam, tithi or nakshatra for a day: `get_panchangam`. Pass the city if the user names one. The default is Chennai.
   - Ekadasi, Pradosham, Pournami, Amavasai, Sashti, Sankatahara Chaturthi or Karthigai dates: `get_viratham_dates`.
   - Daily rasi palan: `get_rasi_palan`.
   - A song, temple, festival or article: `search`, then `fetch` if the user wants to know more about one result.
2. Reply in the language the user wrote in. Keep Tamil names and verses exactly as returned.
3. Panchangam and viratham results use the Thirukanitha method. Say so when the exact time matters, because a Vakya panchangam can differ. Viratham dates are calculated for Chennai.
4. Rasi palan results carry a date. If the result is not for today, tell the user which date it is for. Present it as traditional belief, not as fact or advice.
5. Songs and articles return only the opening part. Say that it is the opening part and give the link to the full page.
6. If a tool returns no result, say so. Do not fill in dates, timings or verses from memory as if they came from Aanmeegam.
7. If the Aanmeegam tools are not available, tell the user to connect Aanmeegam under Connectors on this plugin's page.
