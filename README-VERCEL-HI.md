# Vercel पर Deploy कैसे करें

## 1. API key सुरक्षित करें
- पुरानी API key को revoke/rotate करें, क्योंकि वह पहले source files में hard-code थी।
- नई key को केवल Vercel के Environment Variables में रखें।
- Variable name: `VOICE_SPEAK_API_KEY`
- Value: अपनी नई API key
- `VITE_` से शुरू होने वाला नाम इस्तेमाल न करें; वह browser bundle में expose हो सकता है।

## 2. GitHub पर project upload करें
1. GitHub पर नया private repository बनाएं।
2. इस ZIP को extract करके उसकी सभी project files repository में upload करें।
3. `.env` file upload न करें। यह package में शामिल नहीं है और `.gitignore` में सुरक्षित है।

## 3. Vercel पर deploy करें
1. https://vercel.com पर login करें।
2. **Add New → Project** चुनें और अपना GitHub repository Import करें।
3. Framework Preset: **Vite** रखें।
4. Build Command: `npm run build`
5. Output Directory: `dist`
6. Project Settings → Environment Variables में `VOICE_SPEAK_API_KEY` जोड़ें।
7. Production, Preview और Development में जहाँ जरूरत हो वहाँ variable enable करें।
8. **Deploy** दबाएं।

## 4. Deploy के बाद जाँचें
- Website URL खोलें।
- `https://YOUR-DOMAIN/api/health` खोलकर `status: online` देखें।
- Voice generation test करें। API usage/billing और model access Google AI Studio/API project पर निर्भर करेंगे।

## Notes
- API request server-side Vercel Function से जाती है; API key frontend bundle में नहीं रखी गई है।
- Local development में `.env.example` की copy `.env` नाम से बनाएं और अपनी नई key भरें।
- इस package का build इस environment में verify नहीं हो सका क्योंकि npm dependency installation पूरा नहीं हुआ। Vercel deployment logs में build errors दिखें तो उन्हें ठीक करना होगा।
