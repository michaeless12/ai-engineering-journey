# AI Engineering Journey Log

## Dec 3, 2026 (catch-up entry)
Hours: [about 60 total since October]

**Did**
- Built and deployed Ada, an AI ordering assistant for a Lagos restaurant (Python, Streamlit, Groq API).
- Added day-based menus, delivery zones, nutrition tags, closing hours, brand colors and a WhatsApp order button.
- Order totals are calculated in Python through tool calling, not by the model.
- Finished the Week 4 class assignments (RAG pipeline and a Streamlit app) myself.
- Wrote the README with a test table, and checked my GitHub Wrapped (28 commits, 10 active days).
- Started planning toward an AI engineering job or freelance work by April.

**Learned 
- Cosine similarity compares the direction of two lists of numbers, so similar meanings score high.
- When a RAG answer is wrong, check the retrieved chunks first. If the right chunk isn't there, no prompt will fix it.
- Streamlit reruns the whole script on every click, so session state stops it from re-embedding the document.
- The model shouldn't do math. Python does the calculation and the model only reports it.
- Pushing to GitHub is not the same as the live app updating. It needs a redeploy or a reboot.

**Broke / fixed**
- The live app was running old code, so it missed the menu question and accepted a soup on the wrong day. Fixed by committing again and rebooting the app.
- A tester found my debug panel showing raw data. Removed it from `app.py`.
- Ada offered orders for tomorrow when closed. Added a rule against it.
- My theme file was named `config.toml.` with an extra dot, so it didn't load. Fixed the name.

**Honest note:** I built this with AI guidance. I understand how it works in practice, but I can't yet explain the theory. CS50P and writing tests are how I fix that.

**Tomorrow**
- CS50P Lecture 0
- Replace placeholder prices and calories in Ada
- Run the test table on the live app
