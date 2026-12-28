# ChatBot
InfoMed AI – Your Trusted Health Ally

Reimagining Healthcare in the Age of Information
DATAQUEST 2.0 | Team 79

🚨 The Problem: A Crisis of Trust in Health Information
80% of adults seek health answers online, but face an “infodemic” of misinformation.
During outbreaks, 87% of public health content online can be false.
This leads to delayed treatment, poor choices, panic, and healthcare system overload.

💡 Our Solution: InfoMed AI
InfoMed AI is an AI-powered health ally built to deliver accurate, verified, and accessible guidance 24/7.

We cut through misinformation by being:
✅ Trusted – Data sourced only from WHO, CDC, and other verified health authorities.
✅ Interactive – Simple, conversational interface for clear answers.
✅ Intelligent – Knowledge graph maps symptoms, conditions, and safe next steps.
✅ Optimized – Continuous monitoring ensures peak accuracy and relevance.

🛠️ How It Works
Verified Data Ingestion – Exclusively from global health authorities.
Intelligent Knowledge Graph – Maps medical insights into actionable guidance.
Conversational Interface – Accessible, user-friendly Q&A chatbot.
Continuous Optimization – Model updates to maintain reliability.

🏆 Competitive Advantage
❌ General AI tools: powerful but not specialized, prone to misinformation.
❌ Basic health bots: reactive, scripted, lack depth.
✅ InfoMed AI: specialized, clinically vetted, proactive, and integrated with local health systems.
📍 Roadmap

Phase 1 – Expanding Community Reach
🌐 Multilingual support
📢 Proactive outbreak alerts
🏥 Local health directory

Phase 2 – Deepening Patient Integration
📚 Personalized health education
🗓️ Appointment scheduling & prescription automation

Our progress over time:- 1) https://g.co/gemini/share/8cd6ec446cd2
                         2) file:///C:/Users/viran/AppData/Local/Microsoft/Windows/INetCache/IE/2Q0HPWOW/index9[1].html
                         3) https://health-ai-assistant-592ea1ef.base44.app 

Our final AI ChatBot can be viewed here: https://health-ai-assistant-copy-d1c956c4.base44.app

📊 Projected Impact
70% – Increase in public health literacy & confidence.
50% – Reduction in spread of harmful misinformation.
30% – Improved efficiency in healthcare systems.

👥 Team Info
Viransh Jain (25BCE1371)
Aniket Phadke (25BCE1352)
Pranit Nitin Bhosale (25BCE1236)
Prasham Girish Hodlur (25BCE1515)
Udit Kumar Sahoo (25BCE1376)

🚀 Summary
“The future of healthcare is intelligent, accessible, and built on trust.
InfoMed AI is leading the way.”



# Secure local chatbot setup

This is an educational prototype, not a verified clinical or emergency service.
The original browser UI calls a same-origin Node.js backend. No Gemini credential
is embedded or requested in the browser. No npm dependencies are needed.

1. Install Node.js 22 or newer.
2. Run npm test (offline, with a mocked provider).
3. Copy .env.example to .env (ignored by Git).
4. Only after Google authorizes access and revokes the leaked credential, configure
   an approved restricted GEMINI_API_KEY, a currently supported GEMINI_MODEL,
   and a unique random CHAT_PASSWORD of at least 24 characters. Never reuse the
   leaked key or use a replacement project to circumvent a suspension.
5. Run npm start. Open http://127.0.0.1:3000 and authenticate as chat using the
   configured password. Without a key the interface is available but AI chat
   reports that it is not configured.

Do not enter personal identifying or sensitive health information. Chat text is
sent to Google when enabled; the local server does not store or log chat text.

## Deployment and limitations

The service binds to loopback only. For remote use, put it behind an HTTPS
reverse proxy with additional authentication/access controls, preserve Host,
set PUBLIC_ORIGIN to its exact HTTPS origin, disable proxy logging of sensitive
headers/bodies, and enforce provider quotas and billing limits. Do not expose
an unauthenticated public proxy. The built-in shared password is for a private
demo, not multi-user production. In-memory global quotas (10 requests/minute,
100/day, 2 concurrent) reset on restart and are not distributed; use durable
rate limiting and a proper identity provider for production. Static GitHub Pages
cannot run the backend; chat is intentionally unavailable on static-only hosting.
The external Tailwind script and remote font links were removed; local utility
styles approximate the original layout. Doctor lookup is general guidance, not a
live directory. AI responses are not independently clinically validated.

## Incident remediation

Remove the credential from current source, disable existing insecure deployments,
request Google revoke it if access is blocked, and check authorized usage and
billing. Old commits and clones still contain the exposed key; this change does
not revoke it, rewrite history, or resolve the provider/secret scanning alert.
Keep the alert open until revocation is verified. Enable GitHub secret scanning
and push protection where available. CI checks tracked text for recognizable
Google keys, private-key markers and common secret files; it does not replace
provider scanning, binary inspection or a full history audit.
