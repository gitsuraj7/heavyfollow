I am locking in KohraCheck (The Vayu Project + Suraksha winning formula) as your flagship build. Why? Because it uses 100% real live Indian weather/visibility data (free, no API key needed), has zero fake JSON, works beautifully on mobile phones, uses real AWS services at ₹0 cost, and directly answers the Winter Hacks prompt: "Make a cold morning easier, help someone get home through the fog."
(If you ever want to swap to LanternRoom, just say "switch to LanternRoom" and I'll generate the exact same blueprint for it.)
Here is your complete, copy-paste-ready Zero-to-Winner Playbook with diagrams, a 4-day roadmap, a master SPEC.md, and exact vibe-coding prompts.
1. System Architecture Diagram
Keep this diagram—you will put a clean version of it in your README, Demo Video, and AWS Builder Center Blog (judges love seeing real AWS wiring):
Text
2. Mobile-First UI Wireframe (3 Clean Views — No Clutter!)
Notice how the UI dynamically changes its atmospheric glow (Red/Misty, Amber/Hazy, Emerald/Clear) based on real visibility:
Text
+----------------------------------+   +----------------------------------+
|  SCREEN 1: MAIN DECISION VIEW    |   |  SCREEN 2: "MOM, I'M SAFE" CARD  |
|----------------------------------|   |  (Shareable URL: /card/a8f2k)    |
|  [!] TRY WITHOUT LOGIN:          |   |----------------------------------|
|  [Replay Dec 25, 5:30 AM Fog ->] |   |  LIVE JOURNEY STATUS             |
|----------------------------------|   |  Rahul • Delhi -> Agra           |
|  [ Search Indian City / GPS ]    |   |  Updated: 2 mins ago             |
|                                  |   |                                  |
|  +----------------------------+  |   |  +----------------------------+  |
|  |  [AMBER] WAIT UNTIL 9 AM   |  |   |  |  CURRENTLY SAFE & WAITING  |  |
|  |  Visibility: 180 meters    |  |   |  |  Fog along route: 210m     |  |
|  |  Temp: 6°C | Dew Pt: 5.4°C |  |   |  |  Safe departure: 9:00 AM   |  |
|  |  Source: Open-Meteo (Live) |  |   |  +----------------------------+  |
|  +----------------------------+  |   |                                  |
|                                  |   |  [ Re-check Live Status ]        |
|  FOG CLEARANCE TIMELINE (12hr)   |   |  (Zero login needed for parents) |
|  6AM[==] 7AM[==] 8AM[====] 9AM✅ |   +----------------------------------+
|                                  |
|  [ 🎙️ Ask in Hinglish / Hindi ]  |   <-- Tapping opens voice drawer:
|  "Kya 7 baje nikalna safe hai?"  |       Answers in Hinglish + speaks
|                                  |       reply aloud grounded ONLY in
|  [ 🛡️ Create Parent Safe-Card ]  |       live numbers!
+----------------------------------+
3. Your Complete 7-Day Roadmap (Prep + Build)
🚨 HARD RULE: Do NOT create your GitHub repo or commit code before Dec 17. Commits outside Dec 17–20 get disqualified!
PRE-HACKATHON PREP (Dec 14 – Dec 16) — Zero Code, 100% Setup
Today (Dec 14): Verify your student ID on AWS Builder Center (SheerID). Create your AWS Free Tier account (you get up to $200 in free credits as a new builder).
Dec 15: Install Cursor or AWS Kiro (or prepare Claude + VS Code). Make sure Node.js (v20+), Python 3.12, and Git are installed on your laptop.
Dec 16 (8:00 PM IST): Attend the Winter Hacks speaker session! Take notes on any specific AWS tools the speaker hints at.
HACKATHON SPRINT (Dec 17 – Dec 20)
DAY 1 (Thu, Dec 17) — Core Engine + Live Deploy (CRITICAL!)
Create fresh public GitHub repo kohracheck.
Drop SPEC.md into the repo root.
Run Prompts 1 & 2 → Working mobile-responsive React app with real live Open-Meteo data, deterministic Fog Clearance Clock, and the "Try Without Login — Replay Dec 25 Dense Fog" button.
Connect GitHub repo to AWS Amplify tonight. By midnight Thursday, you already have a live https://...amplifyapp.com URL!
DAY 2 (Fri, Dec 18) — Real AWS Backend (Lambda + Bedrock/Strands + DynamoDB)
Create DynamoDB table KohraSafeCards (Partition key: cardId, String) in ap-south-1 (Mumbai) or us-east-1.
Run Prompts 3 & 4 → Deploy the Python AWS Lambda (with Function URL + CORS enabled) calling AWS Strands Agent / Amazon Bedrock (Nova Lite) for grounded Hinglish voice Q&A + saving/reading Parent Safe-Cards in DynamoDB.
DAY 3 (Sat, Dec 19) — Tactile Polish + Phone Testing
Run Prompt 5 → Add Web Speech API (Hindi/English voice input + spoken reply), sleek atmospheric fog CSS transitions, WhatsApp share button for the Safe-Card, and error fallbacks.
Test on your actual phone (and 2 friends' phones). Fix every layout overflow or slow button.
DAY 4 (Sun, Dec 20) — Demo Video + AWS Builder Center Blog (WINS PRIZES)
Record a crisp 2:30 min demo video (script provided below).
Write an honest, story-driven AWS Builder Center blog + clean README.md with your architecture diagram & live URL.
Submit at least 3 hours before the deadline!
4. Master SPEC.md (Save This File in Your Repo on Dec 17)
Create a file named SPEC.md in your project folder first and tell your AI coding tool: "Read SPEC.md before writing any code and follow it strictly."
Markdown
# KohraCheck — Project Specification

## 1. Mission
Give Indian winter commuters and college students ONE crystal-clear, trustworthy morning decision ("Go Now", "Wait Until [Time]", or "Severe Fog — Delay Travel") using real live weather physics, a Hinglish voice assistant, and a 1-tap shareable "Mom, I'm Safe" live status card.

## 2. Non-Negotiable Rules
- Mobile-first responsive design (must look stunning on 390px iPhone/Android AND desktop).
- ZERO fake hardcoded weather data in Live Mode. Always fetch real data from Open-Meteo (no API key required).
- Include a prominent "Try Without Login — Replay Dec 25, 5:30 AM (Delhi-Agra Dense Fog)" toggle banner so judges can experience severe fog even if today's weather is clear.
- Deterministic Fog Physics (NEVER let AI invent numbers):
  - RED (Severe Fog / Delay): visibility < 300m OR (temp - dew_point <= 1.0°C AND wind < 8 km/h)
  - AMBER (Moderate Fog / Wait): visibility 300m–1000m OR (temp - dew_point <= 2.5°C)
  - GREEN (Clear / Safe to Go): visibility > 1000m AND (temp - dew_point > 2.5°C)
- Scan the next 12 hourly slots to compute the exact "Fog Clearance Time" (first hour reaching GREEN).
- Show data trust badge on every card: exact city coordinates, data source ("Open-Meteo Live"), and timestamp.

## 3. Tech Stack
- Frontend: React + Vite + Tailwind CSS + Lucide React icons (Deployed on AWS Amplify).
- Live Weather APIs (Free, No Key):
  - Geocoding: https://geocoding-api.open-meteo.com/v1/search?name={city}&count=5&language=en&format=json
  - Forecast: https://api.open-meteo.com/v1/forecast?latitude={lat}&longitude={lon}&current=temperature_2m,relative_humidity_2m,apparent_temperature,wind_speed_10m&hourly=temperature_2m,dew_point_2m,visibility,wind_speed_10m,relative_humidity_2m&timezone=Asia%2FKolkata&forecast_days=2
- Backend: AWS Lambda (Python 3.12 with Function URL + CORS)
  - POST /ask -> Calls AWS Strands Agent / Amazon Bedrock (Nova Lite) to answer user questions in Hinglish/English strictly using the passed real weather JSON.
  - POST /card -> Saves a "Mom, I'm Safe" travel status card into Amazon DynamoDB (`KohraSafeCards`) and returns a short `cardId`.
  - GET /card/{cardId} -> Fetches the live safe card for parents (zero login required).
5. Exact Copy-Paste Vibe-Coding Prompts (Run in Order!)
PROMPT 1 (Day 1 Morning) — Scaffold & Live Fog Physics Engine
Paste into Cursor / Claude / AWS Kiro:
Text
Read SPEC.md carefully. Initialize a clean React + Vite + Tailwind CSS + Lucide React project in the current directory.

Build:
1. A utility `src/utils/fogEngine.js` that:
   - Fetches Indian city coordinates via Open-Meteo Geocoding API (default to "New Delhi" on first load, plus quick-pick pills for Delhi, Kanpur, Lucknow, Chandigarh, Patna, Agra).
   - Fetches live current + 24h hourly visibility, temperature_2m, dew_point_2m, wind_speed_10m, and relative_humidity_2m from Open-Meteo Forecast API.
   - Implements the exact deterministic RED / AMBER / GREEN fog decision rules from SPEC.md.
   - Calculates `clearanceTime` (the exact upcoming hour when visibility exceeds 1000m and temp-dew_point > 2.5°C).
   - Includes a realistic, clearly-labeled "Replay Mode" dataset (`DEC_25_REPLAY`): Dec 25, 5:30 AM on Delhi–Agra Yamuna Expressway with 45m visibility, 4.8°C temp, 4.5°C dew point, gradually clearing to 1,400m at 9:30 AM.
2. Make sure all error states (network failure, city not found) are handled gracefully with clean UI messages. Do not create any login screen.
PROMPT 2 (Day 1 Afternoon) — Stunning Responsive Atmospheric UI
Text
Now build the main mobile-first responsive UI in `src/App.jsx` using Tailwind CSS with an atmospheric glassmorphic winter design:

1. Top Banner: A sleek, impossible-to-miss toggle pill:
   "🎬 Try Without Login: Replay Dec 25, 5:30 AM Dense Fog" (toggles between Live Mode and Replay Mode instantly with a badge showing which mode is active).
2. Dynamic Background Theme: Smoothly shift the full-page gradient based on the current fog decision:
   - RED: Deep misty charcoal-crimson glow
   - AMBER: Warm foggy amber-slate glow
   - GREEN: Crisp winter morning sky-emerald glow
3. City Search Bar + "Use My Location" GPS button + quick North India city chips.
4. Hero Decision Card (ONE unmistakable verdict):
   - Huge bold verdict badge ("SEVERE FOG — DELAY TRAVEL" / "WAIT UNTIL 9:30 AM" / "CLEAR — SAFE TO GO")
   - 3 clean metric tiles: Visibility (in meters/km), Temp vs Dew Point spread (explaining why fog forms), and Wind Speed.
   - Trust footer: "Source: Open-Meteo Live • Updated [exact time] • Zero AI-invented numbers".
5. Horizontal scrollable 12-Hour Fog Clearance Timeline showing hour, visibility bar, and color-coded safe dot so users immediately spot when fog lifts.
6. Keep spacing thumb-friendly for 390px mobile screens AND crisp centered max-w-2xl on desktop.
(👉 After Prompt 2 works locally: push to GitHub and deploy to AWS Amplify immediately!)
PROMPT 3 (Day 2 Morning) — AWS Lambda Backend (Strands Agent / Bedrock + DynamoDB)
Text
Create a `backend/` folder containing `lambda_function.py` and `requirements.txt` for Python 3.12 deployed as an AWS Lambda with a Function URL (CORS enabled for all origins).

Implement 3 routes inside `lambda_function.py`:
1. `POST /ask`:
   - Accepts `{ "question": str, "language": "hinglish" | "english", "weatherContext": dict }`.
   - Uses AWS Strands Agents SDK (`strands-agents`) powered by Amazon Bedrock Nova Lite (`apac.amazon.nova-lite-v1:0` with automatic fallback to `boto3` bedrock-runtime `converse` API if needed).
   - System prompt rule: "You are KohraCheck, a calm Indian winter travel safety buddy. Answer in 2-3 short, reassuring sentences in warm Hinglish (or English if requested). STRICT RULE: Only cite numbers present in weatherContext. Never invent temperatures, train times, or visibility."
2. `POST /card`:
   - Accepts `{ "travelerName": str, "route": str, "status": str, "visibility": int, "clearanceTime": str, "city": str }`.
   - Generates a 6-character alphanumeric `cardId`, stores it in DynamoDB table `KohraSafeCards` (from env var `TABLE_NAME`) with `createdAt` timestamp and `ttl` set to 24 hours from now. Returns `{ "cardId": "..." }`.
3. `GET /card/{cardId}`:
   - Reads the item from DynamoDB and returns it cleanly (404 if expired/not found).

Also write a short `backend/DEPLOY_AWS.md` with exact step-by-step AWS Console clicks to:
- Create the DynamoDB table `KohraSafeCards`
- Create the Lambda Function URL + CORS
- Attach minimal IAM permissions (`bedrock:InvokeModel` and `dynamodb:GetItem/PutItem`).
PROMPT 4 (Day 2 Afternoon) — Hinglish Voice Assistant + Parent Safe-Card Integration
Text
Connect the frontend to my AWS Lambda Function URL via `import.meta.env.VITE_API_URL` (with a clean client-side fallback explanation if the backend URL isn't configured yet so the UI never crashes).

Add two killer interactive features:
1. Hinglish Voice Drawer ("🎙️ Ask KohraCheck in Hindi/English"):
   - Uses browser-native Web Speech API (`SpeechRecognition` with `en-IN` / `hi-IN` toggle) + a text input fallback for browsers without mic support.
   - Include 3 one-tap starter pills so judges can test without even typing/speaking:
     • "Kya abhi highway pe drive karna safe hai?"
     • "Fog kab tak clear hoga?"
     • "Mummy ko kya message bheju?"
   - Sends the question + current live `weatherContext` to `POST /ask`, displays the grounded reply with a "🔊 Read Aloud" button (Web Speech Synthesis), and highlights the exact live metrics used.
2. "🛡️ Create 'Mom, I'm Safe' Live Card" Modal & Route (`/card/:cardId`):
   - Lets the user enter their name, route (e.g., "Delhi → Kanpur"), and tap 1 button ("Waiting for Fog to Lift" / "On the Way Safely" / "Reached Safely").
   - Saves to AWS DynamoDB via `POST /card` and shows a copyable link + 1-tap "Share on WhatsApp" button.
   - Add client-side routing (`react-router-dom` or hash routing so AWS Amplify handles deep links cleanly) for `/card/:cardId` that renders a super clean, comforting, zero-login status card for parents with a "Refresh Status" button.
PROMPT 5 (Day 3) — Polish, Mobile Audit & Anti-Breakage Hardening
Text
Perform a strict hackathon QA audit across the entire codebase:
1. Check mobile responsiveness at 375px width — fix any horizontal scrollbars, overflowing badges, or cramped tap targets.
2. Add smooth skeleton loaders while fetching Open-Meteo or waiting for the AWS Lambda Bedrock response.
3. Ensure AWS Amplify SPA routing works cleanly (add `public/_redirects` or Amplify rewrite rule so `/card/:id` never returns a 404 on refresh).
4. Remove any unused boilerplate files, console errors, or hardcoded secrets.
5. Generate a crisp `README.md` featuring the problem story, live demo URL placeholder, ASCII AWS architecture diagram, deterministic fog physics explanation, and local setup instructions.
6. Your Winning 2:30 Demo Video Script (Record on Day 4)
Judges watch hundreds of videos—hook them in the first 10 seconds!
0:00 – 0:20 (The Hook): "It is 5:30 AM on December 25th in North India. Visibility just dropped to 45 meters. Thousands of college students heading home for winter break stare into the fog asking one question: Do I leave now, or wait? Most weather apps just dump numbers. I built KohraCheck on AWS to give one calm, trustworthy answer."
0:20 – 0:55 (Live Demo — Zero Login!): Show your live AWS Amplify URL (not localhost!). Show live Delhi/your city weather first, then click "Try Without Login: Replay Dec 25 Dense Fog"—watch the entire UI shift to crimson-fog mode, show 45m visibility, and display "WAIT UNTIL 9:30 AM" on the 12-hour clearance timeline. Point out: "Zero AI-invented numbers—pure Open-Meteo physics."
0:55 – 1:35 (Hinglish Voice + AWS Strands/Bedrock): Tap the mic (or starter pill), ask "Kya abhi highway pe nikalna safe hai?", let AWS Lambda + Bedrock reply in calm Hinglish grounded strictly in the live data, and hit Read Aloud.
1:35 – 2:05 ("Mom, I'm Safe" Card via DynamoDB): Click "Create Parent Safe-Card", generate the link, open it in a mobile-sized browser window showing zero-login live reassurance for parents.
2:05 – 2:30 (Architecture & Close): Flash your clean AWS Architecture Diagram (Amplify + Lambda + Bedrock/Strands + DynamoDB), share one real engineering challenge you solved (e.g., CORS / SPA deep-link routing on Amplify / grounding the LLM so it never hallucinates numbers), and end with the live URL.
Your Immediate Checklist Right Now (Dec 14)
Verify SheerID on AWS Builder Center (do this before closing this tab!).
Create your AWS Free Tier account and confirm you can open the AWS Console (ap-south-1 Mumbai).
Wait for Dec 17 to create the repo, drop in SPEC.md, and fire Prompt 1.