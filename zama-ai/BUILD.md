# Zama AI - single page free chat (keyless)

Build: zama-ai-1.0.0 (27 Dec 2026)
Files: index.html (single file, ~20 KB), manifest.webmanifest, icon.svg
Target: https://mohammadzama111.github.io/zama-ai/  (repo mohammadzama111/mohammadzama111.github.io, folder /zama-ai/)

## Kya hai
- Chat: free model, bina login, bina API key. Endpoint: https://text.pollinations.ai/openai (model openai-fast).
- Classic Mode: ek prompt, teen jawab (chhota / sikhane wala / step-by-step), har card par time aur "Best" vote.
- Image: https://image.pollinations.ai/prompt/... (768x768), download button.
- Settings: theme dark/light, chat clear, copy button, sab localStorage me. Koi login, koi tracking.

## Jo asli test se pata chala (27 Dec 2026)
1. Text endpoint keyless chalta hai. Jawab 0.6-5.3 s me aata hai, Roman Hindi me.
2. Do request ek saath bhejne par server 503 deta hai. Fix: request queue + 6 s gap + retry (5/12/25 s). Iske baad Classic Mode ke teeno jawab aa gaye (~50 s me).
3. Free tier par sirf EK model hai (openai-fast). Isliye Classic Mode me teen alag companies nahi - ek hi model teen instruction styles me. Page par yahi likha hai.
4. Image endpoint ab 402 Payment Required deta hai (free image quota tight, `retry-after` header ke saath). App placeholder image nahi dikhata - saaf likhta hai "free image quota khatam - N second baad dobara" aur "Dobara" button deta hai. Jo pehli image bani thi wo free allowance se bani.
5. Load: 360x800 mobile viewport par render 15-25 ms, 67-70 DOM nodes, koi framework nahi, koi external JS/CSS nahi.

## Deploy
Static files, koi build step nahi. mohammadzama111.github.io repo me /zama-ai/ folder me index.html + manifest + icon daal do, bas.
