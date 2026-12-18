JARVIS — S25 Ultra PWA starter

WHAT'S INCLUDED
- Mobile-first dark blue JARVIS interface
- Browser voice recognition (where supported) and spoken replies
- AI chat endpoint using the OpenAI Responses API
- Local task list stored in the browser
- Installable PWA manifest and service worker

DEPLOY (simple route: Vercel + GitHub)
1. Create a GitHub account if you do not already have one.
2. Create a new empty repository named jarvis.
3. Upload all files and folders from this ZIP to that repository (keep api/chat.js in an api folder).
4. Sign in to Vercel using GitHub and choose Add New > Project.
5. Import the jarvis repository and deploy. Vercel should detect the project automatically.
6. In Vercel Project Settings > Environment Variables, add:
   OPENAI_API_KEY = your secret API key
   OPENAI_MODEL = gpt-5.5 (optional; can be changed to a model available to your API project)
7. Redeploy after adding environment variables.
8. Open the deployed HTTPS URL in Chrome on your S25 Ultra, allow microphone access, then Chrome menu > Install app / Add to Home screen.

API KEY SAFETY
- Create your API key from the OpenAI developer platform.
- Never paste the key into index.html, GitHub, or this chat.
- Only store it as the server-side OPENAI_API_KEY environment variable in Vercel.
- API usage is billed separately from ChatGPT and may require API billing/credits.

VOICE LIMITATIONS
- Speech input relies on browser SpeechRecognition support; Chrome on Android is the first browser to try.
- Speech output uses the browser's built-in speech synthesis.
- A PWA cannot reliably listen for a wake phrase while closed or bypass Android background microphone restrictions.

CURRENT LIMITATIONS
- Task list is saved locally on this device only.
- Google Calendar and Todoist are not wired into this standalone app yet.
- No push notifications or always-on wake word yet.
