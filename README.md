# Nana's Kitchen: hidden help for women under a partner's control

SheSafe Online Regional Hackathon 2026 · **Challenge 1: Safety and hidden communication (J.J.)**
Team: Tringa Baftiu (Kosovo)

## What it does
Nana's Kitchen looks like an ordinary Balkan recipe website (5 recipes, categories and search, in 4 languages). It hides a private help space for women whose partner checks their phone, messages and search history.

1. **Secret entry:** type the secret word in the recipe search box: `cinnamon` (EN), `kanellë` (SQ), `цимет` (MK) or `cimet` (BCMS). The help space opens in that language.
2. **Understand:** she ticks what is happening to her (phone checking, tracking, isolation, money control, threats, physical violence) and gets a clear answer: controlling behaviour or violence, and always *"It is not your fault"*.
3. **Find help:** police number for her country, and real support organisations from the SheSafe stakeholder database.
4. **Safe contact:** instead of calling (which shows in her call log), she asks a counsellor to contact her at a safe time with a disguised SMS ("Pharmacy: your order is ready").
5. **Silent SOS:** the kitchen timer is at the top of every page: **hold it for 3 seconds**. An emergency screen shows the police number, and (simulated) shares her location with a trusted contact and alerts an organisation. A normal tap just starts the timer.
6. **Organisation side (demo):** a counsellor dashboard shows the incoming request (country, language, risk level, safe time) and sends the disguised SMS.

**Safety by design:** no account, no database, nothing stored on the device. Quick exit (✕ button or Esc) returns to the recipe and wipes all answers. The help space also hides itself after 60 seconds without activity or when she switches apps.

**Languages:** Albanian, Macedonian, BCMS and English (switch at the bottom of the recipe page or inside the help space).

## How to run it
It is one HTML file with no dependencies.
- **Live demo:** https://triinga.github.io/nanas-kitchen/
- Or open `index.html` in any browser (phone or computer).
- To see the organisation view directly, add `#organisation` to the link.
- "Add to Home Screen" in the phone browser creates a "Nana's Kitchen" icon that opens like an app.

## Demo flow (60 seconds)
Recipe → type `kanellë` → "Help me understand" → tick signs → choose Kosovo → "Yes, with a disguised message" → "See my options" → "Request a safe contact" → "Demo: see what the organisation receives" → "Send disguised SMS" → ✕ Exit. Then hold the timer for the SOS.

## Known limitations (honest status)
| Part | Status |
|---|---|
| Disguise, secret word, questions, results, quick exit, auto-hide, 4 languages | **Working** |
| Police numbers (AL 129, BA 122, XK 192, ME 122, MK 192, RS 192) | Working, numbers to be re-verified |
| Organisations | Real names from the SheSafe stakeholder database (indicative; check before contacting) |
| Counsellor contact, disguised SMS, SOS location sharing and alert | **Simulated**: nothing is sent |
| Visiting the site appears in browser history | By design it appears as "Nana's Kitchen – Balkan home recipes" |
| Translations (MK, BCMS) | AI-assisted; need a native-speaker check |
| Content | Needs review by specialists (e.g. ASTRA) and testing with survivors before real use |

This is a hackathon prototype, not an emergency service. Use only fictional data.

## Next steps
1. Pilot with one partner organisation in one municipality (real counsellor dashboard and SMS gateway).
2. Each woman chooses her own secret word; organisations can rotate words.
3. Expert review of all content; security and privacy audit; testing with survivors.
4. Scale: municipality → city → country → all six Western Balkan economies (81 responder organisations in the SheSafe database).

## Sustainability
Always free for women (a payment would leave a trace). Funded by institutions: yearly licences for municipalities, shelters and helplines (their own version and counsellor dashboard), EU / UN Women grants, and telecom CSR partnerships.
