# AI-Powered-Voice-First-Travel-Assistant
An AI-powered, voice-first travel assistant for India that simplifies ride booking through spoken conversations in Indian languages. Features include voice-based location detection, ride selection, fare comparison, driver connection, OTP verification, and journey tracking.
{
  "name": "react-example",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "tsx server.ts",
    "build": "vite build",
    "start": "node server.ts",
    "preview": "vite preview",
    "clean": "rm -rf dist server.js",
    "lint": "tsc --noEmit"
  },
  "dependencies": {
    "@google/genai": "^2.4.0",
    "@tailwindcss/vite": "^4.3.3",
    "@types/leaflet": "^1.9.23",
    "@vitejs/plugin-react": "^6.1.1",
    "dotenv": "^17.2.3",
    "express": "^4.21.2",
    "leaflet": "^1.9.4",
    "lucide-react": "^0.546.0",
    "motion": "^12.23.24",
    "react": "^19.0.1",
    "react-dom": "^19.0.1",
    "vite": "^8.3.0"
  },
  "devDependencies": {
    "@types/node": "^22.14.0",
    "@types/react": "^19.3.0",
    "@types/react-dom": "^19.3.0",
    "autoprefixer": "^10.4.21",
    "esbuild": "^0.25.0",
    "tailwindcss": "^4.3.3",
    "tsx": "^4.21.0",
    "typescript": "^7.0.2",
    "@types/express": "^4.17.21"
  }
}
{
  "compilerOptions": {
    "target": "ES2022",
    "experimentalDecorators": true,
    "useDefineForClassFields": false,
    "module": "ESNext",
    "types": ["vite/client"],
    "lib": [
      "ES2022",
      "DOM",
      "DOM.Iterable"
    ],
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "isolatedModules": true,
    "moduleDetection": "force",
    "allowJs": true,
    "jsx": "react-jsx",
    "paths": {
      "@/*": [
        "./*"
      ]
    },
    "allowImportingTsExtensions": true,
    "noEmit": true
  },
  "exclude": ["dist"]
}
import tailwindcss from '@tailwindcss/vite';
import react from '@vitejs/plugin-react';
import fs from 'fs';
import path from 'path';
import {defineConfig} from 'vite';

export default defineConfig(() => {
  return {
    plugins: [
      react(),
      tailwindcss(),
      // Copies src/assets into dist/ so root-relative URLs like
      // "/src/assets/images/..." (e.g. generate_image output) still resolve
      // in production builds. Do not remove.
      {
        name: 'copy-unbundled-src-assets',
        apply: 'build',
        closeBundle(error?: Error): void {
          if (error) {
            return;
          }
          const distDir = path.resolve(__dirname, 'dist');
          const srcAssets = path.resolve(__dirname, 'src/assets');
          const distAssets = path.resolve(distDir, 'src/assets');
          if (fs.existsSync(distDir) && fs.existsSync(srcAssets)) {
            fs.cpSync(srcAssets, distAssets, {recursive: true, force: true});
          }
        },
      },
    ],
    resolve: {
      alias: {
        '@': path.resolve(__dirname, '.'),
      },
    },
    server: {
      // HMR is disabled in AI Studio via DISABLE_HMR env var.
      // Do not modify—file watching is disabled to prevent flickering during agent edits.
      hmr: process.env.DISABLE_HMR !== 'true',
      // Disable file watching when DISABLE_HMR is true to save CPU during agent edits.
      watch: process.env.DISABLE_HMR === 'true' ? null : {},
    },
  };
});
{
  "name": "Awaaz Yatra",
  "description": "Voice-first multimodal travel assistant supporting 23 Indian languages with real geocoding, simulated demo fares, driver matching, and OTP verification.",
  "requestFramePermissions": ["microphone", "geolocation"],
  "majorCapabilities": ["MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API"]
}
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Awaaz Yatra — Voice-First Travel Assistant</title>
    <meta name="description" content="Voice-first multimodal travel assistant supporting 23 Indian languages with real geocoding, simulated demo fares, driver matching, and OTP verification." />
    <meta property="og:title" content="Awaaz Yatra — Voice-First Travel Assistant" />
    <meta property="og:description" content="Voice-first multimodal travel assistant supporting 23 Indian languages with real geocoding, simulated demo fares, driver matching, and OTP verification." />
    <meta property="og:type" content="website" />
    <meta name="twitter:card" content="summary_large_image" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,400..700;1,9..40,400..700&family=JetBrains+Mono:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet" />
  </head>
  <body class="bg-slate-50 text-slate-900 antialiased selection:bg-blue-100 selection:text-blue-900">
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
import crypto from "node:crypto";
import path from "node:path";
import { fileURLToPath } from "node:url";
import express from "express";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

type VehicleType = "bike" | "auto" | "car" | "bus";

interface LangConfig {
  name: string;
  native: string;
  speech: string | null;
}

interface TripRecord {
  otp: string;
  tries: number;
  verified: boolean;
  fare: number;
  vehicle: VehicleType;
  driver: { name: string; reg: string; vehicle: VehicleType };
  shared: { lat: number; lon: number } | null;
  created: number;
}

const LANGS: Record<string, LangConfig> = {
  kn: { name: "Kannada", native: "ಕನ್ನಡ", speech: "kn-IN" },
  ta: { name: "Tamil", native: "தமிழ்", speech: "ta-IN" },
  te: { name: "Telugu", native: "తెలుగు", speech: "te-IN" },
  ml: { name: "Malayalam", native: "മലയാളം", speech: "ml-IN" },
  hi: { name: "Hindi", native: "हिन्दी", speech: "hi-IN" },
  ur: { name: "Urdu", native: "اردو", speech: "ur-IN" },
  bn: { name: "Bengali", native: "বাংলা", speech: "bn-IN" },
  mr: { name: "Marathi", native: "मराठी", speech: "mr-IN" },
  gu: { name: "Gujarati", native: "ગુજરાતી", speech: "gu-IN" },
  pa: { name: "Punjabi", native: "ਪੰਜਾਬੀ", speech: "pa-guru-IN" },
  or: { name: "Odia", native: "ଓଡ଼ିଆ", speech: null },
  as: { name: "Assamese", native: "অসমীয়া", speech: null },
  sa: { name: "Sanskrit", native: "संस्कृतम्", speech: null },
  ks: { name: "Kashmiri", native: "کٲشُر", speech: null },
  kok: { name: "Konkani", native: "कोंकणी", speech: null },
  mni: { name: "Manipuri", native: "মৈতৈলোন্", speech: null },
  ne: { name: "Nepali", native: "नेपाली", speech: "ne-NP" },
  brx: { name: "Bodo", native: "बर'", speech: null },
  doi: { name: "Dogri", native: "डोगरी", speech: null },
  mai: { name: "Maithili", native: "मैथिली", speech: null },
  sat: { name: "Santali", native: "ᱥᱟᱱᱛᱟᱲᱤ", speech: null },
  sd: { name: "Sindhi", native: "سنڌي", speech: null },
  en: { name: "English", native: "English", speech: "en-IN" },
};

const STR: Record<string, Record<string, string>> = {
  en: {
    choose_lang: "Namaste! Welcome to Awaaz Yatra. Please choose your language to begin.",
    hello: "Namaste! I am your travel assistant.",
    ask_booking_for:
      "Are you booking this ride for yourself or for someone else? Option 1: For me. Option 2: For someone else.",
    opt_for_me: "Option 1: For me",
    opt_someone_else: "Option 2: For someone else",
    gps_turning_on: "Turning on live GPS to detect your current location.",
    ask_someone_route:
      "Where are they starting from, and where should they go? Say the boarding and dropping point.",
    ask_loc: "Where are you now, and where should you go?",
    ask_from: "Where are you now? Say your current location, building, or tap GPS.",
    ask_dest: "Where should you go? Say any building, landmark, or spot.",
    confirm_loc:
      "Boarding point: {a}. Dropping point: {b}. Distance is {km} kilometers. Option 1: confirm and go. Option 2: cancel or change.",
    ask_vehicle:
      "Choose your mode of drive. Option 1: Bike. Option 2: Car. Option 3: Auto. Option 4: Bus.",
    fare_summary:
      "From {a} to {b}, the distance is {km} kilometers. For this {veh} drive, the fare is {fare} rupees.",
    opt: "Option {n}: {name}, {fare} rupees, arriving in {m} minutes.",
    ask_opt: "Say Option 1, 2, or 3 to select.",
    ask_book: "Book {name} for {fare} rupees? Option 1: confirm. Option 2: cancel.",
    driver:
      "Sample driver {d} is assigned, vehicle number {r}. May I share your pickup location with the driver? Option 1: yes. Option 2: no.",
    verify:
      "Please check the driver's name and vehicle number. Option 1: they match, show my OTP. Option 2: cancel.",
    otp: "Your OTP is {o}. Tell it to the driver only after you board.",
    driver_otp:
      "Driver, please say the four digit OTP now, or type it on the driver screen.",
    otp_wrong: "That OTP is wrong. Please try again.",
    started: "OTP verified. Your journey has started.",
    update: "{p} percent of the journey is complete.",
    arrived:
      "You have reached your destination. Your total fare is ₹{f}. Please pay this amount to the driver in cash.",
    done_prompt: "Say done to complete your journey.",
    thanks: "Thank you. Journey complete. Safe travels.",
    sos: "Calling the emergency number 112.",
    calling: "Calling the driver on the demo number.",
    repeat: "Sorry, I did not understand. Please say it again.",
    help: "Say a number or a name. You can also say repeat, emergency, call driver, start over, or change language.",
    lang_set: "Language changed.",
  },
  hi: {
    choose_lang: "नमस्ते! आवाज़ यात्रा में आपका स्वागत है। कृपया अपनी भाषा चुनें।",
    hello: "नमस्ते! मैं आपका यात्रा सहायक हूँ।",
    ask_booking_for:
      "क्या आप यह सवारी अपने लिए बुक कर रहे हैं या किसी और के लिए? विकल्प 1: मेरे लिए। विकल्प 2: किसी और के लिए।",
    opt_for_me: "विकल्प 1: मेरे लिए",
    opt_someone_else: "विकल्प 2: किसी और के लिए",
    gps_turning_on: "आपकी वर्तमान लोकेशन पाने के लिए लाइव GPS चालू कर रहे हैं।",
    ask_someone_route:
      "उन्हें कहाँ से कहाँ जाना है? कृपया पिकअप और गंतव्य बताइए।",
    ask_loc: "आप अभी कहाँ हैं, और कहाँ जाना चाहते हैं?",
    ask_from: "आप अभी कहाँ हैं? अपनी जगह, इमारत या मकान नंबर बोलें, या GPS दबाएँ।",
    ask_dest: "आपको कहाँ जाना है? भारत में किसी भी इमारत, स्थान या जगह का नाम बोलें।",
    confirm_loc:
      "बोर्डिंग पॉइंट: {a}। ड्रॉपिंग पॉइंट: {b}। दूरी {km} किलोमीटर है। विकल्प 1: पुष्टि करें और आगे बढ़ें। विकल्प 2: रद्द करें या बदलें।",
    ask_vehicle:
      "सवारी का साधन चुनिए। विकल्प 1: बाइक। विकल्प 2: कार। विकल्प 3: ऑटो। विकल्प 4: बस।",
    fare_summary:
      "{a} से {b} तक की दूरी {km} किलोमीटर है। इस {veh} सवारी के लिए किराया {fare} रुपये होगा।",
    opt: "विकल्प {n}: {name}, {fare} रुपये, {m} मिनट में पहुँचेगा।",
    ask_opt: "विकल्प 1, 2 या 3 बोलिए।",
    ask_book: "{name} {fare} रुपये में बुक करें? विकल्प 1: पुष्टि। विकल्प 2: रद्द।",
    driver:
      "नमूना ड्राइवर {d} मिला है, गाड़ी नंबर {r}। क्या मैं आपकी पिकअप लोकेशन ड्राइवर को भेजूँ? विकल्प 1: हाँ। विकल्प 2: नहीं।",
    verify:
      "कृपया ड्राइवर का नाम और गाड़ी नंबर जाँचिए। विकल्प 1: सही है, मेरा OTP दिखाइए। विकल्प 2: रद्द।",
    otp: "आपका OTP {o} है। गाड़ी में बैठने के बाद ही ड्राइवर को बताइए।",
    driver_otp:
      "ड्राइवर, कृपया चार अंकों का OTP अभी बोलिए, या ड्राइवर स्क्रीन पर लिखिए।",
    otp_wrong: "OTP गलत है। कृपया फिर से कोशिश कीजिए।",
    started: "OTP सत्यापित। आपकी यात्रा शुरू हो गई है।",
    update: "यात्रा का {p} प्रतिशत पूरा हुआ।",
    arrived:
      "आप अपनी मंज़िल पर पहुँच गए हैं। आपका कुल किराया ₹{f} है। कृपया यह राशि ड्राइवर को नकद दें।",
    done_prompt: "यात्रा पूरी करने के लिए 'हो गया' बोलिए।",
    thanks: "धन्यवाद। यात्रा पूरी हुई। आपकी यात्रा सुरक्षित रहे।",
    sos: "आपातकालीन नंबर 112 पर कॉल कर रहे हैं।",
    calling: "डेमो नंबर पर ड्राइवर को कॉल कर रहे हैं।",
    repeat: "माफ़ कीजिए, समझ नहीं आया। कृपया फिर से बोलिए।",
    help: "नंबर या नाम बोलिए। आप दोहराओ, आपातकाल, ड्राइवर को कॉल, शुरू से, या भाषा बदलो भी बोल सकते हैं।",
    lang_set: "भाषा बदल दी गई।",
  },
  kn: {
    choose_lang: "ನಮಸ್ಕಾರ! ಆವಾಜ್ ಯಾತ್ರಾಕ್ಕೆ ಸ್ವಾಗತ. ದಯವಿಟ್ಟು ನಿಮ್ಮ ಭಾಷೆಯನ್ನು ಆಯ್ಕೆಮಾಡಿ.",
    hello: "ನಮಸ್ಕಾರ! ನಾನು ನಿಮ್ಮ ಪ್ರಯಾಣ ಸಹಾಯಕ.",
    ask_booking_for:
      "ನೀವು ಈ ಸವಾರಿಯನ್ನು ನಿಮಗಾಗಿ ಬುಕ್ ಮಾಡುತ್ತಿದ್ದೀರಾ ಅಥವಾ ಬೇರೆಯವರಿಗಾಗಿ? ಆಯ್ಕೆ 1: ನನಗಾಗಿ. ಆಯ್ಕೆ 2: ಬೇರೆಯವರಿಗಾಗಿ.",
    opt_for_me: "ಆಯ್ಕೆ 1: ನನಗಾಗಿ",
    opt_someone_else: "ಆಯ್ಕೆ 2: ಬೇರೆಯವರಿಗಾಗಿ",
    gps_turning_on: "ನಿಮ್ಮ ಪ್ರಸ್ತುತ ಸ್ಥಳವನ್ನು ಪತ್ತೆಹಚ್ಚಲು ಲೈವ್ GPS ಆನ್ ಮಾಡಲಾಗುತ್ತಿದೆ.",
    ask_someone_route:
      "ಅವರು ಎಲ್ಲಿಂದ ಎಲ್ಲಿಗೆ ಹೋಗಬೇಕು? ದಯವಿಟ್ಟು ಪಿಕಪ್ ಮತ್ತು ಗಮ್ಯಸ್ಥಾನವನ್ನು ಹೇಳಿ.",
    ask_loc: "ನೀವು ಈಗ ಎಲ್ಲಿದ್ದೀರಿ, ಎಲ್ಲಿಗೆ ಹೋಗಬೇಕು?",
    ask_from: "ನೀವು ಈಗ ಎಲ್ಲಿದ್ದೀರಿ? ಕಟ್ಟಡ, ಮನೆ ಸಂಖ್ಯೆ, ಸ್ಥಳದ ಹೆಸರು ಹೇಳಿ ಅಥವಾ GPS ಒತ್ತಿ.",
    ask_dest: "ನೀವು ಎಲ್ಲಿಗೆ ಹೋಗಬೇಕು? ಭಾರತದ ಯಾವುದೇ ಕಟ್ಟಡ ಅಥವಾ ಸ್ಥಳದ ಹೆಸರು ಹೇಳಿ.",
    confirm_loc:
      "ಬೋರ್ಡಿಂಗ್: {a}. ಡ್ರಾಪಿಂಗ್: {b}. ದೂರ {km} ಕಿಲೋಮೀಟರ್. ಆಯ್ಕೆ 1: ದೃಢೀಕರಿಸಿ. ಆಯ್ಕೆ 2: ರದ್ದುಮಾಡಿ ಅಥವಾ ಬದಲಿಸಿ.",
    ask_vehicle:
      "ವಾಹನ ಆಯ್ಕೆ ಮಾಡಿ. ಆಯ್ಕೆ 1: ಬೈಕ್. ಆಯ್ಕೆ 2: ಕಾರ್. ಆಯ್ಕೆ 3: ಆಟೋ. ಆಯ್ಕೆ 4: ಬಸ್.",
    fare_summary:
      "{a} ನಿಂದ {b} ಗೆ ದೂರ {km} ಕಿಲೋಮೀಟರ್. ಈ {veh} ಪ್ರಯಾಣಕ್ಕೆ ದರ {fare} ರೂಪಾಯಿ.",
    opt: "ಆಯ್ಕೆ {n}: {name}, {fare} ರೂಪಾಯಿ, {m} ನಿಮಿಷದಲ್ಲಿ ಬರುತ್ತದೆ.",
    ask_opt: "ಆಯ್ಕೆ 1, 2 ಅಥವಾ 3 ಹೇಳಿ.",
    ask_book: "{name} {fare} ರೂಪಾಯಿಗೆ ಬುಕ್ ಮಾಡಬೇಕೆ? ಆಯ್ಕೆ 1: ಹೌದು. ಆಯ್ಕೆ 2: ರದ್ದು.",
    driver:
      "ಮಾದರಿ ಚಾಲಕ {d} ನಿಯೋಜಿಸಲಾಗಿದೆ, ವಾಹನ ಸಂಖ್ಯೆ {r}. ನಿಮ್ಮ ಪಿಕಪ್ ಸ್ಥಳವನ್ನು ಚಾಲಕರೊಂದಿಗೆ ಹಂಚಿಕೊಳ್ಳಲೇ? ಆಯ್ಕೆ 1: ಹೌದು. ಆಯ್ಕೆ 2: ಇಲ್ಲ.",
    verify:
      "ಚಾಲಕರ ಹೆಸರು ಮತ್ತು ವಾಹನ ಸಂಖ್ಯೆ ಪರಿಶೀಲಿಸಿ. ಆಯ್ಕೆ 1: ಸರಿಯಾಗಿದೆ, ನನ್ನ OTP ತೋರಿಸಿ. ಆಯ್ಕೆ 2: ರದ್ದು.",
    otp: "ನಿಮ್ಮ OTP {o}. ವಾಹನ ಹತ್ತಿದ ನಂತರ ಮಾತ್ರ ಚಾಲಕರಿಗೆ ಹೇಳಿ.",
    driver_otp:
      "ಚಾಲಕರೇ, ದಯವಿಟ್ಟು ನಾಲ್ಕು ಅಂಕಿಯ OTP ಈಗ ಹೇಳಿ, ಅಥವಾ ಚಾಲಕ ಪರದೆಯಲ್ಲಿ ಟೈಪ್ ಮಾಡಿ.",
    otp_wrong: "OTP ತಪ್ಪಾಗಿದೆ. ದಯವಿಟ್ಟು ಮತ್ತೆ ಪ್ರಯತ್ನಿಸಿ.",
    started: "OTP ಪರಿಶೀಲಿಸಲಾಗಿದೆ. ನಿಮ್ಮ ಪ್ರಯಾಣ ಪ್ರಾರಂಭವಾಗಿದೆ.",
    update: "ಪ್ರಯಾಣದ {p} ಶೇಕಡಾ ಪೂರ್ಣಗೊಂಡಿದೆ.",
    arrived:
      "ನೀವು ನಿಮ್ಮ ಗಮ್ಯಸ್ಥಾನ ತಲುಪಿದ್ದೀರಿ. ನಿಮ್ಮ ಒಟ್ಟು ದರ ₹{f}. ದಯವಿಟ್ಟು ಈ ಮೊತ್ತವನ್ನು ಚಾಲಕರಿಗೆ ನಗದು ರೂಪದಲ್ಲಿ ನೀಡಿ.",
    done_prompt: "ಪ್ರಯಾಣ ಮುಗಿಸಲು 'ಮುಗಿದೆ' ಎನ್ನಿ.",
    thanks: "ಧನ್ಯವಾದಗಳು. ಪ್ರಯಾಣ ಪೂರ್ಣಗೊಂಡಿದೆ. ಸುರಕ್ಷಿತ ಪ್ರಯಾಣ.",
    sos: "ತುರ್ತು ಸಂಖ್ಯೆ 112 ಗೆ ಕರೆ ಮಾಡಲಾಗುತ್ತಿದೆ.",
    calling: "ಡೆಮೊ ಸಂಖ್ಯೆಯಲ್ಲಿ ಚಾಲಕರಿಗೆ ಕರೆ ಮಾಡಲಾಗುತ್ತಿದೆ.",
    repeat: "ಕ್ಷಮಿಸಿ, ಅರ್ಥವಾಗಲಿಲ್ಲ. ದಯವಿಟ್ಟು ಮತ್ತೆ ಹೇಳಿ.",
    help: "ಸಂಖ್ಯೆ ಅಥವಾ ಹೆಸರು ಹೇಳಿ. ಮತ್ತೆ ಹೇಳು, ತುರ್ತು, ಚಾಲಕರಿಗೆ ಕರೆ, ಮೊದಲಿನಿಂದ, ಅಥವಾ ಭಾಷೆ ಬದಲಿಸಿ ಎಂದೂ ಹೇಳಬಹುದು.",
    lang_set: "ಭಾಷೆ ಬದಲಾಯಿಸಲಾಗಿದೆ.",
  },
  ta: {
    choose_lang: "வணக்கம்! ஆவாஸ் யாத்ராவிற்கு வரவேற்கிறோம். உங்கள் மொழியைத் தேர்ந்தெடுக்கவும்.",
    hello: "வணக்கம்! நான் உங்கள் பயண உதவியாளர்.",
    ask_booking_for:
      "இந்தப் பயணத்தை உங்களுக்காகப் பதிவு செய்கிறீர்களா அல்லது வேறு யாருக்காவதா? விருப்பம் 1: எனக்காக. விருப்பம் 2: மற்றவர்களுக்காக.",
    opt_for_me: "விருப்பம் 1: எனக்காக",
    opt_someone_else: "விருப்பம் 2: மற்றவர்களுக்காக",
    gps_turning_on: "உங்கள் தற்போதைய இடத்தைக் கண்டறிய நேரலை GPS இயக்கப்படுகிறது.",
    ask_someone_route:
      "அவர்கள் எங்கிருந்து எங்கே செல்ல வேண்டும்? பிக்அப் மற்றும் சேருமிடத்தைச் சொல்லுங்கள்.",
    ask_loc: "நீங்கள் இப்போது எங்கே இருக்கிறீர்கள், எங்கே செல்ல வேண்டும்?",
    ask_from: "நீங்கள் இப்போது எங்கே இருக்கிறீர்கள்? கட்டிடம், வீட்டு எண் அல்லது இடத்தைச் சொல்லுங்கள்.",
    ask_dest: "நீங்கள் எங்கே செல்ல வேண்டும்? இந்தியாவில் உள்ள எந்த இடத்தையும் சொல்லுங்கள்.",
    confirm_loc:
      "ஏறும் இடம்: {a}. இறங்கும் இடம்: {b}. தூரம் {km} கிலோமீட்டர். விருப்பம் 1: உறுதிப்படுத்து. விருப்பம் 2: ரத்து அல்லது மாற்று.",
    ask_vehicle:
      "வாகனத்தைத் தேர்ந்தெடுங்கள். விருப்பம் 1: பைக். விருப்பம் 2: கார். விருப்பம் 3: ஆட்டோ. விருப்பம் 4: பஸ்.",
    fare_summary:
      "{a} முதல் {b} வரை தூரம் {km} கிலோமீட்டர். இந்த {veh} பயணத்திற்கு கட்டணம் {fare} ரூபாய்.",
    opt: "விருப்பம் {n}: {name}, {fare} ரூபாய், {m} நிமிடத்தில் வரும்.",
    ask_opt: "விருப்பம் 1, 2 அல்லது 3 சொல்லுங்கள்.",
    ask_book: "{name} வாகனத்தை {fare} ரூபாய்க்கு பதிவு செய்யவா? விருப்பம் 1: ஆம். விருப்பம் 2: இல்லை.",
    driver:
      "மாதிரி ஓட்டுநர் {d} நியமிக்கப்பட்டுள்ளார், வாகன எண் {r}. உங்கள் பிக்அப் இடத்தை ஓட்டுநருடன் பகிரலாமா? விருப்பம் 1: ஆம். விருப்பம் 2: இல்லை.",
    verify:
      "ஓட்டுநர் பெயர் மற்றும் வாகன எண்ணைச் சரிபார்க்கவும். விருப்பம் 1: சரி, என் OTP காட்டு. விருப்பம் 2: ரத்து.",
    otp: "உங்கள் OTP {o}. வாகனத்தில் ஏறிய பிறகே ஓட்டுநரிடம் சொல்லுங்கள்.",
    driver_otp:
      "ஓட்டுநரே, நான்கு இலக்க OTP-ஐ இப்போது சொல்லுங்கள், அல்லது ஓட்டுநர் திரையில் தட்டச்சு செய்யுங்கள்.",
    otp_wrong: "OTP தவறு. மீண்டும் முயற்சிக்கவும்.",
    started: "OTP சரிபார்க்கப்பட்டது. உங்கள் பயணம் தொடங்கியது.",
    update: "பயணத்தின் {p} சதவீதம் முடிந்தது.",
    arrived:
      "நீங்கள் சேருமிடத்தை அடைந்துவிட்டீர்கள். மொத்தக் கட்டணம் ₹{f}. தயவுசெய்து இந்தத் தொகையை ஓட்டுநரிடம் ரொக்கமாகச் செலுத்துங்கள்.",
    done_prompt: "பயணத்தை முடிக்க 'முடிந்தது' என்று சொல்லுங்கள்.",
    thanks: "நன்றி. பயணம் முடிந்தது. பாதுகாப்பான பயணம்.",
    sos: "அவசர எண் 112-ஐ அழைக்கிறேன்.",
    calling: "டெமோ எண்ணில் ஓட்டுநரை அழைக்கிறேன்.",
    repeat: "மன்னிக்கவும், புரியவில்லை. மீண்டும் சொல்லுங்கள்.",
    help: "எண் அல்லது பெயரைச் சொல்லுங்கள். மீண்டும், அவசரம், ஓட்டுநரை அழை, முதலில் இருந்து, அல்லது மொழி மாற்று என்றும் சொல்லலாம்.",
    lang_set: "மொழி மாற்றப்பட்டது.",
  },
  te: {
    choose_lang: "నమస్కారం! ఆవాజ్ యాత్రకు స్వాగతం. దయచేసి మీ భాషను ఎంచుకోండి.",
    hello: "నమస్కారం! నేను మీ ప్రయాణ సహాయకుడిని.",
    ask_booking_for:
      "మీరు ఈ ప్రయాణాన్ని మీ కోసం బుక్ చేస్తున్నారా లేదా వేరే వారి కోసమా? ఎంపిక 1: నా కోసం. ఎంపిక 2: వేరే వారి కోసం.",
    opt_for_me: "ఎంపిక 1: నా కోసం",
    opt_someone_else: "ఎంపిక 2: వేరే వారి కోసం",
    gps_turning_on: "మీ ప్రస్తుత లొకేషన్‌ను గుర్తించడానికి లైవ్ GPS ఆన్ చేస్తున్నాము.",
    ask_someone_route:
      "వారు ఎక్కడ నుండి ఎక్కడికి వెళ్లాలి? దయచేసి పికప్ మరియు గమ్యం చెప్పండి.",
    ask_loc: "మీరు ఇప్పుడు ఎక్కడ ఉన్నారు, ఎక్కడికి వెళ్లాలనుకుంటున్నారు?",
    ask_from: "మీరు ఇప్పుడు ఎక్కడ ఉన్నారు? భవనం, ఇంటి నంబర్ లేదా ప్రదేశం పేరు చెప్పండి.",
    ask_dest: "మీరు ఎక్కడికి వెళ్లాలనుకుంటున్నారు? భారతదేశంలోని ఏ ప్రదేశమైనా చెప్పండి.",
    confirm_loc:
      "బయలుదేరే చోటు: {a}. దిగే చోటు: {b}. దూరం {km} కిలోమీటర్లు. ఎంపిక 1: నిర్ధారించండి. ఎంపిక 2: రద్దు లేదా మార్చండి.",
    ask_vehicle:
      "వాహనాన్ని ఎంచుకోండి. ఎంపిక 1: బైక్. ఎంపిక 2: కారు. ఎంపిక 3: ఆటో. ఎంపిక 4: బస్సు.",
    fare_summary:
      "{a} నుండి {b} వరకు దూరం {km} కిలోమీటర్లు. ఈ {veh} ప్రయాణానికి ఛార్జీ {fare} రూపాయలు.",
    opt: "ఎంపిక {n}: {name}, {fare} రూపాయలు, {m} నిమిషాల్లో వస్తుంది.",
    ask_opt: "ఎంపిక 1, 2 లేదా 3 చెప్పండి.",
    ask_book: "{name} ను {fare} రూపాయలకు బుక్ చేయాలా? ఎంపిక 1: అవును. ఎంపిక 2: కాదు.",
    driver:
      "నమూనా డ్రైవర్ {d} కేటాయించబడ్డారు, వాహన నంబర్ {r}. మీ పికప్ లొకేషన్ను డ్రైవర్తో పంచుకోవచ్చా? ఎంపిక 1: అవును. ఎంపిక 2: కాదు.",
    verify:
      "డ్రైవర్ పేరు, వాహన నంబర్ సరిచూడండి. ఎంపిక 1: సరిపోయాయి, నా OTP చూపించు. ఎంపిక 2: రద్దు.",
    otp: "మీ OTP {o}. వాహనం ఎక్కిన తర్వాతే డ్రైవర్కు చెప్పండి.",
    driver_otp:
      "డ్రైవర్, దయచేసి నాలుగు అంకెల OTP ఇప్పుడు చెప్పండి, లేదా డ్రైవర్ స్క్రీన్లో టైప్ చేయండి.",
    otp_wrong: "OTP తప్పు. దయచేసి మళ్లీ ప్రయత్నించండి.",
    started: "OTP ధృవీకరించబడింది. మీ ప్రయాణం మొదలైంది.",
    update: "ప్రయాణంలో {p} శాతం పూర్తయింది.",
    arrived:
      "మీరు గమ్యస్థానానికి చేరుకున్నారు. మీ మొత్తం ఛార్జీ ₹{f}. దయచేసి ఈ మొత్తాన్ని డ్రైవర్కు నగదుగా చెల్లించండి.",
    done_prompt: "ప్రయాణం ముగించడానికి 'అయింది' అనండి.",
    thanks: "ధన్యవాదాలు. ప్రయాణం పూర్తైంది. సురక్షితంగా వెళ్లండి.",
    sos: "అత్యవసర నంబర్ 112 కు కాల్ చేస్తున్నాను.",
    calling: "డెమో నంబర్లో డ్రైవర్కు కాల్ చేస్తున్నాను.",
    repeat: "క్షమించండి, అర్థం కాలేదు. దయచేసి మళ్లీ చెప్పండి.",
    help: "సంఖ్య లేదా పేరు చెప్పండి. మళ్లీ, అత్యవసరం, డ్రైవర్కు కాల్, మొదటి నుండి, లేదా భాష మార్చు అని కూడా చెప్పవచ్చు.",
    lang_set: "భాష మార్చబడింది.",
  },
  ml: {
    choose_lang: "നമസ്കാരം! ആവാസ് യാത്രയിലേക്ക് സ്വാഗതം. ദയവായി നിങ്ങളുടെ ഭാഷ തിരഞ്ഞെടുക്കുക.",
    hello: "നമസ്കാരം! ഞാൻ നിങ്ങളുടെ യാത്രാ സഹായിയാണ്.",
    ask_booking_for:
      "നിങ്ങൾ ഈ യാത്ര നിങ്ങൾക്കായി ബുക്ക് ചെയ്യുകയാണോ അതോ മറ്റൊരാൾക്കുവേണ്ടിയാണോ? ഓപ്ഷൻ 1: എനിക്കായി. ഓപ്ഷൻ 2: മറ്റൊരാൾക്കായി.",
    opt_for_me: "ഓപ്ഷൻ 1: എനിക്കായി",
    opt_someone_else: "ഓപ്ഷൻ 2: മറ്റൊരാൾക്കായി",
    gps_turning_on: "നിങ്ങളുടെ നിലവിലെ സ്ഥലം കണ്ടെത്താൻ ലൈവ് GPS ഓണാക്കുന്നു.",
    ask_someone_route:
      "അവർ എവിടെ നിന്ന് എവിടേക്കാണ് പോകേണ്ടത്? പിക്കപ്പും ലക്ഷ്യസ്ഥാനവും പറയുക.",
    ask_loc: "നിങ്ങൾ ഇപ്പോൾ എവിടെയാണ്, എവിടേക്കാണ് പോകേണ്ടത്?",
    ask_from: "നിങ്ങൾ ഇപ്പോൾ എവിടെയാണ്? കെട്ടിടം, വീട്ടുനമ്പർ അല്ലെങ്കിൽ സ്ഥലം പറയുക.",
    ask_dest: "നിങ്ങൾ എവിടേക്കാണ് പോകേണ്ടത്? ഇന്ത്യയിലെ ഏത് സ്ഥലവും പറയുക.",
    confirm_loc: "ബോർഡിംഗ്: {a}. ഡ്രോപ്പിംഗ്: {b}. ദൂരം {km} കിലോമീറ്റർ. ഓപ്ഷൻ 1: സ്ഥിരീകരിക്കുക. ഓപ്ഷൻ 2: റദ്ദാക്കുക.",
    ask_vehicle: "വാഹനം തിരഞ്ഞെടുക്കുക. ഓപ്ഷൻ 1: ബൈക്ക്. ഓപ്ഷൻ 2: കാർ. ഓപ്ഷൻ 3: ഓട്ടോ. ഓപ്ഷൻ 4: ബസ്.",
    fare_summary: "{a} മുതൽ {b} വരെ ദൂരം {km} കിലോമീറ്റർ. ഈ {veh} യാത്രയ്ക്ക് {fare} രൂപയാണ്.",
    opt: "ഓപ്ഷൻ {n}: {name}, {fare} രൂപ, {m} മിനിറ്റിൽ എത്തും.",
    ask_opt: "ഓപ്ഷൻ 1, 2 അല്ലെങ്കിൽ 3 പറയുക.",
    ask_book: "{name} {fare} രൂപയ്ക്ക് ബുക്ക് ചെയ്യണോ? ഓപ്ഷൻ 1: അതെ. ഓപ്ഷൻ 2: വേണ്ട.",
    driver: "ഡ്രൈവർ {d}, വാഹന നമ്പർ {r}. നിങ്ങളുടെ പിക്കപ്പ് ലൊക്കേഷൻ പങ്കിടട്ടെ? ഓപ്ഷൻ 1: അതെ. ഓപ്ഷൻ 2: വേണ്ട.",
    verify: "ഡ്രൈവറുടെ പേരും നമ്പറും പരിശോധിക്കുക. ഓപ്ഷൻ 1: ശരിയാണ്, OTP കാണിക്കുക. ഓപ്ഷൻ 2: റദ്ദാക്കുക.",
    otp: "നിങ്ങളുടെ OTP {o} ആണ്. വാഹനത്തിൽ കയറിയ ശേഷം മാത്രം പറയുക.",
    driver_otp: "ഡ്രൈവർ, ദയവായി നാലക്ക OTP പറയുക അല്ലെങ്കിൽ ടൈപ്പ് ചെയ്യുക.",
    otp_wrong: "OTP തെറ്റാണ്. വീണ്ടും ശ്രമിക്കുക.",
    started: "OTP സ്ഥിരീകരിച്ചു. നിങ്ങളുടെ യാത്ര ആരംഭിച്ചു.",
    update: "യാത്രയുടെ {p} ശതമാനം പൂർത്തിയായി.",
    arrived: "നിങ്ങൾ ലക്ഷ്യസ്ഥാനത്ത് എത്തി. ആകെ തുക ₹{f} ആണ്. ദയവായി പണം ഡ്രൈവർക്ക് നൽകുക.",
    done_prompt: "യാത്ര പൂർത്തിയാക്കാൻ 'പൂർത്തിയായി' എന്ന് പറയുക.",
    thanks: "നന്ദി. യാത്ര പൂർത്തിയായി. സുരക്ഷിത യാത്ര.",
    sos: "അടിയന്തര നമ്പർ 112-ലേക്ക് വിളിക്കുന്നു.",
    calling: "ഡെമോ നമ്പറിൽ ഡ്രൈവറെ വിളിക്കുന്നു.",
    repeat: "ക്ഷമിക്കണം, മനസ്സിലായില്ല. ദയവായി വീണ്ടും പറയുക.",
    help: "നമ്പറോ പേരോ പറയുക. ആവർത്തിക്കുക, അടിയന്തരം, തുടക്കം മുതൽ എന്നിവയും പറയാം.",
    lang_set: "ഭാഷ മാറ്റി.",
  },
  mr: {
    choose_lang: "नमस्कार! आवाज यात्रामध्ये स्वागत आहे. कृपया तुमची भाषा निवडा.",
    hello: "नमस्कार! मी तुमचा प्रवास सहाय्यक आहे.",
    ask_booking_for:
      "तुम्ही ही राईड स्वतःसाठी बुक करत आहात की दुसऱ्या कोणासाठी? पर्याय 1: माझ्यासाठी. पर्याय 2: दुसऱ्यासाठी.",
    opt_for_me: "पर्याय 1: माझ्यासाठी",
    opt_someone_else: "पर्याय 2: दुसऱ्यासाठी",
    gps_turning_on: "तुमचे सध्याचे ठिकाण शोधण्यासाठी लाईव्ह GPS सुरू करत आहोत.",
    ask_someone_route:
      "त्यांना कुठून कुठे जायचे आहे? कृपया पिकअप आणि गंतव्य सांगा.",
    ask_loc: "तुम्ही आत्ता कुठे आहात आणि तुम्हाला कुठे जायचे आहे?",
    ask_from: "तुम्ही आत्ता कुठे आहात? इमारत, घर क्रमांक किंवा ठिकाणाचे नाव सांगा.",
    ask_dest: "तुम्हाला कुठे जायचे आहे? भारतातील कोणत्याही ठिकाणाचे नाव सांगा.",
    confirm_loc: "पिकअप: {a}. ड्रॉप: {b}. अंतर {km} किलोमीटर आहे. पर्याय 1: निश्चित करा. पर्याय 2: रद्द करा किंवा बदला.",
    ask_vehicle: "वाहन निवडा. पर्याय 1: बाईक. पर्याय 2: कार. पर्याय 3: ऑटो. पर्याय 4: बस.",
    fare_summary: "{a} पासून {b} पर्यंत अंतर {km} किलोमीटर आहे. या {veh} प्रवासासाठी भाडे {fare} रुपये आहे.",
    opt: "पर्याय {n}: {name}, {fare} रुपये, {m} मिनिटांत येईल.",
    ask_opt: "पर्याय 1, 2 किंवा 3 सांगा.",
    ask_book: "{name} {fare} रुपयांत बुक करायचे का? पर्याय 1: हो. पर्याय 2: नाही.",
    driver: "नमुना चालक {d}, गाडी क्रमांक {r}. पिकअप लोकेशन चालकासोबत शेअर करू का? पर्याय 1: हो. पर्याय 2: नाही.",
    verify: "चालकाचे नाव आणि गाडी क्रमांक तपासा. पर्याय 1: बरोबर आहे, OTP दाखवा. पर्याय 2: रद्द.",
    otp: "तुमचा OTP {o} आहे. गाडीत बसल्यानंतरच चालकाला सांगा.",
    driver_otp: "चालक, कृपया चार अंकी OTP सांगा किंवा स्क्रीनवर टाइप करा.",
    otp_wrong: "OTP चुकीचा आहे. कृपया पुन्हा प्रयत्न करा.",
    started: "OTP तपासला. तुमचा प्रवास सुरू झाला आहे.",
    update: "प्रवासाचा {p} टक्के भाग पूर्ण झाला.",
    arrived: "तुम्ही तुमच्या गंतव्यस्थानी पोहोचला आहात. एकूण भाडे ₹{f} आहे. कृपया रोख पैसे द्या.",
    done_prompt: "प्रवास पूर्ण करण्यासाठी 'झाले' म्हणा.",
    thanks: "धन्यवाद. प्रवास पूर्ण झाला. सुरक्षित प्रवास.",
    sos: "आणीबाणी क्रमांक 112 वर कॉल करत आहोत.",
    calling: "डेमो क्रमांकावर चालकाला कॉल करत आहोत.",
    repeat: "माफ करा, समजले नाही. कृपया पुन्हा सांगा.",
    help: "क्रमांक किंवा नाव सांगा. पुन्हा, आणीबाणी, सुरुवातीपासून किंवा भाषा बदला असेही म्हणू शकता.",
    lang_set: "भाषा बदलली आहे.",
  },
  bn: {
    choose_lang: "নমস্কার! আওয়াজ যাত্রায় স্বাগতম। অনুগ্রহ করে আপনার ভাষা নির্বাচন করুন।",
    hello: "নমস্কার! আমি আপনার ভ্রমণ সহায়ক।",
    ask_booking_for:
      "আপনি কি নিজের জন্য বুক করছেন নাকি অন্য কারও জন্য? বিকল্প 1: আমার জন্য। বিকল্প 2: অন্য কারও জন্য।",
    opt_for_me: "বিকল্প 1: আমার জন্য",
    opt_someone_else: "বিকল্প 2: অন্য কারও জন্য",
    gps_turning_on: "আপনার বর্তমান অবস্থান জানতে লাইভ GPS চালু করা হচ্ছে।",
    ask_someone_route:
      "তারা কোথা থেকে কোথায় যাবেন? অনুগ্রহ করে পিকআপ এবং গন্তব্য বলুন।",
    ask_loc: "আপনি এখন কোথায় আছেন এবং কোথায় যেতে চান?",
    ask_from: "আপনি এখন কোথায় আছেন? ভবন, বাড়ির নম্বর বা জায়গার নাম বলুন।",
    ask_dest: "আপনি কোথায় যেতে চান? ভারতের যেকোনো জায়গার নাম বলুন।",
    confirm_loc: "বোর্ডিং: {a}। ড্রপিং: {b}। দূরত্ব {km} কিলোমিটার। বিকল্প 1: নিশ্চিত করুন। বিকল্প 2: বাতিল বা পরিবর্তন করুন।",
    ask_vehicle: "গাড়ি বেছে নিন। বিকল্প 1: বাইক। বিকল্প 2: কার। বিকল্প 3: অটো। বিকল্প 4: বাস।",
    fare_summary: "{a} থেকে {b} পর্যন্ত দূরত্ব {km} কিলোমিটার। এই {veh} যাত্রার ভাড়া {fare} টাকা।",
    opt: "বিকল্প {n}: {name}, {fare} টাকা, {m} মিনিটে পৌঁছাবে।",
    ask_opt: "বিকল্প 1, 2 বা 3 বলুন।",
    ask_book: "{name} {fare} টাকায় বুক করবেন? বিকল্প 1: হ্যাঁ। বিকল্প 2: না।",
    driver: "নমুনা চালক {d}, গাড়ি নম্বর {r}। চালকের সাথে পিকআপ লোকেশন শেয়ার করব? বিকল্প 1: হ্যাঁ। বিকল্প 2: না।",
    verify: "চালকের নাম ও গাড়ির নম্বর মিলিয়ে নিন। বিকল্প 1: ঠিক আছে, OTP দেখান। বিকল্প 2: বাতিল।",
    otp: "আপনার OTP হলো {o}। গাড়িতে ওঠার পরেই চালককে বলুন।",
    driver_otp: "চালক, অনুগ্রহ করে চার সংখ্যার OTP বলুন বা স্ক্রিনে লিখুন।",
    otp_wrong: "OTP ভুল হয়েছে। আবার চেষ্টা করুন।",
    started: "OTP যাচাই সম্পন্ন। আপনার যাত্রা শুরু হয়েছে।",
    update: "যাত্রার {p} শতাংশ সম্পূর্ণ হয়েছে।",
    arrived: "আপনি গন্তব্যে পৌঁছেছেন। মোট ভাড়া ₹{f}। অনুগ্রহ করে নগদে পরিশোধ করুন।",
    done_prompt: "যাত্রা শেষ করতে 'হয়েছে' বলুন।",
    thanks: "ধন্যবাদ। যাত্রা সম্পূর্ণ হয়েছে। নিরাপদ ভ্রমণ।",
    sos: "জরুরি নম্বর 112-এ কল করা হচ্ছে।",
    calling: "ডেমো নম্বরে চালককে কল করা হচ্ছে।",
    repeat: "দুঃখিত, বুঝতে পারিনি। অনুগ্রহ করে আবার বলুন।",
    help: "নম্বর বা নাম বলুন। পুনরায়, জরুরি, শুরু থেকে বা ভাষা পরিবর্তনও বলতে পারেন।",
    lang_set: "ভাষা পরিবর্তন করা হয়েছে।",
  },
  gu: {
    choose_lang: "નમસ્તે! અવાજ યાત્રામાં આપનું સ્વાગત છે. કૃપા કરીને તમારી ભાષા પસંદ કરો.",
    hello: "નમસ્તે! હું તમારો મુસાફરી સહાયક છું.",
    ask_booking_for:
      "શું તમે આ રાઇડ તમારા માટે બુક કરી રહ્યા છો કે બીજા કોઈના માટે? વિકલ્પ 1: મારા માટે. વિકલ્પ 2: બીજા કોઈના માટે.",
    opt_for_me: "વિકલ્પ 1: મારા માટે",
    opt_someone_else: "વિકલ્પ 2: બીજા કોઈના માટે",
    gps_turning_on: "તમારું હાલનું સ્થાન શોધવા માટે લાઇવ GPS ચાલુ કરી રહ્યા છીએ.",
    ask_someone_route:
      "તેમને ક્યાંથી ક્યાં જવું છે? કૃપા કરીને પિકઅપ અને ગંતવ્ય જણાવો.",
    ask_loc: "તમે અત્યારે ક્યાં છો અને ક્યાં જવા માંગો છો?",
    ask_from: "તમે અત્યારે ક્યાં છો? બિલ્ડિંગ, ઘર નંબર અથવા સ્થળનું નામ બોલો.",
    ask_dest: "તમે ક્યાં જવા માંગો છો? ભારતના કોઈપણ સ્થળનું નામ બોલો.",
    confirm_loc: "બોર્ડિંગ: {a}. ડ્રોપિંગ: {b}. અંતર {km} કિલોમીટર છે. વિકલ્પ 1: પુષ્ટિ કરો. વિકલ્પ 2: રદ કરો.",
    ask_vehicle: "વાહન પસંદ કરો. વિકલ્પ 1: બાઇક. વિકલ્પ 2: કાર. વિકલ્પ 3: ઓટો. વિકલ્પ 4: બસ.",
    fare_summary: "{a} થી {b} સુધીનું અંતર {km} કિલોમીટર છે. આ {veh} સવારી માટે ભાડું {fare} રૂપિયા છે.",
    opt: "વિકલ્પ {n}: {name}, {fare} રૂપિયા, {m} મિનિટમાં આવશે.",
    ask_opt: "વિકલ્પ 1, 2 અથવા 3 બોલો.",
    ask_book: "{name} {fare} રૂપિયામાં બુક કરીએ? વિકલ્પ 1: હા. વિકલ્પ 2: ના.",
    driver: "નમૂના ડ્રાઇવર {d}, ગાડી નંબર {r}. પિકઅપ લોકેશન શેર કરું? વિકલ્પ 1: હા. વિકલ્પ 2: ના.",
    verify: "ડ્રાઇવરનું નામ અને નંબર તપાસો. વિકલ્પ 1: બરાબર છે, OTP બતાવો. વિકલ્પ 2: રદ.",
    otp: "તમારો OTP {o} છે. ગાડીમાં બેઠા પછી જ ડ્રાઇવરને કહેજો.",
    driver_otp: "ડ્રાઇવર, કૃપા કરીને 4 અંકનો OTP બોલો અથવા ટાઇપ કરો.",
    otp_wrong: "OTP ખોટો છે. ફરી પ્રયાસ કરો.",
    started: "OTP ચકાસાઈ ગયો. તમારી મુસાફરી શરૂ થઈ છે.",
    update: "મુસાફરીના {p} ટકા પૂર્ણ થયા.",
    arrived: "તમે ગંતવ્ય સ્થાને પહોંચી ગયા છો. કુલ ભાડું ₹{f} છે. કૃપા કરીને રોકડમાં ચૂકવો.",
    done_prompt: "મુસાફરી પૂરી કરવા 'પૂરું' બોલો.",
    thanks: "આભાર. મુસાફરી પૂરી થઈ. સુરક્ષિત મુસાફરી.",
    sos: "કટોકટી નંબર 112 પર કૉલ કરી રહ્યા છીએ.",
    calling: "ડેમો નંબર પર ડ્રાઇવરને કૉલ કરી રહ્યા છીએ.",
    repeat: "માફ કરશો, સમજાયું નહીં. ફરીથી બોલો.",
    help: "નંબર અથવા નામ બોલો. ફરીથી, કટોકટી અથવા ભાષા બદલો પણ બોલી શકો છો.",
    lang_set: "ભાષા બદલાઈ ગઈ.",
  },
  pa: {
    choose_lang: "ਸਤ ਸ੍ਰੀ ਅਕਾਲ! ਆਵਾਜ਼ ਯਾਤਰਾ ਵਿੱਚ ਤੁਹਾਡਾ ਸੁਆਗਤ ਹੈ। ਕਿਰਪਾ ਕਰਕੇ ਆਪਣੀ ਭਾਸ਼ਾ ਚੁਣੋ।",
    hello: "ਸਤ ਸ੍ਰੀ ਅਕਾਲ! ਮੈਂ ਤੁਹਾਡਾ ਯਾਤਰਾ ਸਹਾਇਕ ਹਾਂ।",
    ask_booking_for:
      "ਕੀ ਤੁਸੀਂ ਇਹ ਸਵਾਰੀ ਆਪਣੇ ਲਈ ਬੁੱਕ ਕਰ ਰਹੇ ਹੋ ਜਾਂ ਕਿਸੇ ਹੋਰ ਲਈ? ਵਿਕਲਪ 1: ਮੇਰੇ ਲਈ। ਵਿਕਲਪ 2: ਕਿਸੇ ਹੋਰ ਲਈ।",
    opt_for_me: "ਵਿਕਲਪ 1: ਮੇਰੇ ਲਈ",
    opt_someone_else: "ਵਿਕਲਪ 2: ਕਿਸੇ ਹੋਰ ਲਈ",
    gps_turning_on: "ਤੁਹਾਡੀ ਮੌਜੂਦਾ ਥਾਂ ਲੱਭਣ ਲਈ ਲਾਈਵ GPS ਚਾਲੂ ਕੀਤਾ ਜਾ ਰਿਹਾ ਹੈ।",
    ask_someone_route:
      "ਉਨ੍ਹਾਂ ਨੇ ਕਿੱਥੋਂ ਕਿੱਥੇ ਜਾਣਾ ਹੈ? ਕਿਰਪਾ ਕਰਕੇ ਪਿਕਅੱਪ ਅਤੇ ਮੰਜ਼ਿਲ ਦੱਸੋ।",
    ask_loc: "ਤੁਸੀਂ ਇਸ ਵੇਲੇ ਕਿੱਥੇ ਹੋ ਅਤੇ ਕਿੱਥੇ ਜਾਣਾ ਚਾਹੁੰਦੇ ਹੋ?",
    ask_from: "ਤੁਸੀਂ ਇਸ ਵੇਲੇ ਕਿੱਥੇ ਹੋ? ਇਮਾਰਤ, ਘਰ ਨੰਬਰ ਜਾਂ ਥਾਂ ਦਾ ਨਾਮ ਦੱਸੋ।",
    ask_dest: "ਤੁਸੀਂ ਕਿੱਥੇ ਜਾਣਾ ਚਾਹੁੰਦੇ ਹੋ? ਭਾਰਤ ਵਿੱਚ ਕਿਸੇ ਵੀ ਥਾਂ ਦਾ ਨਾਮ ਦੱਸੋ।",
    confirm_loc: "ਬੋਰਡਿੰਗ: {a}। ਡ੍ਰੌਪਿੰਗ: {b}। ਦੂਰੀ {km} ਕਿਲੋਮੀਟਰ ਹੈ। ਵਿਕਲਪ 1: ਪੁਸ਼ਟੀ ਕਰੋ। ਵਿਕਲਪ 2: ਰੱਦ ਕਰੋ।",
    ask_vehicle: "ਵਾਹਨ ਚੁਣੋ। ਵਿਕਲਪ 1: ਬਾਈਕ। ਵਿਕਲਪ 2: ਕਾਰ। ਵਿਕਲਪ 3: ਆਟੋ। ਵਿਕਲਪ 4: ਬੱਸ।",
    fare_summary: "{a} ਤੋਂ {b} ਤੱਕ ਦੂਰੀ {km} ਕਿਲੋਮੀਟਰ ਹੈ। ਇਸ {veh} ਸਫ਼ਰ ਦਾ ਕਿਰਾਇਆ {fare} ਰੁਪਏ ਹੋਵੇਗਾ।",
    opt: "ਵਿਕਲਪ {n}: {name}, {fare} ਰੁਪਏ, {m} ਮਿੰਟ ਵਿੱਚ ਆਵੇਗਾ।",
    ask_opt: "ਵਿਕਲਪ 1, 2 ਜਾਂ 3 ਬੋਲੋ।",
    ask_book: "{name} {fare} ਰੁਪਏ ਵਿੱਚ ਬੁੱਕ ਕਰੀਏ? ਵਿਕਲਪ 1: ਹਾਂ। ਵਿਕਲਪ 2: ਨਹੀਂ।",
    driver: "ਨਮੂਨਾ ਡਰਾਈਵਰ {d}, ਗੱਡੀ ਨੰਬਰ {r}। ਕੀ ਪਿਕਅੱਪ ਲੋਕੇਸ਼ਨ ਸਾਂਝੀ ਕਰਾਂ? ਵਿਕਲਪ 1: ਹਾਂ। ਵਿਕਲਪ 2: ਨਹੀਂ।",
    verify: "ਡਰਾਈਵਰ ਦਾ ਨਾਮ ਅਤੇ ਨੰਬਰ ਜਾਂਚੋ। ਵਿਕਲਪ 1: ਠੀਕ ਹੈ, OTP ਦਿਖਾਓ। ਵਿਕਲਪ 2: ਰੱਦ।",
    otp: "ਤੁਹਾਡਾ OTP {o} ਹੈ। ਗੱਡੀ ਵਿੱਚ ਬੈਠਣ ਤੋਂ ਬਾਅਦ ਹੀ ਦੱਸੋ।",
    driver_otp: "ਡਰਾਈਵਰ ਜੀ, ਕਿਰਪਾ ਕਰਕੇ 4 ਅੰਕਾਂ ਦਾ OTP ਬੋਲੋ ਜਾਂ ਟਾਈਪ ਕਰੋ।",
    otp_wrong: "OTP ਗਲਤ ਹੈ। ਦੁਬਾਰਾ ਕੋਸ਼ਿਸ਼ ਕਰੋ।",
    started: "OTP ਤਸਦੀਕ ਹੋ ਗਿਆ। ਤੁਹਾਡੀ ਯਾਤਰਾ ਸ਼ੁਰੂ ਹੋ ਗਈ ਹੈ।",
    update: "ਯਾਤਰਾ ਦਾ {p} ਫ਼ੀਸਦੀ ਹਿੱਸਾ ਪੂਰਾ ਹੋ ਗਿਆ।",
    arrived: "ਤੁਸੀਂ ਮੰਜ਼ਿਲ 'ਤੇ ਪਹੁੰਚ ਗਏ ਹੋ। ਕੁੱਲ ਕਿਰਾਇਆ ₹{f} ਹੈ। ਕਿਰਪਾ ਕਰਕੇ ਨਕਦ ਦਿਓ।",
    done_prompt: "ਯਾਤਰਾ ਪੂਰੀ ਕਰਨ ਲਈ 'ਹੋ ਗਿਆ' ਬੋਲੋ।",
    thanks: "ਧੰਨਵਾਦ। ਯਾਤਰਾ ਪੂਰੀ ਹੋਈ। ਸੁਰੱਖਿਅਤ ਸਫ਼ਰ।",
    sos: "ਐਮਰਜੈਂਸੀ ਨੰਬਰ 112 'ਤੇ ਕਾਲ ਕਰ ਰਹੇ ਹਾਂ।",
    calling: "ਡੈਮੋ ਨੰਬਰ 'ਤੇ ਡਰਾਈਵਰ ਨੂੰ ਕਾਲ ਕਰ ਰਹੇ ਹਾਂ।",
    repeat: "ਮਾਫ਼ ਕਰਨਾ, ਸਮਝ ਨਹੀਂ ਆਇਆ। ਦੁਬਾਰਾ ਬੋਲੋ।",
    help: "ਨੰਬਰ ਜਾਂ ਨਾਮ ਬੋਲੋ। ਦੁਬਾਰਾ, ਐਮਰਜੈਂਸੀ ਜਾਂ ਭਾਸ਼ਾ ਬਦਲੋ ਵੀ ਕਹਿ ਸਕਦੇ ਹੋ।",
    lang_set: "ਭਾਸ਼ਾ ਬਦਲ ਦਿੱਤੀ ਗਈ।",
  },
  ur: {
    choose_lang: "آداب! آواز یاترا میں خوش آمدید۔ براہ کرم اپنی زبان منتخب کریں۔",
    hello: "آداب! میں آپ کا سفری معاون ہوں۔",
    ask_booking_for:
      "کیا آپ یہ سواری اپنے لیے بک کر رہے ہیں یا کسی اور کے لیے؟ آپشن 1: میرے لیے۔ آپشن 2: کسی اور کے لیے۔",
    opt_for_me: "آپشن 1: میرے لیے",
    opt_someone_else: "آپشن 2: کسی اور کے لیے",
    gps_turning_on: "آپ کی موجودہ لوکیشن معلوم کرنے کے لیے لائیو GPS آن کیا جا رہا ہے۔",
    ask_someone_route:
      "انہیں کہاں سے کہاں جانا ہے؟ براہ کرم پک اپ اور منزل بتائیں۔",
    ask_loc: "آپ ابھی کہاں ہیں اور کہاں جانا چاہتے ہیں؟",
    ask_from: "آپ ابھی کہاں ہیں؟ عمارت، مکان نمبر یا جگہ کا نام بتائیں۔",
    ask_dest: "آپ کہاں جانا چاہتے ہیں؟ بھارت میں کسی بھی جگہ کا نام بتائیں۔",
    confirm_loc: "بورڈنگ: {a}۔ ڈراپنگ: {b}۔ فاصلہ {km} کلومیٹر ہے۔ آپشن 1: تصدیق کریں۔ آپشن 2: منسوخ کریں۔",
    ask_vehicle: "گاڑی منتخب کریں۔ آپشن 1: بائیک۔ آپشن 2: کار۔ آپشن 3: آٹو۔ آپشن 4: بس۔",
    fare_summary: "{a} سے {b} تک فاصلہ {km} کلومیٹر ہے۔ اس {veh} سفر کا کرایہ {fare} روپے ہوگا۔",
    opt: "آپشن {n}: {name}، {fare} روپے، {m} منٹ میں پہنچے گی۔",
    ask_opt: "آپشن 1، 2 یا 3 بولیں۔",
    ask_book: "{name} {fare} روپے میں بک کریں؟ آپشن 1: ہاں۔ آپشن 2: نہیں۔",
    driver: "نمونہ ڈرائیور {d}، گاڑی نمبر {r}۔ کیا پک اپ لوکیشن شیئر کروں؟ آپشن 1: ہاں۔ آپشن 2: نہیں۔",
    verify: "ڈرائیور کا نام اور گاڑی نمبر چیک کریں۔ آپشن 1: درست ہے، OTP دکھائیں۔ آپشن 2: منسوخ۔",
    otp: "آپ کا OTP {o} ہے۔ گاڑی میں بیٹھنے کے بعد ہی بتائیں۔",
    driver_otp: "ڈرائیور، براہ کرم 4 ہندسوں کا OTP بولیں یا ٹائپ کریں۔",
    otp_wrong: "OTP غلط ہے۔ دوبارہ کوشش کریں۔",
    started: "OTP تصدیق ہو گیا۔ آپ کا سفر شروع ہو گیا ہے۔",
    update: "سفر کا {p} فیصد مکمل ہو گیا۔",
    arrived: "آپ اپنی منزل پر پہنچ گئے ہیں۔ کل کرایہ ₹{f} ہے۔ براہ کرم نقد ادا کریں۔",
    done_prompt: "سفر مکمل کرنے کے لیے 'مکمل' بولیں۔",
    thanks: "شکریہ۔ سفر مکمل ہوا۔ محفوظ سفر۔",
    sos: "ایمرجنسی نمبر 112 پر کال کر رہے ہیں۔",
    calling: "ڈیمو نمبر پر ڈرائیور کو کال کر رہے ہیں۔",
    repeat: "معاف کیجیے، سمجھ نہیں آیا۔ دوبارہ بولیں۔",
    help: "نمبر یا نام بولیں۔ دوبارہ، ایمرجنسی یا زبان تبدیل کریں بھی کہہ سکتے ہیں۔",
    lang_set: "زبان تبدیل کر دی گئی۔",
  },
};

const RANGES: Array<[number, number, string]> = [
  [0x0c80, 0x0cff, "kn"],
  [0x0b80, 0x0bff, "ta"],
  [0x0c00, 0x0c7f, "te"],
  [0x0d00, 0x0d7f, "ml"],
  [0x0a80, 0x0aff, "gu"],
  [0x0a00, 0x0a7f, "pa"],
  [0x0b00, 0x0b7f, "or"],
  [0x0980, 0x09ff, "bn"],
  [0x1c50, 0x1c7f, "sat"],
  [0xabc0, 0xabff, "mni"],
  [0x0900, 0x097f, "dev"],
  [0x0600, 0x06ff, "arab"],
  [0x0041, 0x024f, "en"],
];

const DEV_HINTS: Record<string, string[]> = {
  mr: ["आहे", "मला", "तुम्ही", "काय", "जायचे", "आहोत"],
  ne: ["छ", "मलाई", "तपाईं", "हुन्छ", "जानु"],
  kok: ["आसा", "हांव", "म्हाका"],
  mai: ["अछि", "हमरा", "छी"],
  hi: ["है", "मैं", "में", "को", "से", "जाना", "चाहता", "चाहती"],
};

function detectScriptLanguage(text: string): string | null {
  const counts: Record<string, number> = {};
  for (const ch of text) {
    const codePoint = ch.codePointAt(0);
    if (codePoint === undefined) continue;
    const isLetter = /\p{L}/u.test(ch);
    for (const [lo, hi, code] of RANGES) {
      if (codePoint >= lo && codePoint <= hi && (isLetter || code === "arab")) {
        counts[code] = (counts[code] ?? 0) + 1;
      }
    }
  }
  const entries = Object.entries(counts);
  if (entries.length === 0) return null;

  entries.sort((a, b) => b[1] - a[1]);
  const script = entries[0][0];
  let code = script;

  if (script === "dev") {
    const hasAnyHint = Object.values(DEV_HINTS).some((hints) =>
      hints.some((h) => text.includes(h))
    );
    if (hasAnyHint) {
      let bestLang = "hi";
      let bestScore = -1;
      for (const [lang, hints] of Object.entries(DEV_HINTS)) {
        const score = hints.reduce((acc, h) => acc + (text.includes(h) ? 1 : 0), 0);
        if (score > bestScore) {
          bestScore = score;
          bestLang = lang;
        }
      }
      code = bestLang;
    } else {
      code = "hi";
    }
  } else if (script === "arab") {
    if (/[ڄڻڏڳڦ]/.test(text)) code = "sd";
    else if (/[ۆێٲ]/.test(text)) code = "ks";
    else code = "ur";
  } else if (script === "bn" && /[ৰৱ]/.test(text)) {
    code = "as";
  }

  return code;
}

function haversineRoadKm(a: number, b: number, c: number, d: number): number {
  const p = Math.PI / 180;
  const h =
    0.5 -
    Math.cos((c - a) * p) / 2 +
    (Math.cos(a * p) * Math.cos(c * p) * (1 - Math.cos((d - b) * p))) / 2;
  return 12742 * Math.asin(Math.sqrt(Math.max(0, Math.min(1, h)))) * 1.3;
}

const VEHICLE_BASE: Record<VehicleType, [number, number, number, number]> = {
  bike: [20, 8, 28, 3],
  auto: [30, 14, 22, 5],
  car: [50, 20, 25, 8],
  bus: [10, 3, 18, 12],
};

const DRIVERS: Array<[string, string]> = [
  ["Ramesh Kumar", "KA 01 AB 4821"],
  ["Suresh Naik", "KA 03 CD 1176"],
  ["Manjunath S", "KA 05 EF 9034"],
  ["Abdul Rahim", "KA 02 GH 2507"],
];

const TRIPS = new Map<string, TripRecord>();

function pruneTripsIfNeeded() {
  if (TRIPS.size <= 500) return;
  const oldest = Array.from(TRIPS.entries())
    .sort((a, b) => a[1].created - b[1].created)
    .slice(0, TRIPS.size - 400);
  for (const [id] of oldest) {
    TRIPS.delete(id);
  }
}

function isValidCoord(lat: number, lon: number): boolean {
  return (
    Number.isFinite(lat) &&
    Number.isFinite(lon) &&
    lat >= -90 &&
    lat <= 90 &&
    lon >= -180 &&
    lon <= 180
  );
}

async function createApp() {
  const app = express();
  app.disable("x-powered-by");
  app.use(express.json({ limit: "32kb" }));

  app.get("/api/config", (_req, res) => {
    res.json({ langs: LANGS, strings: STR });
  });

  app.post("/api/detect", (req, res) => {
    const rawText = req.body?.text;
    if (typeof rawText !== "string") {
      res.status(400).json({ code: null, confident: false });
      return;
    }
    const code = detectScriptLanguage(rawText.slice(0, 2000));
    res.json({ code, confident: code !== null });
  });

  app.get("/api/geocode", async (req, res) => {
    const q = typeof req.query.q === "string" ? req.query.q.trim().slice(0, 200) : "";
    if (!q) {
      res.json({ ok: false, suggestions: [] });
      return;
    }

    const nearLat = Number.parseFloat(String(req.query.nearLat ?? ""));
    const nearLon = Number.parseFloat(String(req.query.nearLon ?? ""));
    const hasNear = isValidCoord(nearLat, nearLon);

    type GeocodeSuggestion = {
      lat: number;
      lon: number;
      name: string;
      display_name: string;
      house_number: string | null;
      road: string | null;
      type: string | null;
    };

    let suggestions: GeocodeSuggestion[] = [];

    // 1. Primary: Nominatim India search (with optional GPS proximity viewbox bias)
    try {
      const url = new URL("https://nominatim.openstreetmap.org/search");
      url.searchParams.set("q", q);
      url.searchParams.set("format", "jsonv2");
      url.searchParams.set("addressdetails", "1");
      url.searchParams.set("extratags", "1");
      url.searchParams.set("limit", "5");
      url.searchParams.set("countrycodes", "in");
      if (hasNear) {
        const delta = 0.45;
        url.searchParams.set(
          "viewbox",
          `${nearLon - delta},${nearLat + delta},${nearLon + delta},${nearLat - delta}`
        );
      }

      const upstream = await fetch(url.toString(), {
        headers: { "User-Agent": "AwaazYatra-demo/1.0" },
        signal: AbortSignal.timeout(7000),
      });

      if (upstream.ok) {
        const data = (await upstream.json()) as Array<{
          lat: string;
          lon: string;
          display_name?: string;
          name?: string;
          type?: string;
          address?: Record<string, string>;
        }>;
        if (Array.isArray(data) && data.length > 0) {
          suggestions = data
            .map((item) => {
              const lat = Number.parseFloat(item.lat);
              const lon = Number.parseFloat(item.lon);
              if (!isValidCoord(lat, lon)) return null;
              const house = item.address?.house_number;
              const road = item.address?.road;
              const shortPrimary =
                item.name ||
                (house && road ? `${house} ${road}` : undefined) ||
                item.display_name?.split(",")[0]?.trim() ||
                q;
              return {
                lat,
                lon,
                name: shortPrimary,
                display_name: item.display_name || shortPrimary,
                house_number: house || null,
                road: road || null,
                type: item.type || null,
              };
            })
            .filter((x): x is GeocodeSuggestion => x !== null);
        }
      }
    } catch {
      // Continue to Photon fallback
    }

    // 2. Fallback: Photon fuzzy POI/building search restricted to India bounding box
    if (suggestions.length === 0) {
      try {
        const pUrl = new URL("https://photon.komoot.io/api/");
        pUrl.searchParams.set("q", q);
        pUrl.searchParams.set("limit", "5");
        pUrl.searchParams.set("bbox", "68.0,6.0,97.5,37.5");
        if (hasNear) {
          pUrl.searchParams.set("lat", String(nearLat));
          pUrl.searchParams.set("lon", String(nearLon));
        }

        const pRes = await fetch(pUrl.toString(), {
          headers: { "User-Agent": "AwaazYatra-demo/1.0" },
          signal: AbortSignal.timeout(7000),
        });
        if (pRes.ok) {
          const pData = (await pRes.json()) as {
            features?: Array<{
              geometry?: { coordinates?: [number, number] };
              properties?: {
                name?: string;
                housenumber?: string;
                street?: string;
                city?: string;
                state?: string;
                countrycode?: string;
                osm_value?: string;
              };
            }>;
          };
          const feats = pData.features ?? [];
          suggestions = feats
            .map((f) => {
              const coords = f.geometry?.coordinates;
              if (!coords || coords.length < 2) return null;
              const lon = Number(coords[0]);
              const lat = Number(coords[1]);
              if (!isValidCoord(lat, lon)) return null;
              const p = f.properties ?? {};
              if (p.countrycode && p.countrycode !== "IN") return null;
              const house = p.housenumber || null;
              const road = p.street || null;
              const shortPrimary =
                p.name || (house && road ? `${house} ${road}` : road) || q;
              const display = [shortPrimary, road, p.city, p.state]
                .filter(Boolean)
                .join(", ");
              return {
                lat,
                lon,
                name: shortPrimary,
                display_name: display || shortPrimary,
                house_number: house,
                road,
                type: p.osm_value || null,
              };
            })
            .filter((x): x is GeocodeSuggestion => x !== null);
        }
      } catch {
        // Return empty cleanly
      }
    }

    if (suggestions.length > 0) {
      const top = suggestions[0];
      res.json({
        ok: true,
        lat: top.lat,
        lon: top.lon,
        name: top.name,
        display_name: top.display_name,
        house_number: top.house_number,
        road: top.road,
        type: top.type,
        suggestions,
      });
      return;
    }

    res.json({ ok: false, suggestions: [] });
  });

  app.get("/api/reverse_geocode", async (req, res) => {
    const lat = Number.parseFloat(String(req.query.lat ?? ""));
    const lon = Number.parseFloat(String(req.query.lon ?? ""));
    if (!isValidCoord(lat, lon)) {
      res.status(400).json({ ok: false });
      return;
    }

    try {
      const url = new URL("https://nominatim.openstreetmap.org/reverse");
      url.searchParams.set("lat", String(lat));
      url.searchParams.set("lon", String(lon));
      url.searchParams.set("zoom", "18");
      url.searchParams.set("addressdetails", "1");
      url.searchParams.set("format", "jsonv2");

      const upstream = await fetch(url.toString(), {
        headers: { "User-Agent": "AwaazYatra-demo/1.0" },
        signal: AbortSignal.timeout(8000),
      });

      if (upstream.ok) {
        const data = (await upstream.json()) as {
          display_name?: string;
          name?: string;
          address?: Record<string, string>;
        };
        const house = data.address?.house_number;
        const road = data.address?.road;
        const area =
          data.address?.suburb ||
          data.address?.neighbourhood ||
          data.address?.city ||
          data.address?.town;
        const parts = [
          data.name,
          house && road ? `${house} ${road}` : road,
          area,
        ].filter(Boolean);
        const name =
          parts.length > 0
            ? Array.from(new Set(parts)).slice(0, 2).join(", ")
            : data.display_name?.split(",").slice(0, 2).join(", ").trim();
        res.json({
          ok: true,
          lat,
          lon,
          name: name || `${lat.toFixed(4)}, ${lon.toFixed(4)}`,
          display_name: data.display_name || name,
          house_number: house || null,
          road: road || null,
        });
        return;
      }
    } catch {
      // Fallback to formatted coordinate label
    }
    res.json({
      ok: true,
      lat,
      lon,
      name: `GPS (${lat.toFixed(4)}, ${lon.toFixed(4)})`,
    });
  });

  app.get("/api/route", async (req, res) => {
    const a = Number.parseFloat(String(req.query.a ?? ""));
    const b = Number.parseFloat(String(req.query.b ?? ""));
    const c = Number.parseFloat(String(req.query.c ?? ""));
    const d = Number.parseFloat(String(req.query.d ?? ""));
    if (!isValidCoord(a, b) || !isValidCoord(c, d)) {
      res.status(400).json({ ok: false });
      return;
    }

    try {
      const url = new URL(
        `https://router.project-osrm.org/route/v1/driving/${b},${a};${d},${c}`
      );
      url.searchParams.set("overview", "full");
      url.searchParams.set("geometries", "geojson");

      const upstream = await fetch(url.toString(), {
        headers: { "User-Agent": "AwaazYatra-demo/1.0" },
        signal: AbortSignal.timeout(7000),
      });
      if (upstream.ok) {
        const data = (await upstream.json()) as {
          code?: string;
          routes?: Array<{
            distance: number;
            duration: number;
            geometry?: { coordinates?: Array<[number, number]> };
          }>;
        };
        const route = data.routes?.[0];
        const coords = route?.geometry?.coordinates;
        if (route && Array.isArray(coords) && coords.length > 1) {
          res.json({
            ok: true,
            coordinates: coords.map(([lng, lat]) => [lat, lng]),
            distanceKm: Math.round((route.distance / 1000) * 10) / 10,
            durationMin: Math.max(1, Math.round(route.duration / 60)),
          });
          return;
        }
      }
    } catch {
      // Fall back to straight line endpoints
    }
    res.json({
      ok: true,
      coordinates: [
        [a, b],
        [c, d],
      ],
      distanceKm: Math.round(haversineRoadKm(a, b, c, d) * 10) / 10,
      durationMin: null,
    });
  });

  app.get("/api/fares", (req, res) => {
    const a = Number.parseFloat(String(req.query.a ?? ""));
    const b = Number.parseFloat(String(req.query.b ?? ""));
    const c = Number.parseFloat(String(req.query.c ?? ""));
    const d = Number.parseFloat(String(req.query.d ?? ""));
    const veh = String(req.query.veh ?? "") as VehicleType;

    if (!isValidCoord(a, b) || !isValidCoord(c, d) || !(veh in VEHICLE_BASE)) {
      res.status(400).json({ error: "Invalid coordinates or vehicle type" });
      return;
    }

    const km = Math.round(haversineRoadKm(a, b, c, d) * 10) / 10;
    const base = VEHICLE_BASE[veh];
    const tiers: Array<[string, number, number]> = [
      ["Priority", 1.25, -2],
      ["Standard", 1.0, 0],
      ["Saver", 0.85, 7],
    ];

    const options = tiers.map(([label, mult, etaDelta], idx) => ({
      id: idx + 1,
      label,
      fare: Math.round(((base[0] + base[1] * km) * mult) / 5) * 5,
      eta: Math.max(2, base[3] + etaDelta),
      minutes: Math.max(3, Math.round((km / base[2]) * 60)),
      available: true,
    }));

    res.json({ km, options, simulated: true });
  });

  app.post("/api/book", (req, res) => {
    const fare = Number(req.body?.fare);
    const vehicle = req.body?.vehicle as VehicleType;
    if (!Number.isFinite(fare) || fare <= 0 || !(vehicle in VEHICLE_BASE)) {
      res.status(400).json({ error: "Invalid fare or vehicle" });
      return;
    }

    const [name, reg] = DRIVERS[crypto.randomInt(0, DRIVERS.length)];
    const tid = crypto.randomBytes(6).toString("base64url");
    const otp = crypto.randomInt(0, 10000).toString().padStart(4, "0");

    pruneTripsIfNeeded();
    TRIPS.set(tid, {
      otp,
      tries: 0,
      verified: false,
      fare: Math.round(fare),
      vehicle,
      driver: { name, reg, vehicle },
      shared: null,
      created: Date.now(),
    });

    res.json({
      trip_id: tid,
      simulated: true,
      phone: "+910000000000",
      driver: { name, reg, vehicle },
    });
  });

  app.post("/api/share_location", (req, res) => {
    const tripId = typeof req.body?.trip_id === "string" ? req.body.trip_id : "";
    const lat = Number(req.body?.lat);
    const lon = Number(req.body?.lon);
    if (!tripId || !isValidCoord(lat, lon)) {
      res.status(400).json({ ok: false });
      return;
    }
    const trip = TRIPS.get(tripId);
    if (trip) {
      trip.shared = { lat, lon };
    }
    res.json({ ok: true });
  });

  app.get("/api/otp/:tid", (req, res) => {
    const trip = TRIPS.get(req.params.tid);
    if (!trip) {
      res.status(404).json({ error: "unknown trip" });
      return;
    }
    res.json({ otp: trip.otp });
  });

  app.post("/api/verify_otp", (req, res) => {
    const tripId = typeof req.body?.trip_id === "string" ? req.body.trip_id : "";
    const candidate = String(req.body?.otp ?? "").trim();
    const trip = TRIPS.get(tripId);

    if (!trip) {
      res.status(404).json({ ok: false, msg: "Unknown trip" });
      return;
    }
    if (trip.tries >= 3) {
      res.json({ ok: false, msg: "Too many wrong attempts. Trip locked." });
      return;
    }

    trip.tries += 1;
    const expectedBuf = Buffer.from(trip.otp, "utf8");
    const candidateBuf = Buffer.from(candidate, "utf8");

    if (
      expectedBuf.length === candidateBuf.length &&
      crypto.timingSafeEqual(expectedBuf, candidateBuf)
    ) {
      trip.verified = true;
      res.json({ ok: true });
      return;
    }

    res.json({
      ok: false,
      msg: `Wrong OTP. ${3 - trip.tries} attempts left.`,
    });
  });

  if (process.env.NODE_ENV !== "production") {
    const { createServer: createViteServer } = await import("vite");
    const vite = await createViteServer({
      server: { middlewareMode: true },
      appType: "spa",
    });
    app.use(vite.middlewares);
  } else {
    const distDir = path.resolve(__dirname, "dist");
    app.use(express.static(distDir));
    app.get("/{*path}", (_req, res) => {
      res.sendFile(path.join(distDir, "index.html"));
    });
  }

  const port = Number(process.env.PORT) || 3000;
  app.listen(port, "0.0.0.0", () => {
    console.log(`Awaaz Yatra server listening on http://localhost:${port}`);
  });
}

createApp();
import {createRoot} from 'react-dom/client';
import App from './App.tsx';
import './index.css';

createRoot(document.getElementById('root')!).render(<App />);
@import "tailwindcss";
@import "leaflet/dist/leaflet.css";

@layer base {
  :root {
    --font-display: "Plus Jakarta Sans", system-ui, -apple-system, sans-serif;
    --font-sans: "DM Sans", system-ui, -apple-system, sans-serif;
    --font-mono: "JetBrains Mono", ui-monospace, SFMono-Regular, monospace;
  }

  html {
    font-family: var(--font-sans);
    scroll-behavior: smooth;
  }

  h1, h2, h3, .font-display {
    font-family: var(--font-display);
  }

  code, pre, .font-mono {
    font-family: var(--font-mono);
  }
}

.tabular-nums {
  font-variant-numeric: tabular-nums;
}

.leaflet-container {
  font-family: var(--font-sans);
  z-index: 1;
}

@keyframes voice-bar {
  0%, 100% {
    transform: scaleY(0.35);
  }
  50% {
    transform: scaleY(1);
  }
}

.animate-voice-bar {
  animation: voice-bar 0.7s ease-in-out infinite;
  transform-origin: center;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
  .animate-voice-bar {
    animation: none;
    transform: scaleY(0.7);
  }
}
export type VehicleType = "bike" | "auto" | "car" | "bus";

export interface LangConfig {
  name: string;
  native: string;
  speech: string | null;
}

export interface PlaceSuggestion {
  lat: number;
  lon: number;
  name: string;
  display_name: string;
  house_number?: string | null;
  road?: string | null;
  type?: string | null;
}

export interface LocationPoint {
  name: string;
  lat: number;
  lon: number;
  display_name?: string;
  house_number?: string | null;
  road?: string | null;
  query?: string;
}

export interface FareOption {
  id: number;
  label: string;
  fare: number;
  eta: number;
  minutes: number;
  available: boolean;
}

export interface DriverInfo {
  name: string;
  reg: string;
  vehicle: VehicleType;
}

export interface BookingResult {
  trip_id: string;
  simulated: boolean;
  phone: string;
  driver: DriverInfo;
}

export type JourneyStage =
  | "ask_booking_for"
  | "ask_from"
  | "ask_dest"
  | "confirm_loc"
  | "ask_vehicle"
  | "ask_opt"
  | "ask_book"
  | "driver_share"
  | "verify_driver"
  | "otp_ready"
  | "in_journey"
  | "arrived"
  | "completed";

export interface ConversationEntry {
  id: string;
  role: "assistant" | "user" | "system";
  text: string;
  langCode: string;
  timestamp: string;
}

export interface DemoRoutePreset {
  label: string;
  city: string;
  from: string;
  to: string;
}

export const DEMO_ROUTE_PRESETS: DemoRoutePreset[] = [
  {
    label: "Indiranagar to MG Road",
    city: "Bengaluru",
    from: "Indiranagar, Bengaluru",
    to: "MG Road, Bengaluru",
  },
  {
    label: "Connaught Place to India Gate",
    city: "New Delhi",
    from: "Connaught Place, New Delhi",
    to: "India Gate, New Delhi",
  },
  {
    label: "Bandra West to Dadar",
    city: "Mumbai",
    from: "Bandra West, Mumbai",
    to: "Dadar, Mumbai",
  },
  {
    label: "T. Nagar to Chennai Central",
    city: "Chennai",
    from: "T. Nagar, Chennai",
    to: "Chennai Central, Chennai",
  },
];

export const VEHICLE_LABELS: Record<
  VehicleType,
  { id: number; title: string; subtitle: string }
> = {
  bike: { id: 1, title: "Bike", subtitle: "Quick solo ride" },
  car: { id: 2, title: "Car", subtitle: "AC hatchback / sedan" },
  auto: { id: 3, title: "Auto", subtitle: "Three-wheeler rickshaw" },
  bus: { id: 4, title: "Bus", subtitle: "City transit pass" },
};
> import type { LangConfig, VehicleType } from "../types/yatra";

export type GlobalCommand =
  | "repeat"
  | "help"
  | "sos"
  | "call_driver"
  | "start_over"
  | "change_language"
  | "done";

const DIGIT_MAP: Record<string, string> = {
  "०": "0", "१": "1", "२": "2", "३": "3", "४": "4", "५": "5", "६": "6", "७": "7", "८": "8", "९": "9",
  "೦": "0", "೧": "1", "೨": "2", "೩": "3", "೪": "4", "೫": "5", "೬": "6", "೭": "7", "೮": "8", "೯": "9",
  "௦": "0", "௧": "1", "௨": "2", "௩": "3", "௪": "4", "௫": "5", "௬": "6", "௭": "7", "௮": "8", "௯": "9",
  "౦": "0", "౧": "1", "౨": "2", "౩": "3", "౪": "4", "౫": "5", "౬": "6", "౭": "7", "౮": "8", "౯": "9",
};

export function normalizeDigits(input: string): string {
  return input.replace(/[०-९೦-೯௦-௯౦-౯]/g, (ch) => DIGIT_MAP[ch] ?? ch);
}

export function extractLanguageChoice(
  raw: string,
  langs: Record<string, LangConfig>
): string | null {
  const lower = raw.trim().toLowerCase();
  for (const [code, info] of Object.entries(langs)) {
    if (
      lower === code ||
      lower.includes(info.name.toLowerCase()) ||
      lower.includes(info.native.toLowerCase())
    ) {
      return code;
    }
  }
  return null;
}

export function extractBookingForChoice(raw: string): "me" | "someone_else" | null {
  const norm = normalizeDigits(raw.trim().toLowerCase());
  const num = extractOptionNumber(norm);
  if (num === 1) return "me";
  if (num === 2) return "someone_else";

  if (
    /\b(for me|myself|me|self|i am|my own)\b/.test(norm) ||
    /(मेरे लिए|खुद|स्वतःसाठी|ನನಗಾಗಿ|எனக்காக|నా కోసం|എനിക്കായി|আমার জন্য|મારા માટે|ਮੇਰੇ ਲਈ|میرے لیے)/.test(
      norm
    )
  ) {
    return "me";
  }

  if (
    /\b(someone else|another person|other|friend|family|someone|for another)\b/.test(
      norm
    ) ||
    /(किसी और|दुसऱ्यासाठी|ಬೇರೆಯವರಿಗಾಗಿ|ಬೇರೆಯವರಿಗೆ|மற்றவர்களுக்காக|వేరే వారి|മറ്റൊരാൾക്കായി|অন্য কারও|બીજા કોઈના|ਕਿਸੇ ਹੋਰ|کسی اور)/.test(
      norm
    )
  ) {
    return "someone_else";
  }

  return null;
}

export function extractOptionNumber(raw: string): number | null {
  const norm = normalizeDigits(raw.trim().toLowerCase());

  const digitMatch = norm.match(/\b([1-4])\b/);
  if (digitMatch) return Number(digitMatch[1]);

  if (/\b(one|first|ek|ondu|ondhu|onnu|okati|एक|ಒಂದು|ஒன்று|ఒకటి|ഒന്ന്|एकदम)\b/.test(norm)) {
    return 1;
  }
  if (/\b(two|second|do|eradu|irandu|rendu|दो|ಎರಡು|இரண்டு|రెండు|രണ്ട്)\b/.test(norm)) {
    return 2;
  }
  if (/\b(three|third|teen|mooru|moondru|mudu|तीन|ಮೂರು|மூன்று|మూడు|മൂന്ന്)\b/.test(norm)) {
    return 3;
  }
  if (/\b(four|fourth|char|chaar|nalku|naanku|nalugu|चार|ನಾಲ್ಕು|நான்கு|నాలుగు|നാല്)\b/.test(norm)) {
    return 4;
  }
  return null;
}

export function extractYesNo(raw: string): "yes" | "no" | null {
  const norm = normalizeDigits(raw.trim().toLowerCase());
  const num = extractOptionNumber(norm);
  if (num === 1) return "yes";
  if (num === 2) return "no";

  if (
    /\b(yes|yeah|yep|confirm|confirmed|ok|okay|sure|haan|ha|haudu|houdu|aama|aamam|avunu|athe|ho|correct|match|matches)\b/.test(
      norm
    ) ||
    /(हाँ|हां|पुष्टि|सही|ಹೌದು|ಸರಿ|ದೃಢೀಕರಿಸಿ|ஆம்|உறுதி|అవును|నిర్ధారించండి|അതെ|हो|হ্যাঁ|હા|ਹਾਂ|ہاں)/.test(norm)
  ) {
    return "yes";
  }

  if (
    /\b(no|nope|cancel|wrong|change|nahi|nahin|illa|beda|vendam|vaddu|venda)\b/.test(norm) ||
    /(नहीं|रद्द|बदलो|ಇಲ್ಲ|ಬೇಡ|ರದ್ದು|இல்லை|வேண்டாம்|రద్దు|కాదు|വേണ്ട|नाही|না|ના|ਨਹੀਂ|نہیں)/.test(norm)
  ) {
    return "no";
  }

  return null;
}

export function extractVehicle(raw: string): VehicleType | null {
  const norm = normalizeDigits(raw.trim().toLowerCase());
  const num = extractOptionNumber(norm);
  if (num === 1) return "bike";
  if (num === 2) return "car";
  if (num === 3) return "auto";
  if (num === 4) return "bus";

  if (
    /\b(bike|motorbike|motorcycle|scooter|two wheeler)\b/.test(norm) ||
    /(बाइक|ಬೈಕ್|பைக்|బైక్|ബൈക്ക്|बाईक|বাইক|બાઇક|ਬਾਈਕ|بائیک)/.test(norm)
  ) {
    return "bike";
  }
  if (
    /\b(car|cab|taxi|sedan|hatchback)\b/.test(norm) ||
    /(कार|ಕಾರ್|கார்|కారు|క్యాబ్|കാർ|কার|કાર|ਕਾਰ|کار)/.test(norm)
  ) {
    return "car";
  }
  if (
    /\b(auto|rickshaw|autorickshaw|tuk)\b/.test(norm) ||
    /(ऑटो|ಆಟೋ|ஆட்டோ|ఆటో|ഓട്ടോ|অটো|ઓટો|ਆਟੋ|آٹو)/.test(norm)
  ) {
    return "auto";
  }
  if (
    /\b(bus|coach|transit)\b/.test(norm) ||
    /(बस|ಬಸ್|பஸ்|బస్సు|ബസ്|বাস|બસ|ਬੱਸ|بس)/.test(norm)
  ) {
    return "bus";
  }

  return null;
}

export function extractGlobalCommand(raw: string): GlobalCommand | null {
  const norm = normalizeDigits(raw.trim().toLowerCase());

  if (
    /\b(sos|emergency|police|112|help me)\b/.test(norm) ||
    /(आपातकाल|ತುರ್ತು|அவசரம்|అత్యవసరం|അടിയന്തരം|आणीबाणी|জরুরি|કટોકટી|ਐਮਰਜੈਂਸੀ|ایمرجنسی|112)/.test(norm)
  ) {
    return "sos";
  }
  if (
    /\b(call driver|call the driver|phone driver|driver call)\b/.test(norm) ||
    /(ड्राइवर को कॉल|ಚಾಲಕರಿಗೆ ಕರೆ|ஓட்டுநரை அழை|డ్రైవర్కు కాల్)/.test(norm)
  ) {
    return "call_driver";
  }
  if (
    /\b(start over|restart|reset|new trip|new ride)\b/.test(norm) ||
    /(शुरू से|ಮೊದಲಿನಿಂದ|முதலில் இருந்து|మొదటి నుండి|തുടക്കം മുതൽ|सुरुवातीपासून)/.test(norm)
  ) {
    return "start_over";
  }
  if (
    /\b(change language|switch language|language)\b/.test(norm) ||
    /(भाषा बदलो|ಭಾಷೆ ಬದಲಿಸಿ|மொழி மாற்று|భాష మార్చు|ഭാഷ മാറ്റുക|भाषा बदला)/.test(norm)
  ) {
    return "change_language";
  }
  if (
    /\b(repeat|say again|again)\b/.test(norm) ||
    /(दोहराओ|ಮತ್ತೆ ಹೇಳು|மீண்டும்|మళ్లీ|ആവർത്തിക്കുക|पुन्हा|পুনরায়|ફરીથી|ਦੁਬਾਰਾ|دوبارہ)/.test(norm)
  ) {
    return "repeat";
  }
  if (
    /\b(help|commands|what can i say)\b/.test(norm) ||
    /(मदद|सहायता|ಸಹಾಯ|உதவி|సహాయం)/.test(norm)
  ) {
    return "help";
  }
  if (
    /\b(done|complete|finished|finish)\b/.test(norm) ||
    /(हो गया|ಮುಗಿದೆ|முடிந்தது|అయింది|പൂർത്തിയായി|झाले|হয়েছে|પૂરું|ਮਕمل)/.test(norm)
  ) {
    return "done";
  }

  return null;
}

export function extractRoutePair(raw: string): { from: string; to: string } | null {
  const trimmed = raw.trim();
  const fromToMatch = trimmed.match(/^(?:from\s+)?(.+?)\s+to\s+(.+)$/i);
  if (fromToMatch && fromToMatch[1].trim().length > 1 && fromToMatch[2].trim().length > 1) {
    return { from: fromToMatch[1].trim(), to: fromToMatch[2].trim() };
  }
  const hiMatch = trimmed.match(/^(.+?)\s+से\s+(.+?)(?:\s+तक|\s+जाना)?$/);
  if (hiMatch && hiMatch[1].trim().length > 1 && hiMatch[2].trim().length > 1) {
    return { from: hiMatch[1].trim(), to: hiMatch[2].trim() };
  }
  return null;
}

export function extractFourDigitOtp(raw: string): string | null {
  const norm = normalizeDigits(raw).replace(/\s+/g, "");
  const match = norm.match(/(\d{4})/);
  return match ? match[1] : null;
}

export function formatPrompt(
  template: string,
  vars: Record<string, string | number>
): string {
  return template.replace(/\{(\w+)\}/g, (_all, key) =>
    vars[key] !== undefined ? String(vars[key]) : `{${key}}`
  );
}
import type { VehicleType } from "../types/yatra";

interface VehicleIconProps {
  type: VehicleType;
  className?: string;
}

export function VehicleIcon({ type, className = "w-8 h-8" }: VehicleIconProps) {
  switch (type) {
    case "bike":
      return (
        <svg
          viewBox="0 0 48 32"
          fill="none"
          stroke="currentColor"
          strokeWidth="2"
          strokeLinecap="round"
          strokeLinejoin="round"
          className={className}
          aria-hidden="true"
        >
          <circle cx="10" cy="23" r="6" />
          <circle cx="38" cy="23" r="6" />
          <path d="M10 23l8-11h9l4 11" />
          <path d="M27 12l5-4h4" />
          <path d="M16 12h6" />
          <path d="M18 23h10" />
        </svg>
      );
    case "auto":
      return (
        <svg
          viewBox="0 0 48 32"
          fill="none"
          stroke="currentColor"
          strokeWidth="2"
          strokeLinecap="round"
          strokeLinejoin="round"
          className={className}
          aria-hidden="true"
        >
          <circle cx="12" cy="24" r="5" />
          <circle cx="36" cy="24" r="5" />
          <path d="M7 22V14c0-4 3-7 8-7h14c5 0 9 3 11 8l1 7H7z" />
          <path d="M28 7v15" />
          <path d="M14 14h10" />
        </svg>
      );
    case "car":
      return (
        <svg
          viewBox="0 0 48 32"
          fill="none"
          stroke="currentColor"
          strokeWidth="2"
          strokeLinecap="round"
          strokeLinejoin="round"
          className={className}
          aria-hidden="true"
        >
          <circle cx="13" cy="24" r="4.5" />
          <circle cx="35" cy="24" r="4.5" />
          <path d="M5 22v-5l4-2 5-7h17l6 7 4 2v5h-3" />
          <path d="M17.5 22h13" />
          <path d="M24 8v7" />
        </svg>
      );
    case "bus":
      return (
        <svg
          viewBox="0 0 48 32"
          fill="none"
          stroke="currentColor"
          strokeWidth="2"
          strokeLinecap="round"
          strokeLinejoin="round"
          className={className}
          aria-hidden="true"
        >
          <circle cx="12" cy="25" r="4" />
          <circle cx="36" cy="25" r="4" />
          <rect x="4" y="6" width="40" height="17" rx="3" />
          <path d="M4 15h40" />
          <path d="M14 6v9M24 6v9M34 6v9" />
        </svg>
      );
  }
}
import { useEffect, useRef, useState } from "react";
import L from "leaflet";
import {
  LocateFixed,
  MapPin,
  Navigation,
  ShieldAlert,
  ShieldCheck,
} from "lucide-react";
import type { JourneyStage, LocationPoint, VehicleType } from "../types/yatra";

interface RouteCanvasProps {
  pickup: LocationPoint | null;
  destination: LocationPoint | null;
  routeCoords: Array<[number, number]>;
  distanceKm: number | null;
  vehicle: VehicleType | null;
  stage: JourneyStage;
  progressPct: number;
  locationShared: boolean | null;
  gpsPosition: { lat: number; lon: number; accuracy: number } | null;
  onLocateGps: () => void;
  onMapSelectPoint?: (lat: number, lon: number) => void;
}

export function RouteCanvas({
  pickup,
  destination,
  routeCoords,
  distanceKm,
  vehicle,
  stage,
  progressPct,
  locationShared,
  gpsPosition,
  onLocateGps,
  onMapSelectPoint,
}: RouteCanvasProps) {
  const mapContainerRef = useRef<HTMLDivElement | null>(null);
  const mapInstanceRef = useRef<L.Map | null>(null);
  const layerGroupRef = useRef<L.LayerGroup | null>(null);
  const vehicleMarkerRef = useRef<L.CircleMarker | null>(null);
  const [mapStyle, setMapStyle] = useState<"streets" | "detailed">("streets");

  const tileLayerRef = useRef<L.TileLayer | null>(null);

  // Initialize Leaflet map centered on India
  useEffect(() => {
    if (!mapContainerRef.current || mapInstanceRef.current) return;

    const map = L.map(mapContainerRef.current, {
      center: [20.5937, 78.9629], // Center of India
      zoom: 5,
      minZoom: 4,
      maxZoom: 19,
      zoomControl: true,
    });

    const layer = L.tileLayer(
      "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",
      {
        attribution: "&copy; OpenStreetMap contributors",
        maxZoom: 19,
      }
    ).addTo(map);

    const overlayGroup = L.layerGroup().addTo(map);

    map.on("click", (ev: L.LeafletMouseEvent) => {
      if (onMapSelectPoint) {
        onMapSelectPoint(ev.latlng.lat, ev.latlng.lng);
      }
    });

    mapInstanceRef.current = map;
    tileLayerRef.current = layer;
    layerGroupRef.current = overlayGroup;

    return () => {
      map.remove();
      mapInstanceRef.current = null;
      tileLayerRef.current = null;
      layerGroupRef.current = null;
    };
  }, [onMapSelectPoint]);

  // Swap tile layer style cleanly
  useEffect(() => {
    const map = mapInstanceRef.current;
    if (!map || !tileLayerRef.current) return;
    const url =
      mapStyle === "detailed"
        ? "https://{s}.tile.openstreetmap.fr/hot/{z}/{x}/{y}.png"
        : "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
    tileLayerRef.current.setUrl(url);
  }, [mapStyle]);

  // Update markers, GPS accuracy beacon, and road route polyline
  useEffect(() => {
    const map = mapInstanceRef.current;
    const group = layerGroupRef.current;
    if (!map || !group) return;

    group.clearLayers();
    vehicleMarkerRef.current = null;

    if (gpsPosition) {
      L.circle([gpsPosition.lat, gpsPosition.lon], {
        radius: Math.min(Math.max(gpsPosition.accuracy, 20), 600),
        color: "#1D4ED8",
        fillColor: "#3B82F6",
        fillOpacity: 0.14,
        weight: 1,
      }).addTo(group);

      L.circleMarker([gpsPosition.lat, gpsPosition.lon], {
        radius: 6,
        color: "#FFFFFF",
        fillColor: "#1D4ED8",
        fillOpacity: 1,
        weight: 2.5,
      })
        .bindTooltip("Your GPS Location", { direction: "top" })
        .addTo(group);
    }

    if (pickup) {
      L.circleMarker([pickup.lat, pickup.lon], {
        radius: 8,
        color: "#FFFFFF",
        fillColor: "#1D4ED8",
        fillOpacity: 1,
        weight: 3,
      })
        .bindTooltip(`Pickup: ${pickup.name}`, { permanent: false, direction: "top" })
        .addTo(group);
    }

    if (destination) {
      L.circleMarker([destination.lat, destination.lon], {
        radius: 8,
        color: "#FFFFFF",
        fillColor: "#0F172A",
        fillOpacity: 1,
        weight: 3,
      })
        .bindTooltip(`Destination: ${destination.name}`, {
          permanent: false,
          direction: "top",
        })
        .addTo(group);
    }

    if (routeCoords.length >= 2) {
      L.polyline(routeCoords, {
        color: "#1D4ED8",
        weight: 4,
        opacity: 0.9,
      }).addTo(group);
    }

    // Fit map view smoothly to active points
    if (pickup && destination) {
      const bounds = L.latLngBounds(
        routeCoords.length >= 2
          ? routeCoords
          : [
              [pickup.lat, pickup.lon],
              [destination.lat, destination.lon],
            ]
      );
      map.fitBounds(bounds, { padding: [36, 36], maxZoom: 16 });
    } else if (pickup) {
      map.setView([pickup.lat, pickup.lon], 16, { animate: true });
    } else if (destination) {
      map.setView([destination.lat, destination.lon], 16, { animate: true });
    } else if (gpsPosition) {
      map.setView([gpsPosition.lat, gpsPosition.lon], 17, { animate: true });
    }
  }, [pickup, destination, routeCoords, gpsPosition]);

  // Update moving simulated vehicle marker along the route polyline
  useEffect(() => {
    const group = layerGroupRef.current;
    if (!group) return;

    if (vehicleMarkerRef.current) {
      group.removeLayer(vehicleMarkerRef.current);
      vehicleMarkerRef.current = null;
    }

    if (
      (stage === "in_journey" || stage === "arrived" || stage === "completed") &&
      pickup &&
      destination
    ) {
      const pathPoints: Array<[number, number]> =
        routeCoords.length >= 2
          ? routeCoords
          : [
              [pickup.lat, pickup.lon],
              [destination.lat, destination.lon],
            ];
      const frac =
        stage === "arrived" || stage === "completed"
          ? 1
          : Math.max(0, Math.min(1, progressPct / 100));
      const idx = Math.min(
        pathPoints.length - 1,
        Math.round(frac * (pathPoints.length - 1))
      );
      const [vLat, vLon] = pathPoints[idx];

      vehicleMarkerRef.current = L.circleMarker([vLat, vLon], {
        radius: 9,
        color: "#FFFFFF",
        fillColor: "#15803D",
        fillOpacity: 1,
        weight: 3,
      })
        .bindTooltip(`Simulated ${vehicle ?? "Ride"} (${progressPct}%)`, {
          direction: "top",
        })
        .addTo(group);
    }
  }, [stage, progressPct, pickup, destination, routeCoords, vehicle]);

  return (
    <section
      id="route-map"
      className="bg-white border border-slate-200 rounded-2xl p-6"
      aria-label="India street map and GPS tracking"
    >
      <div className="flex flex-wrap items-baseline justify-between gap-3 pb-4 border-b border-slate-100">
        <div>
          <h2 className="text-base font-semibold text-slate-900">
            India Map &amp; Live GPS
          </h2>
          <p className="text-xs text-slate-500 mt-0.5">
            Buildings, house numbers &amp; spots across India · Tap map to pin
          </p>
        </div>

        <div className="flex items-center gap-2 shrink-0">
          <div className="flex items-center p-0.5 bg-slate-100 rounded-lg border border-slate-200">
            <button
              type="button"
              onClick={() => setMapStyle("streets")}
              className={`px-2.5 py-1 text-xs font-medium rounded-md transition-colors cursor-pointer whitespace-nowrap ${
                mapStyle === "streets"
                  ? "bg-white text-slate-900 shadow-sm"
                  : "text-slate-600 hover:text-slate-900"
              }`}
            >
              Standard
            </button>
            <button
              type="button"
              onClick={() => setMapStyle("detailed")}
              className={`px-2.5 py-1 text-xs font-medium rounded-md transition-colors cursor-pointer whitespace-nowrap ${
                mapStyle === "detailed"
                  ? "bg-white text-slate-900 shadow-sm"
                  : "text-slate-600 hover:text-slate-900"
              }`}
            >
              Buildings
            </button>
          </div>

          <button
            type="button"
            onClick={onLocateGps}
            aria-label="Center map on live GPS"
            className="min-h-[36px] px-2.5 py-1.5 rounded-lg border border-slate-200 bg-slate-50 hover:bg-slate-100 text-xs font-medium text-slate-800 inline-flex items-center gap-1.5 cursor-pointer whitespace-nowrap"
          >
            <LocateFixed className="w-3.5 h-3.5 text-blue-700" aria-hidden="true" />
            <span>GPS</span>
          </button>
        </div>
      </div>

      {/* Live Interactive India Map */}
      <div className="mt-4 relative rounded-xl border border-slate-200 overflow-hidden bg-slate-100">
        <div
          ref={mapContainerRef}
          className="w-full h-[300px] sm:h-[340px]"
          aria-label="Interactive street-level map of India"
        />
        {distanceKm !== null && (
          <div className="absolute bottom-3 left-3 z-10 bg-white/95 backdrop-blur-sm border border-slate-200 rounded-lg px-3 py-1.5 text-xs font-mono font-semibold text-slate-900 tabular-nums shadow-sm">
            {distanceKm.toFixed(1)} km road distance
          </div>
        )}
      </div>

      {/* Coordinate & Privacy Details */}
      <div className="mt-4 space-y-2.5 text-sm">
        <div className="flex items-start justify-between gap-3">
          <div className="flex items-start gap-2.5 min-w-0">
            <MapPin
              className="w-4 h-4 text-blue-700 shrink-0 mt-0.5"
              aria-hidden="true"
            />
            <div className="min-w-0">
              <div className="text-xs text-slate-500">Pickup</div>
              <div className="font-medium text-slate-900 truncate">
                {pickup ? pickup.name : "Speak, search, or tap map"}
              </div>
              {pickup?.display_name && (
                <div className="text-xs text-slate-500 truncate mt-0.5">
                  {pickup.display_name}
                </div>
              )}
            </div>
          </div>
          {pickup && (
            <span className="font-mono text-xs text-slate-500 tabular-nums shrink-0 mt-1">
              {pickup.lat.toFixed(4)}, {pickup.lon.toFixed(4)}
            </span>
          )}
        </div>

        <div className="flex items-start justify-between gap-3 pt-2 border-t border-slate-100">
          <div className="flex items-start gap-2.5 min-w-0">
            <Navigation
              className="w-4 h-4 text-slate-900 shrink-0 mt-0.5"
              aria-hidden="true"
            />
            <div className="min-w-0">
              <div className="text-xs text-slate-500">Destination</div>
              <div className="font-medium text-slate-900 truncate">
                {destination ? destination.name : "Speak, search, or tap map"}
              </div>
              {destination?.display_name && (
                <div className="text-xs text-slate-500 truncate mt-0.5">
                  {destination.display_name}
                </div>
              )}
            </div>
          </div>
          {destination && (
            <span className="font-mono text-xs text-slate-500 tabular-nums shrink-0 mt-1">
              {destination.lat.toFixed(4)}, {destination.lon.toFixed(4)}
            </span>
          )}
        </div>

        <div className="pt-2.5 border-t border-slate-100 flex items-center justify-between gap-2 text-xs text-slate-600">
          <div className="flex items-center gap-1.5">
            {locationShared === true ? (
              <>
                <ShieldCheck
                  className="w-4 h-4 text-emerald-700 shrink-0"
                  aria-hidden="true"
                />
                <span className="text-emerald-800 font-medium">
                  Pickup shared with driver (with consent)
                </span>
              </>
            ) : locationShared === false ? (
              <>
                <ShieldAlert
                  className="w-4 h-4 text-amber-700 shrink-0"
                  aria-hidden="true"
                />
                <span className="text-amber-800 font-medium">
                  Pickup kept private (not shared)
                </span>
              </>
            ) : (
              <span>Pickup location stays private until you consent</span>
            )}
          </div>
          {vehicle && (
            <span className="capitalize font-medium text-slate-700 shrink-0">
              {vehicle}
            </span>
          )}
        </div>
      </div>
    </section>
  );
}
