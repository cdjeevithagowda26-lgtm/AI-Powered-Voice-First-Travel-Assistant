<!doctype html>
<html lang="en">
<head> 
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Awaaz Yatra — Voice-First Travel Assistant</title>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;600;700&family=JetBrains+Mono:wght@500;700&family=Plus+Jakarta+Sans:wght@700;800&display=swap" rel="stylesheet" />
  <style>
    :root{--bg:#F8F7F4;--card:#FFF;--ink:#17191C;--muted:#5C6168;--bd:#E5E2DC;--bds:#D5D0C5;--acc:#D95D16;--acch:#BF4E0E;--teal:#0F766E;--tealh:#0D625B;--red:#B91C1C;--redh:#991B1B;--soft:#FAF9F6;--mint:#ECFDF5;--mintb:#A7F3D0;--minti:#065F46}
    *{box-sizing:border-box} body{margin:0;font-family:'DM Sans',system-ui,sans-serif;background:var(--bg);color:var(--ink);line-height:1.45}
    h1,h2,.disp{font-family:'Plus Jakarta Sans',system-ui,sans-serif;margin:0} .mono{font-family:'JetBrains Mono',monospace;font-variant-numeric:tabular-nums}
    header{position:sticky;top:0;z-index:30;background:rgba(248,247,244,.95);backdrop-filter:blur(8px);border-bottom:1px solid var(--bd)}
    .hi{max-width:1120px;margin:0 auto;padding:0 18px;height:62px;display:flex;align-items:center;justify-content:space-between;gap:18px}
    .brand{font:800 20px 'Plus Jakarta Sans',sans-serif;color:var(--ink);text-decoration:none}
    .nav{display:none;gap:22px;font-size:14px;font-weight:500;color:var(--muted);align-items:center}
    .nav a,.nav button{color:inherit;text-decoration:none;background:none;border:0;font:inherit;cursor:pointer;padding:0}
    .nav button:disabled{opacity:.45;cursor:not-allowed} @media(min-width:768px){.nav{display:flex}}
    main{max-width:1120px;margin:0 auto;padding:22px 18px 92px}
    .tb{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:14px;border-bottom:1px solid var(--bd);padding-bottom:14px;margin-bottom:20px}
    .grid{display:grid;grid-template-columns:1fr;gap:22px;align-items:start} @media(min-width:1024px){.grid{grid-template-columns:7fr 5fr}}
    .col{display:flex;flex-direction:column;gap:18px} .card{background:var(--card);border:1px solid var(--bd);border-radius:16px;padding:20px}
    .cardt{background:var(--card);border:1px solid var(--bd);border-radius:16px;overflow:hidden}
    .btn{min-height:44px;padding:9px 14px;border-radius:12px;border:1px solid var(--bds);background:#fff;color:var(--ink);font:600 14px/1.2 inherit;cursor:pointer;display:inline-flex;align-items:center;justify-content:center;gap:8px}
    .btn:hover:not(:disabled){background:#F3F1EC} .btn:disabled{opacity:.45;cursor:not-allowed}
    .emg{background:var(--red);border-color:var(--red);color:#fff;font-weight:700} .emg:hover{background:var(--redh)}
    .acc{background:var(--acc);border-color:var(--acc);color:#fff;min-height:54px;font-size:15px} .acc:hover:not(:disabled){background:var(--acch)}
    .teal{background:var(--teal);border-color:var(--teal);color:#fff;min-height:54px;width:100%;font-size:15px} .teal:hover:not(:disabled){background:var(--tealh)}
    .dark{background:var(--ink);border-color:var(--ink);color:#fff} .hf-on{background:var(--mint);border-color:var(--mintb);color:var(--minti)}
    .og{display:grid;grid-template-columns:1fr;gap:10px} @media(min-width:640px){.og.two{grid-template-columns:1fr 1fr}.og.three{grid-template-columns:repeat(3,1fr)}}
    .ob{min-height:58px;padding:12px 15px;border-radius:12px;border:1px solid var(--bds);background:#fff;color:var(--ink);text-align:left;font:inherit;cursor:pointer;display:flex;align-items:center;justify-content:space-between;gap:10px}
    .ob:hover:not(:disabled){border-color:var(--acc);background:#FFF8F4} .ob:disabled{opacity:.5;cursor:not-allowed;background:var(--soft);border-color:var(--bd)}
    .ob.read{border-color:var(--acc)!important;background:#FFF5EE!important;opacity:.92!important;box-shadow:0 0 0 2px rgba(217,93,22,.2)}
    .ob.pri:not(:disabled){background:var(--acc);border-color:var(--acc);color:#fff} .ob.tl:not(:disabled){background:var(--teal);border-color:var(--teal);color:#fff}
    .ot{font-size:15px;font-weight:700} .os{font-size:12px;color:var(--muted);margin-top:2px}
    .ob.pri:not(:disabled) .os,.ob.tl:not(:disabled) .os{color:rgba(255,255,255,.85)}
    .ban{background:#FFF5EE;border:1px solid #F6C8A8;color:#9A3A06;border-radius:12px;padding:10px 14px;display:flex;justify-content:space-between;align-items:center;gap:10px;font-size:13px;font-weight:600;margin-top:12px}
    .ptxt{font:700 21px/1.3 'Plus Jakarta Sans',sans-serif;margin:6px 0 0}
    .row{display:flex;gap:8px;align-items:stretch} .wrap{display:flex;flex-wrap:wrap;gap:8px}
    input[type=text]{width:100%;min-height:48px;padding:10px 14px;border-radius:12px;border:1px solid var(--bds);background:var(--soft);font:15px inherit;color:var(--ink)}
    input[type=text]:focus{outline:2px solid var(--acc);background:#fff} input[type=text]:disabled{opacity:.5;cursor:not-allowed}
    label{display:block;font-size:13px;font-weight:600;margin-bottom:5px}
    .box{background:var(--soft);border:1px solid var(--bd);border-radius:12px;padding:13px;font-size:14px}
    .gps{background:var(--mint);border:1px solid var(--mintb);border-radius:12px;padding:13px;display:flex;justify-content:space-between;align-items:flex-start;gap:10px}
    .kv{display:flex;justify-content:space-between;gap:10px;font-size:14px;padding:2px 0}
    .otp{background:var(--ink);color:#fff;border-radius:16px;padding:20px;display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:14px}
    .ptrk{width:100%;height:12px;background:#EFECE6;border-radius:999px;overflow:hidden} .pfil{height:100%;background:var(--teal);transition:width .3s}
    .log{max-height:185px;overflow-y:auto} .li{font-size:13px;padding:6px 0;border-bottom:1px solid #F2EFE9;display:flex;justify-content:space-between;gap:10px}
    .err{color:var(--red);font-size:12px;font-weight:600;margin:8px 0 0} .hid{display:none!important}
    .mbg{position:fixed;inset:0;z-index:50;background:rgba(0,0,0,.5);display:flex;align-items:center;justify-content:center;padding:14px}
    .mdl{width:100%;max-width:640px;max-height:86vh;background:#fff;border-radius:18px;border:1px solid var(--bd);overflow:hidden;display:flex;flex-direction:column}
    .mhd{padding:14px 18px;border-bottom:1px solid var(--bd);display:flex;justify-content:space-between;align-items:center}
    .mbd{padding:16px 18px;overflow-y:auto}
    .mob{position:fixed;bottom:0;left:0;right:0;z-index:30;background:rgba(255,255,255,.96);border-top:1px solid var(--bd);padding:9px 12px;display:flex;gap:8px}
    @media(min-width:1024px){.mob{display:none}}
  </style>
</head>
<body>
  <header><div class="hi">
    <a href="#top" class="brand">Awaaz Yatra</a>
    <nav class="nav"><a href="#traveller">Traveller Flow</a><a href="#route">Route Map</a><a href="#driver">Driver OTP</a><button id="nav-l" type="button">23 Languages</button></nav>
    <button id="h112" type="button" class="btn emg">Emergency 112</button>
  </div></header>
  <main id="top">
    <div class="tb">
      <div><h1 style="font-size:26px;">Voice-first travel booking</h1><p id="sub" style="font-size:13px;color:var(--muted);margin:4px 0 0;">Simulated demo data · Cash payment · Step 1 of 12</p></div>
      <div class="wrap">
        <button id="tbl" type="button" class="btn">English</button>
        <button id="tbhf" type="button" class="btn hf-on">Hands-free auto-listen: On</button>
        <button id="tbau" type="button" class="btn">Audio On</button>
        <button id="tbrs" type="button" class="btn">Reset</button>
      </div>
    </div>
    <div class="grid">
      <div id="traveller" class="col">
        <section class="card">
          <div style="display:flex;justify-content:space-between;align-items:flex-start;gap:12px">
            <div style="flex:1"><div id="pmeta" style="font-size:12px;font-weight:600;color:var(--muted)">Assistant prompt</div><p id="cprompt" class="ptxt">Please select your language to begin.</p></div>
            <button id="rep" type="button" class="btn">Replay options</button>
          </div>
          <div id="lban" class="ban hid" role="status"><span id="lbant">Listening to options...</span><span style="font-size:12px">Buttons unlock after last option</span></div>
          <div class="wrap" style="margin-top:14px">
            <button id="mic" type="button" class="btn acc" style="min-width:160px">Tap &amp; Speak</button>
            <form id="cfrm" class="row" style="flex:1;min-width:210px"><input id="cinp" type="text" placeholder='Type "Option 1", "Confirm"...' /><button id="csnd" type="submit" class="btn dark" style="min-height:54px;min-width:66px">Send</button></form>
          </div>
          <p id="serr" class="err hid" role="alert"></p>
        </section>
        <section id="stage" class="card"></section>
        <section class="card">
          <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px"><h2 style="font-size:14px">Voice &amp; Action Log</h2><button id="hlp" type="button" class="btn" style="min-height:32px;padding:4px 10px;font-size:12px">Voice help</button></div>
          <div id="log" class="log"></div>
        </section>
      </div>
      <div id="route" class="col"><section id="map" class="cardt"></section><section id="driver" class="card"></section></div>
    </div>
  </main>
  <div class="mob"><button id="m112" type="button" class="btn emg">112</button><button id="mrep" type="button" class="btn">Replay</button><button id="mmic" type="button" class="btn acc" style="flex:1;min-height:44px">Speak Now</button></div>
  <div id="lmdl" class="mbg hid" role="dialog" aria-modal="true"><div class="mdl"><div class="mhd"><h2 style="font-size:17px">Select Language (23 Indian Languages)</h2><button id="lcls" type="button" class="btn">Close</button></div><div id="lgrd" class="mbd og three"></div></div></div>
  <div id="emdl" class="mbg hid" role="dialog" aria-modal="true"><div class="mdl" style="max-width:430px"><div class="mhd"><h2 style="font-size:17px;color:var(--red)">Emergency 112 Assistance</h2><button id="ecls" type="button" class="btn">Close</button></div><div class="mbd" style="display:flex;flex-direction:column;gap:12px"><div class="box" style="background:#FEF2F2;border-color:#FECACA;color:#7F1D1D"><strong>India National Emergency Helpline: 112</strong><div style="font-size:12px;margin-top:4px">Always available even while voice prompts play.</div></div><div id="edet" class="box"></div><a href="tel:112" class="btn emg" style="text-decoration:none;min-height:48px">Call 112 Now</a></div></div></div>
  <script>
  (() => {
    'use strict';
    const LANGS = {"kn":["Kannada","ಕನ್ನಡ","kn-IN"],"ta":["Tamil","தமிழ்","ta-IN"],"te":["Telugu","తెలుగు","te-IN"],"ml":["Malayalam","മലയാളം","ml-IN"],"hi":["Hindi","हिन्दी","hi-IN"],"ur":["Urdu","اردو","ur-IN"],"bn":["Bengali","বাংলা","bn-IN"],"mr":["Marathi","मराठी","mr-IN"],"gu":["Gujarati","ગુજરાતી","gu-IN"],"pa":["Punjabi","ਪੰਜਾਬੀ","pa-guru-IN"],"or":["Odia","ଓଡ଼ିଆ",null],"as":["Assamese","অসমীয়া",null],"sa":["Sanskrit","संस्कृतम्",null],"ks":["Kashmiri","کٲشُر",null],"kok":["Konkani","कोंकणी",null],"mni":["Manipuri","মৈতৈলোন্",null],"ne":["Nepali","नेपाली","ne-NP"],"brx":["Bodo","बर'",null],"doi":["Dogri","डोगरी",null],"mai":["Maithili","मैथिली",null],"sat":["Santali","ᱥᱟᱱᱛᱟᱲᱤ",null],"sd":["Sindhi","سنڌي",null],"en":["English","English","en-IN"]};
    const STR = {
      en:{"hello":"Namaste! Welcome to Awaaz Yatra.","ask_lang_q":"Please select your language to begin.","ask_lang_more":"Option 6: More Indian languages.","ask_rider_q":"Who is riding today?","rider_opt_1":"Option 1: Myself, riding alone.","rider_opt_2":"Option 2: Booking for family or a senior.","rider_opt_3":"Option 3: Travelling with a companion or group.","ask_loc":"Where are you now, and where would you like to go?","ask_loc_gps":"Live GPS is active at {a}. Where would you like to go?","ask_loc_gps_pending":"Turning on live GPS location. Where would you like to go?","ask_loc_other":"Where are they now, and where should they go?","loc_opt_fmt":"Option {n}: {label}.","confirm_loc_q":"Pickup is {a}. Destination is {b}. Would you like to confirm this route?","confirm_loc_1":"Option 1: Confirm this route.","confirm_loc_2":"Option 2: Cancel or correct locations.","ask_vehicle_q":"Choose your vehicle.","veh_opt_1":"Option 1: Bike, fastest solo ride.","veh_opt_2":"Option 2: Car, air-conditioned comfort for up to 4.","veh_opt_3":"Option 3: Auto, open city rickshaw.","veh_opt_4":"Option 4: Bus, shared transit with lowest fare.","opt":"Option {n}: {name}, {fare} rupees, arriving in {m} minutes.","ask_opt_q":"Choose your fare tier for {veh}, {km} kilometers.","ask_opt_back":"Option 4: Back to vehicle selection.","ask_book_q":"Book {name} {veh} for {fare} rupees?","book_opt_1":"Option 1: Confirm booking.","book_opt_2":"Option 2: Cancel and go back.","driver_q":"Sample driver {d} is assigned, vehicle number {r}. May I share your pickup location with the driver?","driver_opt_1":"Option 1: Yes, share my pickup location.","driver_opt_2":"Option 2: No, keep my pickup location private.","verify_q":"Please check the driver's name {d} and vehicle number {r}. Do they match?","verify_opt_1":"Option 1: They match, show my OTP.","verify_opt_2":"Option 2: Cancel ride.","otp":"Your OTP is {o}. Tell it to the driver only after you board.","started":"OTP verified. Your journey has started.","update":"{p} percent of the journey is complete.","arrived":"You have reached your destination. Your total fare is ₹{f}. Please pay this amount to the driver in cash.","arrived_opt_1":"Option 1: Book another journey.","repeat":"Sorry, I did not understand. Let me repeat the options.","help":"Wait for all options to finish, then say a number or tap a button.","lang_set":"Language changed.","listening_options":"Listening to options...","replay_options":"Replay options","hands_free":"Hands-free auto-listen","emergency_112":"Emergency 112"},
      hi:{"hello":"नमस्ते! आवाज़ यात्रा में आपका स्वागत है।","ask_lang_q":"कृपया शुरू करने के लिए अपनी भाषा चुनिए।","ask_lang_more":"विकल्प 6: और भारतीय भाषाएँ।","ask_rider_q":"आज कौन यात्रा कर रहा है?","rider_opt_1":"विकल्प 1: मैं अकेले यात्रा कर रहा हूँ।","rider_opt_2":"विकल्प 2: परिवार या वरिष्ठ नागरिक के लिए बुकिंग।","rider_opt_3":"विकल्प 3: साथी या समूह के साथ यात्रा।","ask_loc":"आप अभी कहाँ हैं, और कहाँ जाना चाहते हैं?","ask_loc_gps":"लाइव GPS {a} पर चालू है। आप कहाँ जाना चाहते हैं?","ask_loc_gps_pending":"लाइव GPS लोकेशन चालू हो रही है। आप कहाँ जाना चाहते हैं?","ask_loc_other":"वे अभी कहाँ हैं, और उन्हें कहाँ जाना है?","loc_opt_fmt":"विकल्प {n}: {label}।","confirm_loc_q":"पिकअप {a} है। गंतव्य {b} है। क्या आप इस मार्ग की पुष्टि करते हैं?","confirm_loc_1":"विकल्प 1: मार्ग की पुष्टि करें।","confirm_loc_2":"विकल्प 2: रद्द करें या स्थान सुधारें।","ask_vehicle_q":"अपना वाहन चुनिए।","veh_opt_1":"विकल्प 1: बाइक, सबसे तेज़ अकेली सवारी।","veh_opt_2":"विकल्प 2: कार, 4 लोगों तक एसी सुविधा।","veh_opt_3":"विकल्प 3: ऑटो, खुला शहर रिक्शा।","veh_opt_4":"विकल्प 4: बस, सबसे कम किराये वाली साझा बस।","opt":"विकल्प {n}: {name}, {fare} रुपये, {m} मिनट में पहुँचेगा।","ask_opt_q":"{veh} के लिए किराया विकल्प चुनिए, {km} किलोमीटर।","ask_opt_back":"विकल्प 4: वाहन चुनने पर वापस जाएँ।","ask_book_q":"{name} {veh} को {fare} रुपये में बुक करें?","book_opt_1":"विकल्प 1: बुकिंग की पुष्टि करें।","book_opt_2":"विकल्प 2: रद्द करें और वापस जाएँ।","driver_q":"नमूना ड्राइवर {d} मिला है, गाड़ी नंबर {r}। क्या मैं आपकी पिकअप लोकेशन ड्राइवर को भेजूँ?","driver_opt_1":"विकल्प 1: हाँ, मेरी पिकअप लोकेशन साझा करें।","driver_opt_2":"विकल्प 2: नहीं, लोकेशन निजी रखें।","verify_q":"कृपया ड्राइवर का नाम {d} और गाड़ी नंबर {r} जाँचिए। क्या ये सही हैं?","verify_opt_1":"विकल्प 1: सही है, मेरा OTP दिखाइए।","verify_opt_2":"विकल्प 2: सवारी रद्द करें।","otp":"आपका OTP {o} है। गाड़ी में बैठने के बाद ही ड्राइवर को बताइए।","started":"OTP सत्यापित। आपकी यात्रा शुरू हो गई है।","update":"यात्रा का {p} प्रतिशत पूरा हुआ।","arrived":"आप अपनी मंज़िल पर पहुँच गए हैं। आपका कुल किराया ₹{f} है। कृपया यह राशि ड्राइवर को नकद दें।","arrived_opt_1":"विकल्प 1: एक और यात्रा बुक करें।","repeat":"माफ़ कीजिए, समझ नहीं आया। मैं सभी विकल्प फिर से सुनाता हूँ।","help":"सभी विकल्प सुनने के बाद नंबर बोलिए या बटन दबाइए।","lang_set":"भाषा बदल दी गई।","listening_options":"विकल्प सुने जा रहे हैं...","replay_options":"विकल्प फिर से सुनें","hands_free":"हैंड्स-फ़्री ऑटो-लिसन","emergency_112":"आपातकाल 112"},
      kn:{"hello":"ನಮಸ್ಕಾರ! ಆವಾಜ್ ಯಾತ್ರಾಗೆ ಸ್ವಾಗತ.","ask_lang_q":"ಪ್ರಾರಂಭಿಸಲು ದಯವಿಟ್ಟು ನಿಮ್ಮ ಭಾಷೆಯನ್ನು ಆಯ್ಕೆಮಾಡಿ.","ask_lang_more":"ಆಯ್ಕೆ 6: ಇನ್ನಷ್ಟು ಭಾರತೀಯ ಭಾಷೆಗಳು.","ask_rider_q":"ಇಂದು ಯಾರು ಪ್ರಯಾಣಿಸುತ್ತಿದ್ದಾರೆ?","rider_opt_1":"ಆಯ್ಕೆ 1: ನಾನು ಒಬ್ಬನೇ ಪ್ರಯಾಣಿಸುತ್ತಿದ್ದೇನೆ.","rider_opt_2":"ಆಯ್ಕೆ 2: ಕುಟುಂಬ ಅಥವಾ ಹಿರಿಯರಿಗಾಗಿ ಬುಕಿಂಗ್.","rider_opt_3":"ಆಯ್ಕೆ 3: ಜೊತೆಗಾರರು ಅಥವಾ ಗುಂಪಿನೊಂದಿಗೆ ಪ್ರಯಾಣ.","ask_loc":"ನೀವು ಈಗ ಎಲ್ಲಿದ್ದೀರಿ, ಎಲ್ಲಿಗೆ ಹೋಗಬೇಕು?","ask_loc_gps":"ಲೈವ್ GPS {a} ನಲ್ಲಿ ಸಕ್ರಿಯವಾಗಿದೆ. ನೀವು ಎಲ್ಲಿಗೆ ಹೋಗಬೇಕು?","ask_loc_gps_pending":"ಲೈವ್ GPS ಸ್ಥಳವನ್ನು ಆನ್ ಮಾಡಲಾಗುತ್ತಿದೆ. ನೀವು ಎಲ್ಲಿಗೆ ಹೋಗಬೇಕು?","ask_loc_other":"ಅವರು ಈಗ ಎಲ್ಲಿದ್ದಾರೆ, ಮತ್ತು ಎಲ್ಲಿಗೆ ಹೋಗಬೇಕು?","loc_opt_fmt":"ಆಯ್ಕೆ {n}: {label}.","confirm_loc_q":"ಪಿಕಪ್ {a}. ಗಮ್ಯಸ್ಥಾನ {b}. ಈ ಮಾರ್ಗವನ್ನು ದೃಢೀಕರಿಸುವಿರಾ?","confirm_loc_1":"ಆಯ್ಕೆ 1: ಈ ಮಾರ್ಗವನ್ನು ದೃಢೀಕರಿಸಿ.","confirm_loc_2":"ಆಯ್ಕೆ 2: ರದ್ದುಮಾಡಿ ಅಥವಾ ಸ್ಥಳಗಳನ್ನು ಸರಿಪಡಿಸಿ.","ask_vehicle_q":"ನಿಮ್ಮ ವಾಹನ ಆಯ್ಕೆ ಮಾಡಿ.","veh_opt_1":"ಆಯ್ಕೆ 1: ಬೈಕ್, ಅತಿ ವೇಗದ ಏಕಾಂಗಿ ಸವಾರಿ.","veh_opt_2":"ಆಯ್ಕೆ 2: ಕಾರ್, 4 ಜನರವರೆಗೆ ಎಸಿ ಸೌಕರ್ಯ.","veh_opt_3":"ಆಯ್ಕೆ 3: ಆಟೋ, ನಗರದ ರಿಕ್ಷಾ.","veh_opt_4":"ಆಯ್ಕೆ 4: ಬಸ್, ಕಡಿಮೆ ದರದ ಬಸ್.","opt":"ಆಯ್ಕೆ {n}: {name}, {fare} ರೂಪಾಯಿ, {m} ನಿಮಿಷದಲ್ಲಿ ಬರುತ್ತದೆ.","ask_opt_q":"{veh} ದರದ ಆಯ್ಕೆಯನ್ನು ಆರಿಸಿ, {km} ಕಿಲೋಮೀಟರ್.","ask_opt_back":"ಆಯ್ಕೆ 4: ವಾಹನ ಆಯ್ಕೆಗೆ ಹಿಂತಿರುಗಿ.","ask_book_q":"{name} {veh} ಅನ್ನು {fare} ರೂಪಾಯಿಗೆ ಬುಕ್ ಮಾಡಬೇಕೆ?","book_opt_1":"ಆಯ್ಕೆ 1: ಬುಕಿಂಗ್ ದೃಢೀಕರಿಸಿ.","book_opt_2":"ಆಯ್ಕೆ 2: ರದ್ದುಮಾಡಿ ಮತ್ತು ಹಿಂದೆ ಹೋಗಿ.","driver_q":"ಮಾದರಿ ಚಾಲಕ {d} ನಿಯೋಜಿಸಲಾಗಿದೆ, ವಾಹನ ಸಂಖ್ಯೆ {r}. ನಿಮ್ಮ ಪಿಕಪ್ ಸ್ಥಳವನ್ನು ಚಾಲಕರೊಂದಿಗೆ ಹಂಚಿಕೊಳ್ಳಲೇ?","driver_opt_1":"ಆಯ್ಕೆ 1: ಹೌದು, ಪಿಕಪ್ ಸ್ಥಳ ಹಂಚಿಕೊಳ್ಳಿ.","driver_opt_2":"ಆಯ್ಕೆ 2: ಇಲ್ಲ, ಸ್ಥಳವನ್ನು ಗೌಪ್ಯವಾಗಿಡಿ.","verify_q":"ಚಾಲಕರ ಹೆಸರು {d} ಮತ್ತು ವಾಹನ ಸಂಖ್ಯೆ {r} ಪರಿಶೀಲಿಸಿ. ಅವು ಸರಿಹೊಂದುತ್ತವೆಯೇ?","verify_opt_1":"ಆಯ್ಕೆ 1: ಸರಿಹೊಂದುತ್ತವೆ, ನನ್ನ OTP ತೋರಿಸಿ.","verify_opt_2":"ಆಯ್ಕೆ 2: ಸವಾರಿ ರದ್ದುಮಾಡಿ.","otp":"ನಿಮ್ಮ OTP {o}. ವಾಹನ ಹತ್ತಿದ ನಂತರ ಮಾತ್ರ ಚಾಲಕರಿಗೆ ಹೇಳಿ.","started":"OTP ಪರಿಶೀಲಿಸಲಾಗಿದೆ. ನಿಮ್ಮ ಪ್ರಯಾಣ ಪ್ರಾರಂಭವಾಗಿದೆ.","update":"ಪ್ರಯಾಣದ {p} ಶೇಕಡಾ ಪೂರ್ಣಗೊಂಡಿದೆ.","arrived":"ನೀವು ನಿಮ್ಮ ಗಮ್ಯಸ್ಥಾನ ತಲುಪಿದ್ದೀರಿ. ನಿಮ್ಮ ಒಟ್ಟು ದರ ₹{f}. ದಯವಿಟ್ಟು ಈ ಮೊತ್ತವನ್ನು ಚಾಲಕರಿಗೆ ನಗದು ರೂಪದಲ್ಲಿ ನೀಡಿ.","arrived_opt_1":"ಆಯ್ಕೆ 1: ಮತ್ತೊಂದು ಪ್ರಯಾಣ ಬುಕ್ ಮಾಡಿ.","repeat":"ಕ್ಷಮಿಸಿ, ಅರ್ಥವಾಗಲಿಲ್ಲ. ಆಯ್ಕೆಗಳನ್ನು ಮತ್ತೆ ಕೇಳಿ.","help":"ಎಲ್ಲಾ ಆಯ್ಕೆಗಳು ಮುಗಿದ ನಂತರ ಸಂಖ್ಯೆ ಹೇಳಿ ಅಥವಾ ಬಟನ್ ಒತ್ತಿ.","lang_set":"ಭಾಷೆ ಬದಲಾಯಿಸಲಾಗಿದೆ.","listening_options":"ಆಯ್ಕೆಗಳನ್ನು ಕೇಳಲಾಗುತ್ತಿದೆ...","replay_options":"ಆಯ್ಕೆಗಳನ್ನು ಮತ್ತೆ ಕೇಳಿ","hands_free":"ಹ್ಯಾಂಡ್ಸ್-ಫ್ರೀ ಆಟೋ-ಲಿಸನ್","emergency_112":"ತುರ್ತು 112"},
      ta:{"hello":"வணக்கம்! ஆவாஸ் யாத்ராவுக்கு வரவேற்கிறோம்.","ask_lang_q":"தொடங்க உங்கள் மொழியைத் தேர்ந்தெடுக்கவும்.","ask_lang_more":"விருப்பம் 6: மேலும் இந்திய மொழிகள்.","ask_rider_q":"இன்று யார் பயணம் செய்கிறார்கள்?","rider_opt_1":"விருப்பம் 1: நான் தனியாகப் பயணிக்கிறேன்.","rider_opt_2":"விருப்பம் 2: குடும்பம் அல்லது மூத்த குடிமக்களுக்கான முன்பதிவு.","rider_opt_3":"விருப்பம் 3: துணை அல்லது குழுவுடன் பயணம்.","ask_loc":"நீங்கள் இப்போது எங்கே இருக்கிறீர்கள், எங்கே செல்ல வேண்டும்?","ask_loc_gps":"நேரலை GPS {a} இடத்தில் இயக்கப்பட்டது. நீங்கள் எங்கே செல்ல வேண்டும்?","ask_loc_gps_pending":"நேரலை GPS இடம் இயக்கப்படுகிறது. நீங்கள் எங்கே செல்ல வேண்டும்?","ask_loc_other":"அவர்கள் இப்போது எங்கே இருக்கிறார்கள், எங்கே செல்ல வேண்டும்?","loc_opt_fmt":"விருப்பம் {n}: {label}.","confirm_loc_q":"பிக்அப் {a}. சேருமிடம் {b}. இந்த வழியை உறுதிப்படுத்தவா?","confirm_loc_1":"விருப்பம் 1: வழியை உறுதிப்படுத்து.","confirm_loc_2":"விருப்பம் 2: ரத்து அல்லது இடங்களைத் திருத்து.","ask_vehicle_q":"உங்கள் வாகனத்தைத் தேர்ந்தெடுங்கள்.","veh_opt_1":"விருப்பம் 1: பைக், விரைவான தனிப் பயணம்.","veh_opt_2":"விருப்பம் 2: கார், 4 பேர் வரை ஏசி வசதி.","veh_opt_3":"விருப்பம் 3: ஆட்டோ, நகர ரிக்ஷா.","veh_opt_4":"விருப்பம் 4: பஸ், குறைந்த கட்டணப் பகிர்வு பேருந்து.","opt":"விருப்பம் {n}: {name}, {fare} ரூபாய், {m} நிமிடத்தில் வரும்.","ask_opt_q":"{veh} கட்டண விருப்பத்தைத் தேர்ந்தெடுக்கவும், {km} கிலோமீட்டர்.","ask_opt_back":"விருப்பம் 4: வாகனத் தேர்வுக்குத் திரும்பு.","ask_book_q":"{name} {veh} வாகனத்தை {fare} ரூபாய்க்கு முன்பதிவு செய்யவா?","book_opt_1":"விருப்பம் 1: முன்பதிவை உறுதிப்படுத்து.","book_opt_2":"விருப்பம் 2: ரத்து செய்து பின்செல்.","driver_q":"மாதிரி ஓட்டுநர் {d} நியமிக்கப்பட்டுள்ளார், வாகன எண் {r}. உங்கள் பிக்அப் இடத்தை ஓட்டுநருடன் பகிரலாமா?","driver_opt_1":"விருப்பம் 1: ஆம், பிக்அப் இடத்தைப் பகிர்.","driver_opt_2":"விருப்பம் 2: இல்லை, தனிப்பட்டதாக வைத்திரு.","verify_q":"ஓட்டுநர் பெயர் {d} மற்றும் வாகன எண் {r} ஆகியவற்றைச் சரிபார்க்கவும். அவை பொருந்துகின்றனவா?","verify_opt_1":"விருப்பம் 1: பொருந்துகின்றன, என் OTP காட்டு.","verify_opt_2":"விருப்பம் 2: பயணத்தை ரத்து செய்.","otp":"உங்கள் OTP {o}. வாகனத்தில் ஏறிய பிறகே ஓட்டுநரிடம் சொல்லுங்கள்.","started":"OTP சரிபார்க்கப்பட்டது. உங்கள் பயணம் தொடங்கியது.","update":"பயணத்தின் {p} சதவீதம் முடிந்தது.","arrived":"நீங்கள் சேருமிடத்தை அடைந்துவிட்டீர்கள். மொத்தக் கட்டணம் ₹{f}. தயவுசெய்து இந்தத் தொகையை ஓட்டுநரிடம் ரொக்கமாகச் செலுத்துங்கள்.","arrived_opt_1":"விருப்பம் 1: மற்றொரு பயணம் முன்பதிவு செய்.","repeat":"மன்னிக்கவும், புரியவில்லை. விருப்பங்களை மீண்டும் படிக்கிறேன்.","help":"அனைத்து விருப்பங்களும் முடிந்த பிறகு எண்ணைச் சொல்லுங்கள் அல்லது பொத்தானை அழுத்துங்கள்.","lang_set":"மொழி மாற்றப்பட்டது.","listening_options":"விருப்பங்கள் கேட்கப்படுகின்றன...","replay_options":"விருப்பங்களை மீண்டும் கேள்","hands_free":"ஹேண்ட்ஸ்-ஃப்ரீ ஆட்டோ-லிசன்","emergency_112":"அவசரம் 112"},
      te:{"hello":"నమస్కారం! ఆవాజ్ యాత్రాకు స్వాగతం.","ask_lang_q":"ప్రారంభించడానికి దయచేసి మీ భాషను ఎంచుకోండి.","ask_lang_more":"ఎంపిక 6: మరిన్ని భారతీయ భాషలు.","ask_rider_q":"ఈ రోజు ఎవరు ప్రయాణిస్తున్నారు?","rider_opt_1":"ఎంపిక 1: నేను ఒంటరిగా ప్రయాణిస్తున్నాను.","rider_opt_2":"ఎంపిక 2: కుటుంబం లేదా వృద్ధుల కోసం బుకింగ్.","rider_opt_3":"ఎంపిక 3: తోడుగా లేదా బృందంతో ప్రయాణం.","ask_loc":"మీరు ఇప్పుడు ఎక్కడ ఉన్నారో, ఎక్కడికి వెళ్లాలనుకుంటున్నారు?","ask_loc_gps":"లైవ్ GPS {a} వద్ద ఆన్ అయింది. మీరు ఎక్కడికి వెళ్లాలి?","ask_loc_gps_pending":"లైవ్ GPS లొకేషన్ ఆన్ అవుతోంది. మీరు ఎక్కడికి వెళ్లాలి?","ask_loc_other":"వారు ఇప్పుడు ఎక్కడ ఉన్నారు, మరియు ఎక్కడికి వెళ్లాలి?","loc_opt_fmt":"ఎంపిక {n}: {label}.","confirm_loc_q":"పికప్ {a}. గమ్యం {b}. ఈ రూట్‌ను నిర్ధారించాలా?","confirm_loc_1":"ఎంపిక 1: రూట్‌ను నిర్ధారించండి.","confirm_loc_2":"ఎంపిక 2: రద్దు లేదా స్థలాలను సరిదిద్దండి.","ask_vehicle_q":"మీ వాహనాన్ని ఎంచుకోండి.","veh_opt_1":"ఎంపిక 1: బైక్, వేగవంతమైన ఒంటరి ప్రయాణం.","veh_opt_2":"ఎంపిక 2: కారు, 4 గురి వరకు ఏసీ సౌకర్యం.","veh_opt_3":"ఎంపిక 3: ఆటో, నగర రిక్షా.","veh_opt_4":"ఎంపిక 4: బస్సు, తక్కువ ఛార్జీ భాగస్వామ్య బస్సు.","opt":"ఎంపిక {n}: {name}, {fare} రూపాయలు, {m} నిమిషాల్లో వస్తుంది.","ask_opt_q":"{veh} కోసం ఛార్జీ ఎంపిక చేయండి, {km} కిలోమీటర్లు.","ask_opt_back":"ఎంపిక 4: వాహన ఎంపికకు తిరిగి వెళ్ళండి.","ask_book_q":"{name} {veh} ను {fare} రూపాయలకు బుక్ చేయాలా?","book_opt_1":"ఎంపిక 1: బుకింగ్ నిర్ధారించండి.","book_opt_2":"ఎంపిక 2: రద్దు చేసి వెనక్కి వెళ్లండి.","driver_q":"నమూనా డ్రైవర్ {d} కేటాయించబడ్డారు, వాహన నంబర్ {r}. మీ పికప్ లొకేషన్‌ను డ్రైవర్‌తో పంచుకోవచ్చా?","driver_opt_1":"ఎంపిక 1: అవును, పికప్ లొకేషన్ పంచుకోండి.","driver_opt_2":"ఎంపిక 2: కాదు, లొకేషన్ గోప్యంగా ఉంచండి.","verify_q":"డ్రైవర్ పేరు {d} మరియు వాహన నంబర్ {r} సరిచూడండి. అవి సరిపోయాయా?","verify_opt_1":"ఎంపిక 1: సరిపోయాయి, నా OTP చూపించు.","verify_opt_2":"ఎంపిక 2: రైడ్ రద్దు చేయండి.","otp":"మీ OTP {o}. వాహనం ఎక్కిన తర్వాతే డ్రైవర్కు చెప్పండి.","started":"OTP ధృవీకరించబడింది. మీ ప్రయాణం మొదలైంది.","update":"ప్రయాణంలో {p} శాతం పూర్తయింది.","arrived":"మీరు గమ్యస్థానానికి చేరుకున్నారు. మీ మొత్తం ఛార్జీ ₹{f}. దయచేసి ఈ మొత్తాన్ని డ్రైవర్కు నగదుగా చెల్లండి.","arrived_opt_1":"ఎంపిక 1: మరొక ప్రయాణం బుక్ చేయండి.","repeat":"క్షమించండి, అర్థం కాలేదు. ఎంపికలను మళ్లీ చదువుతున్నాను.","help":"అన్ని ఎంపికలు పూర్తయిన తర్వాత సంఖ్య చెప్పండి లేదా బటన్ నొక్కండి.","lang_set":"భాష మార్చబడింది.","listening_options":"ఎంపికలు వింటున్నాము...","replay_options":"ఎంపికలను మళ్లీ వినండి","hands_free":"హ్యాండ్స్-ఫ్రీ ఆటో-లిజన్","emergency_112":"అత్యవసర 112"},
      ml:{"hello":"നമസ്കാരം! ആവാസ് യാത്രയിലേക്ക് സ്വാഗതം.","ask_lang_q":"തുടങ്ങാൻ നിങ്ങളുടെ ഭാഷ തിരഞ്ഞെടുക്കുക.","ask_lang_more":"ഓപ്ഷൻ 6: കൂടുതൽ ഇന്ത്യൻ ഭാഷകൾ.","ask_rider_q":"ഇന്ന് ആരാണ് യാത്ര ചെയ്യുന്നത്?","rider_opt_1":"ഓപ്ഷൻ 1: ഞാൻ ഒറ്റയ്ക്ക് യാത്ര ചെയ്യുന്നു.","rider_opt_2":"ഓപ്ഷൻ 2: കുടുംബത്തിനോ മുതിർന്നവർക്കോ ബുക്കിംഗ്.","rider_opt_3":"ഓപ്ഷൻ 3: സുഹൃത്തിനോടോ സംഘത്തോടോ യാത്ര.","ask_loc":"നിങ്ങൾ ഇപ്പോൾ എവിടെയാണ്, എവിടേക്കാണ് പോകേണ്ടത്?","ask_loc_gps":"ലൈവ് GPS {a} എന്ന സ്ഥലത്ത് സജീവമാണ്. നിങ്ങൾക്ക് എവിടേക്കാണ് പോകേണ്ടത്?","ask_loc_gps_pending":"ലൈവ് GPS ഓൺ ചെയ്യുന്നു. നിങ്ങൾക്ക് എവിടേക്കാണ് പോകേണ്ടത്?","ask_loc_other":"അവർ ഇപ്പോൾ എവിടെയാണ്, എവിടേക്കാണ് പോകേണ്ടത്?","loc_opt_fmt":"ഓപ്ഷൻ {n}: {label}.","confirm_loc_q":"പിക്കപ്പ് {a}. ലക്ഷ്യസ്ഥാനം {b}. ഈ റൂട്ട് സ്ഥിരീകരിക്കണോ?","confirm_loc_1":"ഓപ്ഷൻ 1: റൂട്ട് സ്ഥിരീകരിക്കുക.","confirm_loc_2":"ഓപ്ഷൻ 2: റദ്ദാക്കുക അല്ലെങ്കിൽ തിരുത്തുക.","ask_vehicle_q":"നിങ്ങളുടെ വാഹനം തിരഞ്ഞെടുക്കുക.","veh_opt_1":"ഓപ്ഷൻ 1: ബൈക്ക്, വേഗതയേറിയ യാത്ര.","veh_opt_2":"ഓപ്ഷൻ 2: കാർ, 4 പേർക്കുള്ള എസി സൗകര്യം.","veh_opt_3":"ഓപ്ഷൻ 3: ഓട്ടോ, സിറ്റി റിക്ഷ.","veh_opt_4":"ഓപ്ഷൻ 4: ബസ്, കുറഞ്ഞ നിരക്കിൽ ബസ്.","opt":"ഓപ്ഷൻ {n}: {name}, {fare} രൂപ, {m} മിനിറ്റിൽ എത്തും.","ask_opt_q":"{veh} നിരക്ക് തിരഞ്ഞെടുക്കുക, {km} കിലോമീറ്റർ.","ask_opt_back":"ഓപ്ഷൻ 4: വാഹന തിരഞ്ഞെടുപ്പിലേക്ക് തിരികെ പോകുക.","ask_book_q":"{name} {veh} {fare} രൂപയ്ക്ക് ബുക്ക് ചെയ്യണോ?","book_opt_1":"ഓപ്ഷൻ 1: ബുക്കിംഗ് സ്ഥിരീകരിക്കുക.","book_opt_2":"ഓപ്ഷൻ 2: റദ്ദാക്കി തിരികെ പോകുക.","driver_q":"മാതൃകാ ഡ്രൈവർ {d}, വാഹന നമ്പർ {r}. പിക്കപ്പ് ലൊക്കേഷൻ ഡ്രൈവറുമായി പങ്കിടട്ടെ?","driver_opt_1":"ഓപ്ഷൻ 1: അതെ, ലൊക്കേഷൻ പങ്കിടുക.","driver_opt_2":"ഓപ്ഷൻ 2: വേണ്ട, സ്വകാര്യമായി സൂക്ഷിക്കുക.","verify_q":"ഡ്രൈവർ {d}, വാഹന നമ്പർ {r} എന്നിവ പരിശോധിക്കുക. ശരിയാണോ?","verify_opt_1":"ഓപ്ഷൻ 1: ശരിയാണ്, എന്റെ OTP കാണിക്കുക.","verify_opt_2":"ഓപ്ഷൻ 2: യാത്ര റദ്ദാക്കുക.","otp":"നിങ്ങളുടെ OTP {o} ആണ്. വാഹനത്തിൽ കയറിയ ശേഷം മാത്രം പറയുക.","started":"OTP സ്ഥിരീകരിച്ചു. യാത്ര ആരംഭിച്ചു.","update":"യാത്രയുടെ {p} ശതമാനം പൂർത്തിയായി.","arrived":"നിങ്ങൾ ലക്ഷ്യസ്ഥാനത്ത് എത്തി. ആകെ നിരക്ക് ₹{f}. പണം ഡ്രൈവർക്ക് നൽകുക.","arrived_opt_1":"ഓപ്ഷൻ 1: മറ്റൊരു യാത്ര ബുക്ക് ചെയ്യുക.","repeat":"ക്ഷമിക്കണം, മനസ്സിലായില്ല. ഓപ്ഷനുകൾ വീണ്ടും വായിക്കാം.","help":"എല്ലാ ഓപ്ഷനുകളും കേട്ട ശേഷം നമ്പർ പറയുക അല്ലെങ്കിൽ ബട്ടൺ അമർത്തുക.","lang_set":"ഭാഷ മാറ്റി.","listening_options":"ഓപ്ഷനുകൾ കേൾക്കുന്നു...","replay_options":"ഓപ്ഷനുകൾ വീണ്ടും കേൾക്കുക","hands_free":"ഹാൻഡ്സ്-ഫ്രീ ഓട്ടോ-ലിസൺ","emergency_112":"അടിയന്തരം 112"},
      bn:{"hello":"নমস্কার! আওয়াজ যাত্রায় স্বাগতম।","ask_lang_q":"শুরু করতে আপনার ভাষা নির্বাচন করুন।","ask_lang_more":"বিকল্প ৬: আরও ভারতীয় ভাষা।","ask_rider_q":"আজ কে যাত্রা করছেন?","rider_opt_1":"বিকল্প ১: আমি একা যাচ্ছি।","rider_opt_2":"বিকল্প ২: পরিবার বা প্রবীণদের জন্য বুকিং।","rider_opt_3":"বিকল্প ৩: সঙ্গী বা দলের সাথে যাত্রা।","ask_loc":"আপনি এখন কোথায় আছেন এবং কোথায় যেতে চান?","ask_loc_gps":"লাইভ GPS {a}-তে চালু হয়েছে। আপনি কোথায় যেতে চান?","ask_loc_gps_pending":"লাইভ GPS চালু হচ্ছে। আপনি কোথায় যেতে চান?","ask_loc_other":"তাঁরা এখন কোথায় আছেন এবং কোথায় যাবেন?","loc_opt_fmt":"বিকল্প {n}: {label}।","confirm_loc_q":"পিকআপ {a} এবং গন্তব্য {b}। রুটটি নিশ্চিত করবেন?","confirm_loc_1":"বিকল্প ১: রুট নিশ্চিত করুন।","confirm_loc_2":"বিকল্প ২: বাতিল বা সংশোধন করুন।","ask_vehicle_q":"আপনার বাহন বেছে নিন।","veh_opt_1":"বিকল্প ১: বাইক, দ্রুত একক যাত্রা।","veh_opt_2":"বিকল্প ২: কার, ৪ জন পর্যন্ত এসি সুবিধা।","veh_opt_3":"বিকল্প ৩: অটো, শহরের রিকশা।","veh_opt_4":"বিকল্প ৪: বাস, সবচেয়ে কম ভাড়ায় শেয়ার্ড বাস।","opt":"বিকল্প {n}: {name}, {fare} টাকা, {m} মিনিটে পৌঁছাবে।","ask_opt_q":"{veh}-এর ভাড়া বেছে নিন, {km} কিলোমিটার।","ask_opt_back":"বিকল্প ৪: বাহন নির্বাচনে ফিরে যান।","ask_book_q":"{name} {veh} {fare} টাকায় বুক করবেন?","book_opt_1":"বিকল্প ১: বুকিং নিশ্চিত করুন।","book_opt_2":"বিকল্প ২: বাতিল করে ফিরে যান।","driver_q":"নমুনা ড্রাইভার {d}, গাড়ির নম্বর {r}। পিকআপ লোকেশন কি ড্রাইভারের সাথে শেয়ার করব?","driver_opt_1":"বিকল্প ১: হ্যাঁ, লোকেশন শেয়ার করুন।","driver_opt_2":"বিকল্প ২: না, গোপন রাখুন।","verify_q":"ড্রাইভার {d} ও গাড়ির নম্বর {r} মিলিয়ে নিন। সব ঠিক আছে?","verify_opt_1":"বিকল্প ১: ঠিক আছে, আমার OTP দেখান।","verify_opt_2":"বিকল্প ২: যাত্রা বাতিল করুন।","otp":"আপনার OTP {o}। গাড়িতে ওঠার পর ড্রাইভারকে বলুন।","started":"OTP যাচাই হয়েছে। যাত্রা শুরু হয়েছে।","update":"যাত্রার {p} শতাংশ সম্পন্ন হয়েছে।","arrived":"আপনি গন্তব্যে পৌঁছেছেন। মোট ভাড়া ₹{f}। অনুগ্রহ করে নগদ অর্থ দিন।","arrived_opt_1":"বিকল্প ১: আরেকটি যাত্রা বুক করুন।","repeat":"দুঃখিত, বুঝতে পারিনি। বিকল্পগুলো আবার শোনাচ্ছি।","help":"সব বিকল্প শোনার পর নম্বর বলুন বা বোতামে চাপ দিন।","lang_set":"ভাষা পরিবর্তন হয়েছে।","listening_options":"বিকল্পগুলো শোনা হচ্ছে...","replay_options":"আবার বিকল্প শুনুন","hands_free":"হ্যান্ডস-ফ্রি অটো-লিসেন","emergency_112":"জরুরি ১১২"},
      mr:{"hello":"नमस्कार! आवाज यात्रामध्ये आपले स्वागत आहे.","ask_lang_q":"सुरू करण्यासाठी कृपया तुमची भाषा निवडा.","ask_lang_more":"पर्याय ६: आणखी भारतीय भाषा.","ask_rider_q":"आज कोण प्रवास करत आहे?","rider_opt_1":"पर्याय १: मी एकटा प्रवास करत आहे.","rider_opt_2":"पर्याय २: कुटुंब किंवा ज्येष्ठ नागरिकांसाठी बुकिंग.","rider_opt_3":"पर्याय ३: सोबती किंवा गटासह प्रवास.","ask_loc":"तुम्ही आत्ता कुठे आहात आणि तुम्हाला कुठे जायचे आहे?","ask_loc_gps":"लाइव्ह GPS {a} येथे सुरू आहे. तुम्हाला कुठे जायचे आहे?","ask_loc_gps_pending":"लाइव्ह GPS सुरू होत आहे. तुम्हाला कुठे जायचे आहे?","ask_loc_other":"ते आत्ता कुठे आहेत आणि त्यांना कुठे जायचे आहे?","loc_opt_fmt":"पर्याय {n}: {label}.","confirm_loc_q":"पिकअप {a} आणि गंतव्य {b} आहे. हा मार्ग निश्चित करायचा का?","confirm_loc_1":"पर्याय १: मार्ग निश्चित करा.","confirm_loc_2":"पर्याय २: रद्द किंवा दुरुस्त करा.","ask_vehicle_q":"तुमचे वाहन निवडा.","veh_opt_1":"पर्याय १: बाईक, जलद एकटा प्रवास.","veh_opt_2":"पर्याय २: कार, ४ जणांपर्यंत एसी सोय.","veh_opt_3":"पर्याय ३: ऑटो, शहर रिक्षा.","veh_opt_4":"पर्याय ४: बस, सर्वात कमी दराची बस.","opt":"पर्याय {n}: {name}, {fare} रुपये, {m} मिनिटांत येईल.","ask_opt_q":"{veh} साठी भाडे पर्याय निवडा, {km} किलोमीटर.","ask_opt_back":"पर्याय ४: वाहन निवडीकडे परत जा.","ask_book_q":"{name} {veh} {fare} रुपयांना बुक करायचे का?","book_opt_1":"पर्याय १: बुकिंग निश्चित करा.","book_opt_2":"पर्याय २: रद्द करून मागे जा.","driver_q":"नमुना ड्रायव्हर {d}, गाडी क्रमांक {r}. पिकअप लोकेशन ड्रायव्हरसोबत शेअर करू का?","driver_opt_1":"पर्याय १: होय, लोकेशन शेअर करा.","driver_opt_2":"पर्याय २: नाही, खाजगी ठेवा.","verify_q":"ड्रायव्हर {d} आणि गाडी क्रमांक {r} तपासा. ते जुळतात का?","verify_opt_1":"पर्याय १: जुळतात, माझा OTP दाखवा.","verify_opt_2":"पर्याय २: प्रवास रद्द करा.","otp":"तुमचा OTP {o} आहे. गाडीत बसल्यानंतरच ड्रायव्हरला सांगा.","started":"OTP तपासला गेला. तुमचा प्रवास सुरू झाला आहे.","update":"प्रवासाचा {p} टक्के भाग पूर्ण झाला आहे.","arrived":"तुम्ही पोहोचला आहात. एकूण भाडे ₹{f} आहे. कृपया रोख पैसे द्या.","arrived_opt_1":"पर्याय १: दुसरा प्रवास बुक करा.","repeat":"माफ करा, समजले नाही. मी पर्याय पुन्हा वाचतो.","help":"सर्व पर्याय ऐकल्यावर क्रमांक सांगा किंवा बटण दाबा.","lang_set":"भाषा बदलली आहे.","listening_options":"पर्याय ऐकले जात आहेत...","replay_options":"पर्याय पुन्हा ऐका","hands_free":"हँड्स-फ्री ऑटो-लिसन","emergency_112":"आणीबाणी 112"},
      gu:{"hello":"નમસ્તે! અવાજ યાત્રામાં આપનું સ્વાગત છે.","ask_lang_q":"શરૂ કરવા માટે કૃપા કરીને તમારી ભાષા પસંદ કરો.","ask_lang_more":"વિકલ્પ ૬: વધુ ભારતીય ભાષાઓ.","ask_rider_q":"આજે કોણ મુસાફરી કરી રહ્યું છે?","rider_opt_1":"વિકલ્પ ૧: હું એકલો મુસાફરી કરું છું.","rider_opt_2":"વિકલ્પ ૨: પરિવાર અથવા વડીલો માટે બુકિંગ.","rider_opt_3":"વિકલ્પ ૩: સાથી અથવા જૂથ સાથે મુસાફરી.","ask_loc":"તમે અત્યારે ક્યાં છો અને ક્યાં જવા માંગો છો?","ask_loc_gps":"લાઇવ GPS {a} પર ચાલુ છે. તમારે ક્યાં જવું છે?","ask_loc_gps_pending":"લાઇવ GPS ચાલુ થઈ રહ્યું છે. તમારે ક્યાં જવું છે?","ask_loc_other":"તેઓ અત્યારે ક્યાં છે અને તેમને ક્યાં જવું છે?","loc_opt_fmt":"વિકલ્પ {n}: {label}.","confirm_loc_q":"પિકઅપ {a} અને ગંતવ્ય {b} છે. શું આ રૂટની પુષ્ટિ કરવી છે?","confirm_loc_1":"વિકલ્પ ૧: રૂટની પુષ્ટિ કરો.","confirm_loc_2":"વિકલ્પ ૨: રદ કરો અથવા સુધારો.","ask_vehicle_q":"તમારું વાહન પસંદ કરો.","veh_opt_1":"વિકલ્પ ૧: બાઇક, ઝડપી એકલ સવારી.","veh_opt_2":"વિકલ્પ ૨: કાર, ૪ લોકો માટે એસી સુવિધા.","veh_opt_3":"વિકલ્પ ૩: ઓટો, શહેરની રિક્ષા.","veh_opt_4":"વિકલ્પ ૪: બસ, સૌથી ઓછા ભાડાની બસ.","opt":"વિકલ્પ {n}: {name}, {fare} રૂપિયા, {m} મિનિટમાં આવશે.","ask_opt_q":"{veh} માટે ભાડાનો વિકલ્પ પસંદ કરો, {km} કિલોમીટર.","ask_opt_back":"વિકલ્પ ૪: વાહન પસંદગી પર પાછા જાઓ.","ask_book_q":"{name} {veh} {fare} રૂપિયામાં બુક કરવું છે?","book_opt_1":"વિકલ્પ ૧: બુકિંગની પુષ્ટિ કરો.","book_opt_2":"વિકલ્પ ૨: રદ કરીને પાછા જાઓ.","driver_q":"નમૂના ડ્રાઇવર {d}, વાહન નંબર {r}. શું પિકઅપ લોકેશન ડ્રાઇવરને મોકલું?","driver_opt_1":"વિકલ્પ ૧: હા, લોકેશન શેર કરો.","driver_opt_2":"વિકલ્પ ૨: ના, ખાનગી રાખો.","verify_q":"ડ્રાઇવર {d} અને વાહન નંબર {r} તપાસો. શું તે બરાબર છે?","verify_opt_1":"વિકલ્પ ૧: બરાબર છે, મારો OTP બતાવો.","verify_opt_2":"વિકલ્પ ૨: રાઇડ રદ કરો.","otp":"તમારો OTP {o} છે. વાહનમાં બેઠા પછી જ ડ્રાઇવરને જણાવો.","started":"OTP ચકાસાયો. તમારી મુસાફરી શરૂ થઈ છે.","update":"મુસાફરીનો {p} ટકા ભાગ પૂર્ણ થયો છે.","arrived":"તમે પહોંચી ગયા છો. કુલ ભાડું ₹{f} છે. કૃપા કરીને રોકડ ચૂકવો.","arrived_opt_1":"વિકલ્પ ૧: બીજી મુસાફરી બુક કરો.","repeat":"માફ કરશો, સમજાયું નહીં. હું વિકલ્પો ફરીથી વાંચું છું.","help":"બધા વિકલ્પો પૂરા થયા પછી નંબર બોલો અથવા બટન દબાવો.","lang_set":"ભાષા બદલાઈ ગઈ છે.","listening_options":"વિકલ્પો સાંભળી રહ્યા છીએ...","replay_options":"વિકલ્પો ફરીથી સાંભળો","hands_free":"હેન્ડ્સ-ફ્રી ઓટો-લિસન","emergency_112":"ઇમરજન્સી 112"},
      pa:{"hello":"ਸਤ ਸ੍ਰੀ ਅਕਾਲ! ਆਵਾਜ਼ ਯਾਤਰਾ ਵਿੱਚ ਤੁਹਾਡਾ ਸੁਆਗਤ ਹੈ।","ask_lang_q":"ਸ਼ੁਰੂ ਕਰਨ ਲਈ ਕਿਰਪਾ ਕਰਕੇ ਆਪਣੀ ਭਾਸ਼ਾ ਚੁਣੋ।","ask_lang_more":"ਵਿਕਲਪ 6: ਹੋਰ ਭਾਰਤੀ ਭਾਸ਼ਾਵਾਂ।","ask_rider_q":"ਅੱਜ ਕੌਣ ਸਫ਼ਰ ਕਰ ਰਿਹਾ ਹੈ?","rider_opt_1":"ਵਿਕਲਪ 1: ਮੈਂ ਇਕੱਲਾ ਸਫ਼ਰ ਕਰ ਰਿਹਾ ਹਾਂ।","rider_opt_2":"ਵਿਕਲਪ 2: ਪਰਿਵਾਰ ਜਾਂ ਬਜ਼ੁਰਗਾਂ ਲਈ ਬੁਕਿੰਗ।","rider_opt_3":"ਵਿਕਲਪ 3: ਸਾਥੀ ਜਾਂ ਸਮੂਹ ਨਾਲ ਸਫ਼ਰ।","ask_loc":"ਤੁਸੀਂ ਹੁਣ ਕਿੱਥੇ ਹੋ ਅਤੇ ਕਿੱਥੇ ਜਾਣਾ ਚਾਹੁੰਦੇ ਹੋ?","ask_loc_gps":"ਲਾਈਵ GPS {a} ਤੇ ਚਾਲੂ ਹੈ। ਤੁਸੀਂ ਕਿੱਥੇ ਜਾਣਾ ਚਾਹੁੰਦੇ ਹੋ?","ask_loc_gps_pending":"ਲਾਈਵ GPS ਚਾਲੂ ਹੋ ਰਿਹਾ ਹੈ। ਤੁਸੀਂ ਕਿੱਥੇ ਜਾਣਾ ਚਾਹੁੰਦੇ ਹੋ?","ask_loc_other":"ਉਹ ਹੁਣ ਕਿੱਥੇ ਹਨ ਅਤੇ ਕਿੱਥੇ ਜਾਣਾ ਹੈ?","loc_opt_fmt":"ਵਿਕਲਪ {n}: {label}।","confirm_loc_q":"ਪਿਕਅੱਪ {a} ਅਤੇ ਮੰਜ਼ਿਲ {b} ਹੈ। ਕੀ ਇਸ ਰਸਤੇ ਦੀ ਪੁਸ਼ਟੀ ਕਰੀਏ?","confirm_loc_1":"ਵਿਕਲਪ 1: ਰਸਤੇ ਦੀ ਪੁਸ਼ਟੀ ਕਰੋ।","confirm_loc_2":"ਵਿਕਲਪ 2: ਰੱਦ ਕਰੋ ਜਾਂ ਠੀਕ ਕਰੋ।","ask_vehicle_q":"ਆਪਣਾ ਵਾਹਨ ਚੁਣੋ।","veh_opt_1":"ਵਿਕਲਪ 1: ਬਾਈਕ, ਸਭ ਤੋਂ ਤੇਜ਼ ਸਵਾਰੀ।","veh_opt_2":"ਵਿਕਲਪ 2: ਕਾਰ, 4 ਲੋਕਾਂ ਲਈ ਏਸੀ ਸਹੂਲਤ।","veh_opt_3":"ਵਿਕਲਪ 3: ਆਟੋ, ਸ਼ਹਿਰੀ ਰਿਕਸ਼ਾ।","veh_opt_4":"ਵਿਕਲਪ 4: ਬੱਸ, ਸਭ ਤੋਂ ਘੱਟ ਕਿਰਾਇਆ।","opt":"ਵਿਕਲਪ {n}: {name}, {fare} ਰੁਪਏ, {m} ਮਿੰਟਾਂ ਵਿੱਚ ਆਵੇਗਾ।","ask_opt_q":"{veh} ਲਈ ਕਿਰਾਇਆ ਚੁਣੋ, {km} ਕਿਲੋਮੀਟਰ।","ask_opt_back":"ਵਿਕਲਪ 4: ਵਾਹਨ ਚੋਣ ਤੇ ਵਾਪਸ ਜਾਓ।","ask_book_q":"{name} {veh} ਨੂੰ {fare} ਰੁਪਏ ਵਿੱਚ ਬੁੱਕ ਕਰੀਏ?","book_opt_1":"ਵਿਕਲਪ 1: ਬੁਕਿੰਗ ਦੀ ਪੁਸ਼ਟੀ ਕਰੋ।","book_opt_2":"ਵਿਕਲਪ 2: ਰੱਦ ਕਰਕੇ ਵਾਪਸ ਜਾਓ।","driver_q":"ਨਮੂਨਾ ਡਰਾਈਵਰ {d}, ਗੱਡੀ ਨੰਬਰ {r}। ਕੀ ਪਿਕਅੱਪ ਲੋਕੇਸ਼ਨ ਸਾਂਝੀ ਕਰੀਏ?","driver_opt_1":"ਵਿਕਲਪ 1: ਹਾਂ, ਲੋਕੇਸ਼ਨ ਸਾਂਝੀ ਕਰੋ।","driver_opt_2":"ਵਿਕਲਪ 2: ਨਹੀਂ, ਨਿੱਜੀ ਰੱਖੋ।","verify_q":"ਡਰਾਈਵਰ {d} ਅਤੇ ਗੱਡੀ ਨੰਬਰ {r} ਦੀ ਜਾਂਚ ਕਰੋ। ਕੀ ਇਹ ਮੇਲ ਖਾਂਦੇ ਹਨ?","verify_opt_1":"ਵਿਕਲਪ 1: ਮੇਲ ਖਾਂਦੇ ਹਨ, OTP ਦਿਖਾਓ।","verify_opt_2":"ਵਿਕਲਪ 2: ਰਾਈਡ ਰੱਦ ਕਰੋ।","otp":"ਤੁਹਾਡਾ OTP {o} ਹੈ। ਗੱਡੀ ਵਿੱਚ ਬੈਠਣ ਤੋਂ ਬਾਅਦ ਹੀ ਦੱਸੋ।","started":"OTP ਤਸਦੀਕ ਹੋ ਗਿਆ। ਤੁਹਾਡਾ ਸਫ਼ਰ ਸ਼ੁਰੂ ਹੋ ਗਿਆ ਹੈ।","update":"ਸਫ਼ਰ ਦਾ {p} ਪ੍ਰਤੀਸ਼ਤ ਪੂਰਾ ਹੋ ਗਿਆ ਹੈ।","arrived":"ਤੁਸੀਂ ਮੰਜ਼ਿਲ ਤੇ ਪਹੁੰਚ ਗਏ ਹੋ। ਕੁੱਲ ਕਿਰਾਇਆ ₹{f} ਨਕਦ ਦਿਓ।","arrived_opt_1":"ਵਿਕਲਪ 1: ਇੱਕ ਹੋਰ ਸਫ਼ਰ ਬੁੱਕ ਕਰੋ।","repeat":"ਮਾਫ਼ ਕਰਨਾ, ਸਮਝ ਨਹੀਂ ਆਇਆ। ਵਿਕਲਪ ਦੁਬਾਰਾ ਸੁਣੋ।","help":"ਸਾਰੇ ਵਿਕਲਪ ਸੁਣਨ ਤੋਂ ਬਾਅਦ ਨੰਬਰ ਬੋਲੋ ਜਾਂ ਬਟਨ ਦਬਾਓ।","lang_set":"ਭਾਸ਼ਾ ਬਦਲ ਦਿੱਤੀ ਗਈ ਹੈ।","listening_options":"ਵਿਕਲਪ ਸੁਣੇ ਜਾ ਰਹੇ ਹਨ...","replay_options":"ਵਿਕਲਪ ਦੁਬਾਰਾ ਸੁਣੋ","hands_free":"ਹੈਂਡਸ-ਫ੍ਰੀ ਆਟੋ-ਲਿਸਨ","emergency_112":"ਐਮਰਜੈਂਸੀ 112"},
      ur:{"hello":"آداب! آواز یاترا میں خوش آمدید۔","ask_lang_q":"شروع کرنے کے لیے براہ کرم اپنی زبان منتخب کریں۔","ask_lang_more":"آپشن 6: مزید ہندوستانی زبانیں۔","ask_rider_q":"آج کون سفر کر رہا ہے؟","rider_opt_1":"آپشن 1: میں اکیلا سفر کر رہا ہوں۔","rider_opt_2":"آپشن 2: خاندان یا بزرگوں کے لیے بکنگ۔","rider_opt_3":"آپشن 3: ساتھی یا گروپ کے ساتھ سفر۔","ask_loc":"آپ ابھی کہاں ہیں اور کہاں جانا چاہتے ہیں؟","ask_loc_gps":"لائیو GPS {a} پر فعال ہے۔ آپ کہاں جانا چاہتے ہیں؟","ask_loc_gps_pending":"لائیو GPS آن ہو رہا ہے۔ آپ کہاں جانا چاہتے ہیں؟","ask_loc_other":"وہ ابھی کہاں ہیں اور انہیں کہاں جانا ہے؟","loc_opt_fmt":"آپشن {n}: {label}۔","confirm_loc_q":"پک اپ {a} اور منزل {b} ہے۔ کیا اس روٹ کی تصدیق کریں؟","confirm_loc_1":"آپشن 1: روٹ کی تصدیق کریں۔","confirm_loc_2":"آپشن 2: منسوخ یا درست کریں۔","ask_vehicle_q":"اپنی گاڑی منتخب کریں۔","veh_opt_1":"آپشن 1: بائیک، تیز ترین سواری۔","veh_opt_2":"آپشن 2: کار، 4 افراد کے لیے اے سی سہولت۔","veh_opt_3":"آپشن 3: آٹو، شہری رکشہ۔","veh_opt_4":"آپشن 4: بس، کم کرایہ والی بس۔","opt":"آپشن {n}: {name}، {fare} روپے، {m} منٹ میں پہنچے گی۔","ask_opt_q":"{veh} کے لیے کرایہ منتخب کریں، {km} کلومیٹر۔","ask_opt_back":"آپشن 4: گاڑی کے انتخاب پر واپس جائیں۔","ask_book_q":"کیا {name} {veh} کو {fare} روپے میں بک کریں؟","book_opt_1":"آپشن 1: بکنگ کی تصدیق کریں۔","book_opt_2":"آپشن 2: منسوخ کریں اور واپس جائیں۔","driver_q":"ڈرائیور {d}، گاڑی نمبر {r}۔ کیا پک اپ لوکیشن ڈرائیور کے ساتھ شیئر کروں؟","driver_opt_1":"آپشن 1: ہاں، لوکیشن شیئر کریں۔","driver_opt_2":"آپشن 2: نہیں، نجی رکھیں۔","verify_q":"ڈرائیور {d} اور گاڑی نمبر {r} چیک کریں۔ کیا یہ درست ہیں؟","verify_opt_1":"آپشن 1: درست ہیں، میرا OTP دکھائیں۔","verify_opt_2":"آپشن 2: سفر منسوخ کریں۔","otp":"آپ کا OTP {o} ہے۔ گاڑی میں بیٹھنے کے بعد ہی بتائیں۔","started":"OTP کی تصدیق ہو گئی۔ آپ کا سفر شروع ہو گیا ہے۔","update":"سفر کا {p} فیصد مکمل ہو گیا ہے۔","arrived":"آپ منزل پر پہنچ گئے ہیں۔ کل کرایہ ₹{f} نقد ادا کریں۔","arrived_opt_1":"آپشن 1: ایک اور سفر بک کریں۔","repeat":"معاف کیجیے، سمجھ نہیں آیا۔ میں تمام آپشنز دوبارہ پڑھتا ہوں۔","help":"تمام آپشنز سننے کے بعد نمبر بولیں یا بٹن دبائیں۔","lang_set":"زبان تبدیل ہو گئی ہے۔","listening_options":"آپشنز سنے جا رہے ہیں...","replay_options":"آپشنز دوبارہ سنیں","hands_free":"ہینڈز فری آٹو لسن","emergency_112":"ایمرجنسی 112"},
      ne:{"hello":"नमस्ते! आवाज यात्रामा स्वागत छ।","ask_lang_q":"सुरु गर्न कृपया आफ्नो भाषा छान्नुहोस्।","ask_lang_more":"विकल्प ६: थप भारतीय भाषाहरू।","ask_rider_q":"आज को यात्रा गर्दै हुनुहुन्छ?","rider_opt_1":"विकल्प १: म एक्लै यात्रा गर्दैछु।","rider_opt_2":"विकल्प २: परिवार वा ज्येष्ठ नागरिकका लागि बुकिङ।","rider_opt_3":"विकल्प ३: साथी वा समूहसँग यात्रा।","ask_loc":"तपाईं अहिले कहाँ हुनुहुन्छ र कहाँ जान चाहनुहुन्छ?","ask_loc_gps":"लाइभ GPS {a} मा सक्रिय छ। तपाईं कहाँ जान चाहनुहुन्छ?","ask_loc_gps_pending":"लाइभ GPS खुल्दैछ। तपाईं कहाँ जान चाहनुहुन्छ?","ask_loc_other":"उहाँहरू अहिले कहाँ हुनुहुन्छ र कहाँ जानुपर्छ?","loc_opt_fmt":"विकल्प {n}: {label}।","confirm_loc_q":"पिकअप {a} र गन्तव्य {b} छ। के यो मार्ग पुष्टि गर्ने?","confirm_loc_1":"विकल्प १: मार्ग पुष्टि गर्नुहोस्।","confirm_loc_2":"विकल्प २: रद्द वा सच्याउनुहोस्।","ask_vehicle_q":"तपाईंको सवारी रोज्नुहोस्।","veh_opt_1":"विकल्प १: बाइक, छिटो एकल यात्रा।","veh_opt_2":"विकल्प २: कार, ४ जनासम्म एसी सुविधा।","veh_opt_3":"विकल्प ३: अटो, शहरको रिक्सा।","veh_opt_4":"विकल्प ४: बस, सबैभन्दा कम भाडाको बस।","opt":"विकल्प {n}: {name}, {fare} रुपैयाँ, {m} मिनेटमा आउँछ।","ask_opt_q":"{veh} को भाडा रोज्नुहोस्, {km} किलोमिटर।","ask_opt_back":"विकल्प ४: सवारी छनौटमा फर्कनुहोस्।","ask_book_q":"{name} {veh} {fare} रुपैयाँमा बुक गर्ने?","book_opt_1":"विकल्प १: बुकिङ पुष्टि गर्नुहोस्।","book_opt_2":"विकल्प २: रद्द गरी पछाडि जानुहोस्।","driver_q":"चालक {d}, गाडी नम्बर {r}। के पिकअप स्थान चालकसँग साझा गरूँ?","driver_opt_1":"विकल्प १: हो, स्थान साझा गर्नुहोस्।","driver_opt_2":"विकल्प २: होइन, गोप्य राख्नुहोस्।","verify_q":"चालक {d} र गाडी नम्बर {r} जाँच्नुहोस्। के ती मिल्छन्?","verify_opt_1":"विकल्प १: मिल्छन्, मेरो OTP देखाउनुहोस्।","verify_opt_2":"विकल्प २: यात्रा रद्द गर्नुहोस्।","otp":"तपाईंको OTP {o} हो। गाडीमा बसेपछि मात्र चालकलाई भन्नुहोस्।","started":"OTP प्रमाणित भयो। तपाईंको यात्रा सुरु भयो।","update":"यात्राको {p} प्रतिशत पूरा भयो।","arrived":"तपाईं गन्तव्यमा पुग्नुभयो। कुल भाडा ₹{f} नगद तिर्नुहोस्।","arrived_opt_1":"विकल्प १: अर्को यात्रा बुक गर्नुहोस्।","repeat":"माफ गर्नुहोस्, बुझिन। विकल्पहरू फेरि सुन्नुहोस्।","help":"सबै विकल्प सुनिसकेपछि नम्बर भन्नुहोस् वा बटन थिच्नुहोस्।","lang_set":"भाषा परिवर्तन भयो।","listening_options":"विकल्पहरू सुनिँदैछ...","replay_options":"विकल्पहरू फेरि सुन्नुहोस्","hands_free":"ह्यान्ड्स-फ्री अटो-लिसन","emergency_112":"आपतकालीन ११२"}
    };
    const HUBS = [{"keys":["majestic","kempegowda","kbs"],"lat":12.9767,"lon":77.5713,"name":"Majestic (Kempegowda Bus Station), Bengaluru"},{"keys":["indiranagar","इंदिरानगर","ಇಂದಿರಾನಗರ"],"lat":12.9784,"lon":77.6408,"name":"Indiranagar, Bengaluru"},{"keys":["mg road","mahatma gandhi road"],"lat":12.9756,"lon":77.6066,"name":"MG Road, Bengaluru"},{"keys":["koramangala"],"lat":12.9352,"lon":77.6245,"name":"Koramangala, Bengaluru"},{"keys":["whitefield","ವೈಟ್‌ಫೀಲ್ಡ್"],"lat":12.9698,"lon":77.75,"name":"Whitefield, Bengaluru"},{"keys":["electronic city"],"lat":12.8452,"lon":77.6602,"name":"Electronic City, Bengaluru"},{"keys":["bengaluru airport","kempegowda international","kia","airport bengaluru"],"lat":13.1986,"lon":77.7066,"name":"Kempegowda International Airport, Bengaluru"},{"keys":["jayanagar"],"lat":12.9308,"lon":77.5838,"name":"Jayanagar, Bengaluru"},{"keys":["connaught place","cp","कनॉट प्लेस"],"lat":28.6315,"lon":77.2167,"name":"Connaught Place, New Delhi"},{"keys":["new delhi railway","ndls","नई दिल्ली स्टेशन"],"lat":28.6419,"lon":77.2194,"name":"New Delhi Railway Station"},{"keys":["india gate"],"lat":28.6129,"lon":77.2295,"name":"India Gate, New Delhi"},{"keys":["hauz khas"],"lat":28.5494,"lon":77.2001,"name":"Hauz Khas, New Delhi"},{"keys":["bandra","बांद्रा"],"lat":19.0596,"lon":72.8295,"name":"Bandra, Mumbai"},{"keys":["andheri","अंधेरी"],"lat":19.1136,"lon":72.8697,"name":"Andheri, Mumbai"},{"keys":["dadar","दादर"],"lat":19.0178,"lon":72.8478,"name":"Dadar, Mumbai"},{"keys":["csmt","cst","chhatrapati shivaji"],"lat":18.9398,"lon":72.8355,"name":"CSMT Railway Station, Mumbai"},{"keys":["chennai central","சென்னை சென்ட்ரல்"],"lat":13.0827,"lon":80.275,"name":"Chennai Central Railway Station"},{"keys":["t nagar","t. nagar","தி. நகர்"],"lat":13.0418,"lon":80.2341,"name":"T. Nagar, Chennai"},{"keys":["adyar"],"lat":13.0012,"lon":80.2565,"name":"Adyar, Chennai"},{"keys":["charminar"],"lat":17.3616,"lon":78.4747,"name":"Charminar, Hyderabad"},{"keys":["hitec city","hitech city"],"lat":17.4435,"lon":78.3772,"name":"HITEC City, Hyderabad"},{"keys":["secunderabad"],"lat":17.4399,"lon":78.4983,"name":"Secunderabad Junction, Hyderabad"},{"keys":["howrah"],"lat":22.5839,"lon":88.3426,"name":"Howrah Junction, Kolkata"},{"keys":["park street"],"lat":22.5535,"lon":88.3524,"name":"Park Street, Kolkata"},{"keys":["mysuru","mysore"],"lat":12.2958,"lon":76.6394,"name":"Mysuru City Centre"},{"keys":["pune station","pune"],"lat":18.5289,"lon":73.8744,"name":"Pune Junction"}];
    const FL = [[1,'en'],[2,'hi'],[3,'kn'],[4,'ta'],[5,'te']];
    const RIDERS = [[1,'self','Myself','Riding alone · Uses Live GPS'],[2,'family','Family / Senior','Booking for someone else'],[3,'group','Companion / Group','Travelling together']];
    const VEHS = [[1,'bike','Bike','Fastest solo ride'],[2,'car','Car','AC comfort · Up to 4'],[3,'auto','Auto','Open city rickshaw'],[4,'bus','Bus','Shared transit · Lowest fare']];
    const DRVS = [['Ramesh Kumar','KA 01 AB 4821'],['Suresh Naik','KA 03 CD 1176'],['Manjunath S','KA 05 EF 9034'],['Abdul Rahim','KA 02 GH 2507']];
    const OPTS = new Set(['ask_lang','ask_rider','ask_loc','confirm_loc','ask_vehicle','ask_opt','ask_book','driver_consent','verify_driver','arrived']);
    const ORD = ['ask_lang','ask_rider','ask_loc','confirm_loc','ask_vehicle','ask_opt','ask_book','driver_consent','verify_driver','otp_ready','in_progress','arrived'];

    const el = (t, a, ...ch) => {
      const n = document.createElement(t);
      if (a) for (const [k, v] of Object.entries(a)) {
        if (v === undefined || v === null || v === false) continue;
        if (k === 'class') n.className = v;
        else if (k.startsWith('on') && typeof v === 'function') n.addEventListener(k.slice(2), v);
        else if (k === 'disabled') n.disabled = Boolean(v);
        else if (k === 'value') n.value = v;
        else n.setAttribute(k, v === true ? '' : String(v));
      }
      for (const c of ch.flat()) if (c !== undefined && c !== null && c !== false) n.appendChild(typeof c === 'object' ? c : document.createTextNode(String(c)));
      return n;
    };
    const fmt = (tpl, vars) => Object.entries(vars || {}).reduce((s, [k, v]) => s.replaceAll('{' + k + '}', String(v)), tpl || '');
    const hav = (a, b, c, d) => { const p = Math.PI / 180; return 12742 * Math.asin(Math.sqrt(0.5 - Math.cos((c - a) * p) / 2 + Math.cos(a * p) * Math.cos(c * p) * ((1 - Math.cos((d - b) * p)) / 2))) * 1.3; };

    const st = { lang:'en', allLangs:false, stage:'ask_lang', rider:null, voice:true, hf:true, speaking:false, part:null, listen:false, err:null, pq:'', dq:'', busyGeo:false, pickup:null, dest:null, gps:'off', veh:null, fares:null, opt:null, book:null, shared:null, otp:null, dotp:'', dmsg:null, derr:false, dlock:false, prog:0, prompt:'Please select your language to begin.', log:[], runId:0, micAt:0, rec:null, watch:null, tGps:null, tLis:null, tPrg:null, cps:new Set(), trips:new Map(), pin:null };
    const gs = (c) => STR[c || st.lang] || STR.en;
    const locked = () => st.speaking || (st.stage === 'ask_loc' && st.gps === 'locating');
    const addLog = (role, text) => { st.log = [{ role, text, ts: new Date().toLocaleTimeString([], { hour:'2-digit', minute:'2-digit' }) }, ...st.log.slice(0, 18)]; };

    function pickVoice(bcp) {
      if (!('speechSynthesis' in window) || !bcp) return null;
      const vs = speechSynthesis.getVoices() || []; if (!vs.length) return null;
      const norm = bcp.replace(/_/g, '-').toLowerCase(), base = norm.split('-')[0];
      const ex = vs.filter((v) => v.lang.replace(/_/g, '-').toLowerCase() === norm);
      if (ex.length) return ex.find((v) => /google|natural|enhanced/i.test(v.name)) || ex[0];
      const pr = vs.filter((v) => { const l = v.lang.replace(/_/g, '-').toLowerCase(); return l === base || l.startsWith(base + '-'); });
      return pr.length ? (pr.find((v) => /google|natural|enhanced/i.test(v.name)) || pr[0]) : null;
    }
    const pickEn = () => pickVoice('en-IN') || pickVoice('en-GB') || pickVoice('en-US') || pickVoice('en');
    const cancelQ = (only) => { if (!('speechSynthesis' in window)) return false; const a = speechSynthesis.speaking || speechSynthesis.pending || speechSynthesis.paused; if (only && !a) return false; st.pin = null; try { speechSynthesis.cancel(); } catch {} return a; };
    const wait = (ms) => new Promise((r) => setTimeout(r, ms));

    function rawSpeak(text, bcp, voice, runId) {
      return new Promise((res) => {
        if (st.runId !== runId || !('speechSynthesis' in window)) return res({ s:'cancelled', d:0 });
        let done = false, on = false, at = 0, tg = 0, te = 0, tc = 0, tb = 0;
        const fin = (s) => { if (done) return; done = true; clearTimeout(tg); clearTimeout(te); clearTimeout(tc); clearInterval(tb); if (st.pin === u) st.pin = null; res({ s, d: on && at ? Date.now() - at : 0 }); };
        const u = new SpeechSynthesisUtterance(text); st.pin = u; u.lang = voice ? voice.lang : bcp; if (voice) u.voice = voice; u.rate = 0.96;
        u.onstart = () => { if (st.runId !== runId) { try { speechSynthesis.cancel(); } catch {} return fin('cancelled'); } on = true; at = Date.now(); };
        u.onend = () => fin(st.runId !== runId ? 'cancelled' : 'ended');
        u.onerror = (e) => fin(st.runId !== runId || e.error === 'canceled' || e.error === 'interrupted' ? 'cancelled' : e.error === 'not-allowed' ? 'not_allowed' : 'error');
        tb = setInterval(() => { if (st.runId !== runId) { try { speechSynthesis.cancel(); } catch {} return fin('cancelled'); } try { if (speechSynthesis.paused) speechSynthesis.resume(); } catch {} }, 200);
        tg = setTimeout(() => { if (done || on) return; if (speechSynthesis.speaking || speechSynthesis.pending) te = setTimeout(() => { if (!done && !on) { try { speechSynthesis.cancel(); } catch {} fin('no_start'); } }, 1800); else { try { speechSynthesis.cancel(); } catch {} fin('no_start'); } }, 2200);
        tc = setTimeout(() => fin(on ? 'ended' : 'no_start'), Math.max(9000, text.length * 190));
        try { if (speechSynthesis.paused) speechSynthesis.resume(); speechSynthesis.speak(u); } catch { fin('error'); }
      });
    }

    async function speakSeg(text, fb, bcp, delay, runId) {
      if (st.runId !== runId) return { blocked: false };
      const pace = Math.min(1300, Math.max(420, text.length * 28));
      if (!st.voice || !('speechSynthesis' in window)) { await wait(pace); return { blocked: false }; }
      if (delay > 0) { await wait(delay); if (st.runId !== runId) return { blocked: false }; }
      const vs = speechSynthesis.getVoices() || [], v = pickVoice(bcp), nl = /[^\u0000-\u007F]/.test(text), hasFb = Boolean(fb && fb !== text);
      if (vs.length > 0 && !v && nl && hasFb) {
        const r = await rawSpeak(fb, 'en-IN', pickEn(), runId);
        if (r.s === 'not_allowed') { await wait(380); return { blocked: true }; }
        if (r.s !== 'ended' && r.s !== 'cancelled') await wait(Math.min(800, pace));
        return { blocked: false };
      }
      const r = await rawSpeak(text, bcp, v, runId);
      if (r.s === 'cancelled') return { blocked: false };
      if (r.s === 'not_allowed') { await wait(380); return { blocked: true }; }
      const skip = r.s === 'ended' && !v && nl && text.trim().length > 6 && r.d < 140;
      if ((r.s === 'error' || skip) && hasFb) {
        const r2 = await rawSpeak(fb, 'en-IN', pickEn(), runId);
        if (r2.s === 'not_allowed') { await wait(380); return { blocked: true }; }
        return { blocked: false };
      }
      if (r.s === 'no_start' || r.s === 'error') {
        const un = navigator.userActivation && !navigator.userActivation.hasBeenActive;
        await wait(un ? 380 : Math.min(850, pace));
        return { blocked: Boolean(un) };
      }
      return { blocked: false };
    }

    function stopMic() {
      if (st.tLis) { clearTimeout(st.tLis); st.tLis = null; }
      let had = false;
      if (st.rec) { had = true; const r = st.rec; st.rec = null; try { r.onresult = r.onerror = r.onend = null; r.abort ? r.abort() : r.stop(); } catch {} st.micAt = Date.now(); }
      st.listen = false; return had;
    }
    function cancelSpeech() { if (st.tLis) { clearTimeout(st.tLis); st.tLis = null; } st.runId += 1; st.speaking = false; st.part = null; return cancelQ(true); }
    function speakOne(text, lang, fb) {
      const hm = stopMic(), dc = cancelSpeech(), runId = st.runId;
      st.prompt = text; addLog('assistant', text); render();
      const bcp = (LANGS[lang || st.lang] || [])[2] || 'en-IN', sm = Date.now() - st.micAt;
      speakSeg(text, fb, bcp, Math.max(hm ? 200 : sm < 200 ? 200 - sm : 0, dc ? 160 : 0), runId);
    }

    function buildParts(c) {
      const s = gs(c);
      switch (st.stage) {
        case 'ask_lang': return st.allLangs ? [s.ask_lang_q, ...Object.values(LANGS).map((x, i) => fmt(s.loc_opt_fmt, { n:i+1, label:x[0] }))] : [s.ask_lang_q, 'Option 1: English.', 'Option 2: Hindi.', 'Option 3: Kannada.', 'Option 4: Tamil.', 'Option 5: Telugu.', s.ask_lang_more];
        case 'ask_rider': return [s.ask_rider_q, s.rider_opt_1, s.rider_opt_2, s.rider_opt_3];
        case 'ask_loc': return st.gps === 'active' && st.pickup ? [fmt(s.ask_loc_gps, { a: st.pickup.name })] : [st.rider === 'self' ? s.ask_loc : s.ask_loc_other];
        case 'confirm_loc': return [fmt(s.confirm_loc_q, { a: st.pickup?.name || '', b: st.dest?.name || '' }), s.confirm_loc_1, s.confirm_loc_2];
        case 'ask_vehicle': return [s.ask_vehicle_q, s.veh_opt_1, s.veh_opt_2, s.veh_opt_3, s.veh_opt_4];
        case 'ask_opt': return [fmt(s.ask_opt_q, { veh: st.veh ? st.veh[0].toUpperCase() + st.veh.slice(1) : 'Auto', km: st.fares?.km ?? 0 }), ...(st.fares?.options || []).map((o) => fmt(s.opt, { n:o.id, name:o.label, fare:o.fare, m:o.eta })), s.ask_opt_back];
        case 'ask_book': return [fmt(s.ask_book_q, { name: st.opt?.label || '', veh: st.veh ? st.veh[0].toUpperCase() + st.veh.slice(1) : 'Auto', fare: st.opt?.fare ?? 0 }), s.book_opt_1, s.book_opt_2];
        case 'driver_consent': return [fmt(s.driver_q, { d: st.book?.driver.name || '', r: st.book?.driver.reg || '' }), s.driver_opt_1, s.driver_opt_2];
        case 'verify_driver': return [fmt(s.verify_q, { d: st.book?.driver.name || '', r: st.book?.driver.reg || '' }), s.verify_opt_1, s.verify_opt_2];
        case 'arrived': return [fmt(s.arrived, { f: st.opt?.fare ?? 0 }), s.arrived_opt_1];
        default: return [];
      }
    }

    function startMic() {
      if (st.speaking) return;
      stopMic();
      const bcp = (LANGS[st.lang] || [])[2], Ctor = window.SpeechRecognition || window.webkitSpeechRecognition;
      if (!Ctor || !bcp) { render(); return; }
      st.err = null; cancelQ(true);
      const r = new Ctor(); r.lang = bcp; r.interimResults = false; r.maxAlternatives = 1; r.continuous = false;
      r.onresult = (e) => {
        if (st.speaking) return;
        const txt = e.results[0]?.[0]?.transcript || '';
        r.onresult = r.onerror = r.onend = null; st.rec = null; st.micAt = Date.now();
        try { r.abort ? r.abort() : r.stop(); } catch {}
        st.listen = false; render(); if (txt) handleInput(txt);
      };
      r.onerror = (e) => { st.listen = false; st.rec = null; st.micAt = Date.now(); if (e.error === 'not-allowed') st.err = 'Microphone permission denied.'; else if (e.error !== 'aborted' && e.error !== 'no-speech') st.err = 'Could not hear clearly. Tap Replay options.'; render(); };
      r.onend = () => { st.listen = false; st.rec = null; st.micAt = Date.now(); render(); };
      st.rec = r; try { r.start(); st.listen = true; } catch { st.listen = false; st.rec = null; } render();
    }

    async function present(opts) {
      const hm = stopMic(), dc = cancelSpeech(), runId = st.runId, bcp = (LANGS[st.lang] || [])[2] || 'en-IN';
      const parts = buildParts(st.lang); if (!parts.length) return;
      const enParts = st.lang === 'en' ? parts : buildParts('en');
      const seq = opts?.pre ? [opts.pre, ...parts] : parts, enSeq = opts?.pre ? [opts.enPre || opts.pre, ...enParts] : enParts;
      const sm = Date.now() - st.micAt, init = Math.max(hm ? 200 : sm < 200 ? 200 - sm : 0, dc ? 160 : 0);
      st.speaking = true; st.err = null; st.prompt = parts[0]; addLog('assistant', seq.join(' ')); render();
      for (let i = 0; i < seq.length; i++) {
        if (st.runId !== runId) return;
        st.part = opts?.pre ? (i === 0 ? null : i - 1) : i; render();
        const res = await speakSeg(seq[i], enSeq[i], bcp, i === 0 ? init : 60, runId);
        if (st.runId !== runId) return;
        if (res.blocked) { st.err = 'Tap any language or press Replay options to hear voice prompts.'; break; }
      }
      if (st.runId !== runId) return;
      st.speaking = false; st.part = null; render();
      if (opts?.listen ?? st.hf) st.tLis = setTimeout(() => { st.tLis = null; if (st.runId === runId && !st.speaking) startMic(); }, 180);
    }

    const DM = { '१':'1','२':'2','३':'3','४':'4','५':'5','೧':'1','೨':'2','೩':'3','೪':'4','೫':'5','௧':'1','௨':'2','௩':'3','௪':'4','௫':'5','౧':'1','౨':'2','౩':'3','౪':'4','౫':'5','১':'1','২':'2','৩':'3','৪':'4','৫':'5','૧':'1','૨':'2','૩':'3','૪':'4','૫':'5','൧':'1','൨':'2','൩':'3','൪':'4','൫':'5','੧':'1','੨':'2','੩':'3','੪':'4','੫':'5' };
    const parseNum = (raw) => {
      const s = raw.replace(/[१-५೧-೫௧-௫౧-౫১-৫૧-૫൧-൫੧-੫]/g, (c) => DM[c] || c).trim().toLowerCase();
      const m = s.match(/(?:option|विकल्प|ಆಯ್ಕೆ|விருப்பம்|ఎంపిక)?\s*(\d{1,2})\b/);
      if (m && +m[1] >= 1 && +m[1] <= 23) return +m[1];
      if (/\b(one|first|ek|pahla|ondu|onnu|okati)\b|(एक|पहला|ಒಂದು|ஒன்று|ఒకటి|ഒന്ന്|এক)/.test(s)) return 1;
      if (/\b(two|second|do|dusra|eradu|irandu|rendu|randu)\b|(दो|दूसरा|ಎರಡು|இரண்டு|రెండు|രണ്ട്|দুই)/.test(s)) return 2;
      if (/\b(three|third|teen|teesra|mooru|mundru|moodu|moonu)\b|(तीन|तीसरा|ಮೂರು|மூன்று|మూడు|മൂന്ന്|তিন)/.test(s)) return 3;
      if (/\b(four|fourth|char|chaar|nalku|naalugu|nalu)\b|(चार|चौथा|ನಾಲ್ಕು|நான்கு|నాలుగు|നാല്|চার)/.test(s)) return 4;
      if (/\b(five|fifth|paanch|aidu)\b|(पाँच|पांच|ಐದು|ஐந்து|అయిదు|അഞ്ച്|পাঁচ)/.test(s)) return 5;
      if (/\b(six|sixth|chhah|chhe|aaru)\b|(छह|ಆರು|ஆறு|ఆరు|ആറ്|ছয়)/.test(s)) return 6;
      return null;
    };
    const isYes = (r) => /\b(yes|yeah|ok|okay|confirm|sure|match|proceed|book|haan|ji|howdu|aam|avunu|athe|ho)\b|(हाँ|हां|जी|पुष्टि|ಹೌದು|ಸರಿ|ஆம்|சரி|అవును|അതെ|হ্যাঁ)/.test(r.toLowerCase());
    const isNo = (r) => /\b(no|nope|cancel|stop|back|wrong|change|edit|nahi|illa|beda|kadu|vaddu|venda)\b|(नहीं|रद्द|ಇಲ್ಲ|ಬೇಡ|ರದ್ದು|இல்லை|வேண்டாம்|కాదు|వద్దు|ഇല്ല|না)/.test(r.toLowerCase());
    const detectLang = (t) => {
      const R = [[0x0c80,0x0cff,'kn'],[0x0b80,0x0bff,'ta'],[0x0c00,0x0c7f,'te'],[0x0d00,0x0d7f,'ml'],[0x0a80,0x0aff,'gu'],[0x0a00,0x0a7f,'pa'],[0x0b00,0x0b7f,'or'],[0x0980,0x09ff,'bn'],[0x1c50,0x1c7f,'sat'],[0xabc0,0xabff,'mni'],[0x0900,0x097f,'dev'],[0x0600,0x06ff,'arab'],[0x0041,0x024f,'en']];
      const cnt = {};
      for (const ch of t) { const cp = ch.codePointAt(0) || 0; for (const [lo,hi,c] of R) if (cp >= lo && cp <= hi && (/\p{L}/u.test(ch) || c === 'arab')) cnt[c] = (cnt[c] || 0) + 1; }
      const top = Object.entries(cnt).sort((a,b) => b[1] - a[1])[0]?.[0];
      if (!top) return null;
      if (top === 'dev') return /(आहे|मला|तुम्ही|जायचे)/.test(t) ? 'mr' : /(छ|मलाई|तपाईं|जानु)/.test(t) ? 'ne' : 'hi';
      if (top === 'arab') return /[ڄڻڏڳڦ]/.test(t) ? 'sd' : /[ۆێٲ]/.test(t) ? 'ks' : 'ur';
      return top === 'bn' && /[ৰৱ]/.test(t) ? 'as' : top;
    };

    async function geocode(q) {
      const s = (q || '').trim(); if (!s) return { ok:false };
      try {
        const r = await fetch('https://nominatim.openstreetmap.org/search?format=json&limit=1&countrycodes=in&q=' + encodeURIComponent(s), { signal: AbortSignal.timeout(5000) });
        if (r.ok) { const a = await r.json(); if (a?.length) return { ok:true, lat:+a[0].lat, lon:+a[0].lon, name:a[0].display_name.split(',').slice(0,2).join(', ').trim() || s, source:'nominatim' }; }
      } catch {}
      const n = s.toLowerCase(), fb = HUBS.find((p) => p.keys.some((k) => n.includes(k)));
      return fb ? { ok:true, lat:fb.lat, lon:fb.lon, name:fb.name, source:'fallback' } : { ok:false };
    }
    async function revGeo(lat, lon) {
      try {
        const r = await fetch('https://nominatim.openstreetmap.org/reverse?format=json&lat=' + lat + '&lon=' + lon, { signal: AbortSignal.timeout(5000) });
        if (r.ok) { const d = await r.json(); if (d?.display_name) return { ok:true, lat, lon, name:d.display_name.split(',').slice(0,2).join(', ').trim(), source:'gps' }; }
      } catch {}
      let nm = 'Live GPS (' + lat.toFixed(4) + ', ' + lon.toFixed(4) + ')', min = 5;
      for (const p of HUBS) { const d = hav(lat, lon, p.lat, p.lon); if (d < min) { min = d; nm = 'Near ' + p.name; } }
      return { ok:true, lat, lon, name:nm, source:'gps' };
    }

    function stopGps() { if (st.tGps) { clearTimeout(st.tGps); st.tGps = null; } if (st.watch !== null && navigator.geolocation) { navigator.geolocation.clearWatch(st.watch); st.watch = null; } st.gps = 'off'; }
    function reset() {
      if (st.tPrg) { clearInterval(st.tPrg); st.tPrg = null; }
      st.cps.clear(); stopGps(); stopMic(); cancelSpeech();
      Object.assign(st, { stage:'ask_lang', allLangs:false, rider:null, pq:'', dq:'', pickup:null, dest:null, veh:null, fares:null, opt:null, book:null, shared:null, otp:null, dotp:'', dmsg:null, derr:false, dlock:false, prog:0, err:null });
      present({ pre: gs().hello, enPre: STR.en.hello });
    }
    function pickLang(code) { if (st.speaking || !LANGS[code]) return; stopMic(); st.lang = code; st.allLangs = false; st.stage = 'ask_rider'; present({ pre: gs(code).lang_set + ' (' + LANGS[code][1] + ')', enPre: STR.en.lang_set + ' (' + LANGS[code][0] + ')' }); }
    function switchLang(code) { if (!LANGS[code]) return; st.lang = code; const m = gs(code).lang_set + ' (' + LANGS[code][1] + ')', em = STR.en.lang_set + ' (' + LANGS[code][0] + ')'; OPTS.has(st.stage) ? present({ pre:m, enPre:em }) : speakOne(m, code, em); }
    function startGps() {
      const s = gs(); if (!('geolocation' in navigator)) { st.gps = 'denied'; present(); return; }
      stopMic(); cancelSpeech(); st.gps = 'locating'; st.prompt = s.ask_loc_gps_pending; render();
      st.tGps = setTimeout(() => { st.tGps = null; speakOne(s.ask_loc_gps_pending, st.lang, STR.en.ask_loc_gps_pending); }, 350);
      const onPos = async (la, lo, ann) => { if (st.tGps) { clearTimeout(st.tGps); st.tGps = null; } const p = await revGeo(la, lo); st.pickup = p; st.pq = p.name; st.gps = 'active'; if (ann) present(); else render(); };
      navigator.geolocation.getCurrentPosition(
        (pos) => {
          onPos(pos.coords.latitude, pos.coords.longitude, true);
          if (st.watch === null) st.watch = navigator.geolocation.watchPosition((w) => { if (!st.pickup || Math.abs(st.pickup.lat - w.coords.latitude) > 0.0005 || Math.abs(st.pickup.lon - w.coords.longitude) > 0.0005) onPos(w.coords.latitude, w.coords.longitude, false); }, () => {}, { enableHighAccuracy:true, maximumAge:15000, timeout:10000 });
        },
        () => { if (st.tGps) { clearTimeout(st.tGps); st.tGps = null; } st.gps = 'denied'; present({ pre:'Could not access live GPS.' }); },
        { enableHighAccuracy:true, timeout:8000, maximumAge:10000 }
      );
    }
    function pickRider(p) { if (st.speaking) return; stopMic(); st.rider = p; st.stage = 'ask_loc'; if (p === 'self') startGps(); else { stopGps(); st.pickup = null; st.pq = ''; st.dq = ''; present(); } }
    async function goDest(d) {
      if (st.speaking || !st.pickup) return;
      if (!d.trim()) return present({ pre: gs().repeat, enPre: STR.en.repeat, listen:true });
      stopMic(); st.busyGeo = true; render(); const r = await geocode(d); st.busyGeo = false;
      if (!r.ok) return present({ pre: 'Could not find destination "' + d + '".', listen:true });
      st.dest = r; st.dq = r.name; st.stage = 'confirm_loc'; present();
    }
    async function goBoth(p, d) {
      if (st.speaking) return;
      if (!p.trim() || !d.trim()) return present({ pre: gs().repeat, enPre: STR.en.repeat, listen:true });
      stopMic(); st.busyGeo = true; render(); const [r1, r2] = await Promise.all([geocode(p), geocode(d)]); st.busyGeo = false;
      if (!r1.ok || !r2.ok) return present({ pre: 'Could not find locations in India. Please try again.', listen:true });
      st.pickup = r1; st.dest = r2; st.pq = r1.name; st.dq = r2.name; st.stage = 'confirm_loc'; present();
    }
    function pickVeh(v) {
      if (st.speaking || !st.pickup || !st.dest) return;
      stopMic(); st.veh = v;
      const b = { bike:[20,8,28,3], auto:[30,14,22,5], car:[50,20,25,8], bus:[10,3,18,12] }[v] || [30,14,22,5];
      const km = Math.round(hav(st.pickup.lat, st.pickup.lon, st.dest.lat, st.dest.lon) * 10) / 10;
      st.fares = { km, options: [['Priority',1.25,-2],['Standard',1,0],['Saver',0.85,7]].map(([label,m,off], i) => ({ id:i+1, label, fare:Math.round(((b[0]+b[1]*km)*m)/5)*5, eta:Math.max(2,b[3]+off), minutes:Math.max(3,Math.round((km/b[2])*60)) })) };
      st.stage = 'ask_opt'; present();
    }
    function bookNow() {
      if (st.speaking || !st.opt || !st.veh) return;
      stopMic(); const u = new Uint32Array(2); crypto.getRandomValues(u);
      const drv = DRVS[u[0] % DRVS.length], tid = 't' + u[0].toString(36), otp = String(u[1] % 10000).padStart(4, '0');
      st.trips.set(tid, { otp, tries:0 }); st.book = { trip_id:tid, driver:{ name:drv[0], reg:drv[1], vehicle:st.veh } };
      st.shared = null; st.stage = 'driver_consent'; present();
    }
    function showOtp() {
      if (st.speaking || !st.book) return;
      stopMic(); const t = st.trips.get(st.book.trip_id); if (!t) return;
      st.otp = t.otp; st.stage = 'otp_ready'; const sp = t.otp.split('').join(' ');
      speakOne(fmt(gs().otp, { o: sp }), st.lang, fmt(STR.en.otp, { o: sp }));
    }
    function checkOtp(cand) {
      if (!st.book || st.dlock) return;
      const t = st.trips.get(st.book.trip_id); if (!t) return;
      if (t.tries >= 3) { st.dlock = true; st.derr = true; st.dmsg = 'Too many wrong attempts. Trip locked.'; return render(); }
      t.tries += 1;
      if (cand === t.otp) {
        st.derr = false; st.dmsg = 'OTP verified. Journey started!'; st.dotp = '';
        stopMic(); st.stage = 'in_progress'; st.prog = 0; st.cps.clear();
        speakOne(gs().started, st.lang, STR.en.started);
        if (st.tPrg) clearInterval(st.tPrg);
        let pct = 0;
        st.tPrg = setInterval(() => {
          pct = Math.min(100, pct + 5); st.prog = pct;
          for (const cp of [25, 50, 75]) if (pct >= cp && !st.cps.has(cp)) { st.cps.add(cp); speakOne(fmt(gs().update, { p:cp }), st.lang, fmt(STR.en.update, { p:cp })); }
          if (pct >= 100) { clearInterval(st.tPrg); st.tPrg = null; st.stage = 'arrived'; present(); } else render();
        }, 650);
      } else { st.derr = true; st.dmsg = t.tries >= 3 ? 'Too many wrong attempts. Trip locked.' : 'Wrong OTP. ' + (3 - t.tries) + ' attempts left.'; if (t.tries >= 3) st.dlock = true; render(); }
    }

    function handleInput(raw) {
      if (st.speaking) return;
      const txt = (raw || '').trim(); if (!txt) return;
      addLog('user', txt);
      const det = detectLang(txt);
      if (det && det !== st.lang && LANGS[det] && (det !== 'en' || /[^\u0000-\u007F]/.test(txt))) { st.lang = det; addLog('system', 'Detected ' + LANGS[det][0] + ' (' + LANGS[det][1] + ')'); }
      const s = gs(), low = txt.toLowerCase(), num = parseNum(txt);
      if (/\b(change language|switch language|bhasha)\b|(भाषा बदल|ಭಾಷೆ ಬದಲಿಸಿ|மொழி மாற்று)/.test(low)) return document.getElementById('lmdl').classList.remove('hid');
      if (/\b(repeat|replay|again)\b|(दोहराएं|फिर से|ಮತ್ತೆ ಹೇಳಿ|மீண்டும்)/.test(low)) return OPTS.has(st.stage) ? present({ listen:true }) : speakOne(st.prompt);
      if (/\b(help|madad|sahay)\b|(मदद|ಸಹಾಯ|உதவி)/.test(low)) return OPTS.has(st.stage) ? present({ pre:s.help, enPre:STR.en.help, listen:true }) : speakOne(s.help, st.lang, STR.en.help);
      const rep = () => present({ pre:s.repeat, enPre:STR.en.repeat, listen:true });

      switch (st.stage) {
        case 'ask_lang': {
          if (!st.allLangs && (/\b(more|all|23)\b/.test(low) || num === 6)) { st.allLangs = true; present(); break; }
          if (st.allLangs && isNo(txt)) { st.allLangs = false; present(); break; }
          let p = Object.keys(LANGS).find((c) => low.includes(LANGS[c][0].toLowerCase()) || low.includes(LANGS[c][1].toLowerCase())) || null;
          if (!p && num) { const l = st.allLangs ? Object.keys(LANGS) : FL.map((f) => f[1]); if (num <= l.length) p = l[num - 1]; }
          if (!p && st.lang !== 'en' && /[^\u0000-\u007F]/.test(txt)) p = st.lang;
          p ? pickLang(p) : rep(); break;
        }
        case 'ask_rider': {
          const p = /\b(myself|self|alone|solo)\b|(अकेले|ಒಬ್ಬರೇ|தனி)/.test(low) || num === 1 ? 'self' : /\b(family|senior|elder)\b|(परिवार|ಕುಟುಂಬ|குடும்பம்)/.test(low) || num === 2 ? 'family' : /\b(companion|group|friends)\b|(समूह|ಗುಂಪು|குழு)/.test(low) || num === 3 ? 'group' : null;
          p ? pickRider(p) : rep(); break;
        }
        case 'ask_loc': {
          const gpsOn = st.gps === 'active' && Boolean(st.pickup);
          if (gpsOn && /\b(edit pickup|change pickup|manual pickup)\b/.test(low)) { stopGps(); st.pickup = null; st.pq = ''; present(); break; }
          const mA = txt.match(/^(.+?)\s*(?:->|→|=>)\s*(.+)$/), mT = txt.match(/^(?:from\s+|pickup\s+)?(.+?)\s+(?:to|towards|going to)\s+(.+?)[.!?]?$/i) || txt.match(/^(.+?)\s+से\s+(.+)$/);
          const pr = mA ? [mA[1], mA[2]] : mT ? [mT[1], mT[2]] : null;
          if (pr) { st.pq = pr[0].trim(); st.dq = pr[1].trim(); goBoth(st.pq, st.dq); }
          else if (gpsOn) { st.dq = txt; goDest(txt); } else rep();
          break;
        }
        case 'confirm_loc':
          if (num === 1 || isYes(txt)) { st.stage = 'ask_vehicle'; present(); }
          else if (num === 2 || isNo(txt)) { st.stage = 'ask_loc'; st.dest = null; st.dq = ''; if (st.rider === 'self') startGps(); else { st.pickup = null; st.pq = ''; present(); } }
          else rep(); break;
        case 'ask_vehicle': {
          const v = /\bbike\b|(बाइक|ಬೈಕ್)/.test(low) || num === 1 ? 'bike' : /\bcar|cab\b|(कार|ಕಾರ್)/.test(low) || num === 2 ? 'car' : /\bauto|rickshaw\b|(ऑटो|ಆಟೋ)/.test(low) || num === 3 ? 'auto' : /\bbus\b|(बस|ಬಸ್)/.test(low) || num === 4 ? 'bus' : null;
          v ? pickVeh(v) : rep(); break;
        }
        case 'ask_opt': {
          const t = /priority/.test(low) ? 1 : /standard/.test(low) ? 2 : /saver/.test(low) ? 3 : num;
          const o = (st.fares?.options || []).find((x) => x.id === t);
          if (o) { st.opt = o; st.stage = 'ask_book'; present(); }
          else if (num === 4 || isNo(txt)) { st.stage = 'ask_vehicle'; present(); } else rep(); break;
        }
        case 'ask_book': if (num === 1 || isYes(txt)) bookNow(); else if (num === 2 || isNo(txt)) { st.stage = 'ask_opt'; present(); } else rep(); break;
        case 'driver_consent': if (num === 1 || isYes(txt)) { st.shared = true; st.stage = 'verify_driver'; present(); } else if (num === 2 || isNo(txt)) { st.shared = false; st.stage = 'verify_driver'; present(); } else rep(); break;
        case 'verify_driver': if (num === 1 || isYes(txt)) showOtp(); else if (num === 2 || isNo(txt)) reset(); else rep(); break;
        case 'arrived': if (num === 1 || isYes(txt) || /\b(book|new|again)\b/.test(low)) reset(); else rep(); break;
        default: speakOne(s.help, st.lang, STR.en.help);
      }
    }

    function render() {
      const s = gs(), inf = LANGS[st.lang] || LANGS.en, lk = locked(), recOk = Boolean((window.SpeechRecognition || window.webkitSpeechRecognition) && inf[2]);
      document.getElementById('sub').textContent = 'Simulated demo data · Cash payment · Step ' + (ORD.indexOf(st.stage) + 1) + ' of 12' + (st.rider ? ' · Rider: ' + st.rider : '');
      document.getElementById('tbl').textContent = inf[1] + ' (' + inf[0] + ')';
      document.getElementById('tbl').disabled = st.speaking;
      document.getElementById('nav-l').disabled = st.speaking;
      const hfb = document.getElementById('tbhf'); hfb.textContent = (s.hands_free || 'Hands-free auto-listen') + ': ' + (st.hf ? 'On' : 'Off'); hfb.className = 'btn ' + (st.hf ? 'hf-on' : '');
      document.getElementById('tbau').textContent = st.voice ? 'Audio On' : 'Audio Muted';
      document.getElementById('pmeta').textContent = 'Assistant prompt · ' + inf[0] + (inf[2] ? ' · Voice & Tap' : ' · Tap & Type');
      document.getElementById('cprompt').textContent = st.prompt;
      document.getElementById('rep').textContent = OPTS.has(st.stage) ? (s.replay_options || 'Replay options') : 'Replay';
      document.getElementById('lban').classList.toggle('hid', !st.speaking);
      document.getElementById('lbant').textContent = 'Listening to options...' + (st.lang !== 'en' && s.listening_options ? ' · ' + s.listening_options : '');
      const mic = document.getElementById('mic'), mm = document.getElementById('mmic');
      mic.disabled = mm.disabled = !recOk || lk;
      mic.textContent = lk ? 'Please listen...' : st.listen ? 'Listening... Stop' : recOk ? 'Tap & Speak' : 'Speech N/A';
      mm.textContent = lk ? 'Listening to options...' : st.listen ? 'Stop Mic' : recOk ? 'Speak Now' : 'Use Buttons';
      mic.className = mm.className = 'btn ' + (st.listen && !lk ? 'emg' : 'acc');
      const ci = document.getElementById('cinp'), cs = document.getElementById('csnd'); ci.disabled = cs.disabled = lk;
      ci.placeholder = lk ? 'Listening to options...' : st.stage === 'ask_loc' ? 'Say or type destination...' : 'Type "Option 1", "Confirm"...';
      const se = document.getElementById('serr'); se.classList.toggle('hid', !st.err); if (st.err) se.textContent = st.err;

      const sp = document.getElementById('stage'), oc = (n, x = '') => 'ob ' + x + (st.speaking && st.part === n ? ' read' : '');
      if (st.stage === 'ask_lang') {
        sp.replaceChildren(!st.allLangs
          ? el('div', { class:'og two' }, FL.map(([id, c]) => el('button', { type:'button', disabled:st.speaking, class:oc(id), onclick: () => pickLang(c) }, el('div', null, el('div', { class:'ot' }, id + '. ' + LANGS[c][1]), el('div', { class:'os' }, LANGS[c][0] + ' · Voice & Tap')), '→')), el('button', { type:'button', disabled:st.speaking, class:oc(6), onclick: () => { st.allLangs = true; present(); } }, el('div', null, el('div', { class:'ot' }, '6. More Indian languages'), el('div', { class:'os' }, 'All 23 Indian languages')), '🌐'))
          : [el('div', { style:'display:flex;justify-content:space-between;margin-bottom:10px;font-size:12px' }, el('span', { style:'color:var(--muted)' }, 'All 23 languages'), el('button', { type:'button', disabled:st.speaking, style:'background:none;border:0;color:var(--acc);font-weight:700;cursor:pointer', onclick: () => { st.allLangs = false; present(); } }, 'Back to top 6')),
             el('div', { class:'og three' }, Object.entries(LANGS).map(([c, x], i) => el('button', { type:'button', disabled:st.speaking, class:oc(i+1), onclick: () => pickLang(c) }, el('div', null, el('div', { class:'ot', style:'font-size:14px' }, (i+1) + '. ' + x[1]), el('div', { class:'os' }, x[0] + (x[2] ? ' · Voice' : ''))))))]
        );
      } else if (st.stage === 'ask_rider') {
        sp.replaceChildren(el('div', { class:'og' }, RIDERS.map(([id, p, t, sub]) => el('button', { type:'button', disabled:st.speaking, class:oc(id), onclick: () => pickRider(p) }, el('div', null, el('div', { class:'ot' }, id + '. ' + t), el('div', { class:'os' }, sub)), '→'))));
      } else if (st.stage === 'ask_loc') {
        if (st.rider === 'self' && (st.gps === 'locating' || st.gps === 'active')) {
          const inp = el('input', { id:'din', type:'text', disabled:lk || st.busyGeo, value:st.dq, placeholder:'Say or type any destination in India', oninput:(e) => { st.dq = e.target.value; document.getElementById('fdb').disabled = lk || st.busyGeo || !st.pickup || !st.dq.trim(); } });
          sp.replaceChildren(
            el('div', { class:'gps', style:'margin-bottom:12px' }, el('div', null, el('div', { style:'font-size:12px;font-weight:700;color:var(--minti)' }, st.gps === 'locating' ? 'Turning on live GPS...' : 'Live GPS Pickup Active'), el('div', { style:'font-size:14px;font-weight:700' }, st.pickup?.name || 'Detecting location...'), st.pickup ? el('div', { class:'mono', style:'font-size:11px;color:#047857' }, st.pickup.lat.toFixed(4) + ', ' + st.pickup.lon.toFixed(4)) : null), el('button', { type:'button', class:'btn', disabled:lk || st.busyGeo, style:'min-height:34px;font-size:12px', onclick: () => { stopGps(); st.pickup = null; st.pq = ''; present(); } }, 'Edit pickup')),
            el('div', { style:'margin-bottom:12px' }, el('label', { for:'din' }, 'Where would you like to go?'), inp),
            el('button', { id:'fdb', type:'button', class:'btn teal', disabled:lk || st.busyGeo || !st.pickup || !st.dq.trim(), onclick: () => goDest(st.dq) }, st.busyGeo ? 'Looking up destination...' : 'Find Route & Fares →')
          );
        } else {
          const pi = el('input', { id:'pin', type:'text', disabled:lk || st.busyGeo, value:st.pq, placeholder:'e.g. Indiranagar, Bengaluru', oninput:(e) => { st.pq = e.target.value; document.getElementById('fbb').disabled = lk || st.busyGeo || !st.pq.trim() || !st.dq.trim(); } });
          const di = el('input', { id:'din2', type:'text', disabled:lk || st.busyGeo, value:st.dq, placeholder:'e.g. Majestic, Bengaluru', oninput:(e) => { st.dq = e.target.value; document.getElementById('fbb').disabled = lk || st.busyGeo || !st.pq.trim() || !st.dq.trim(); } });
          sp.replaceChildren(
            st.rider === 'self' ? el('div', { class:'box', style:'margin-bottom:12px;display:flex;justify-content:space-between;align-items:center' }, el('span', { style:'font-size:12px;color:var(--muted)' }, st.gps === 'denied' ? 'GPS unavailable. Enter pickup manually.' : 'Manual pickup active.'), el('button', { type:'button', class:'btn', style:'min-height:34px;font-size:12px;color:var(--teal)', disabled:lk || st.busyGeo, onclick:startGps }, 'Use Live GPS')) : null,
            el('div', { class:'og two', style:'margin-bottom:12px' }, el('div', null, el('label', { for:'pin' }, st.rider === 'self' ? 'Pickup location' : 'Where are they now?'), pi), el('div', null, el('label', { for:'din2' }, st.rider === 'self' ? 'Destination' : 'Where should they go?'), di)),
            el('button', { id:'fbb', type:'button', class:'btn teal', disabled:lk || st.busyGeo || !st.pq.trim() || !st.dq.trim(), onclick: () => goBoth(st.pq, st.dq) }, st.busyGeo ? 'Looking up locations...' : 'Find Route & Fares →')
          );
        }
      } else if (st.stage === 'confirm_loc') {
        sp.replaceChildren(el('div', { class:'box', style:'margin-bottom:12px' }, el('div', { class:'kv' }, el('span', { style:'color:var(--muted)' }, 'Pickup'), el('strong', null, st.pickup?.name || '')), el('div', { class:'kv' }, el('span', { style:'color:var(--muted)' }, 'Destination'), el('strong', null, st.dest?.name || ''))), el('div', { class:'og two' }, el('button', { type:'button', disabled:st.speaking, class:oc(1,'pri'), onclick: () => { st.stage = 'ask_vehicle'; present(); } }, el('div', { class:'ot' }, '1. Confirm Route'), '✓'), el('button', { type:'button', disabled:st.speaking, class:oc(2), onclick: () => { st.stage = 'ask_loc'; st.dest = null; st.dq = ''; st.rider === 'self' ? startGps() : (st.pickup = null, st.pq = '', present()); } }, el('div', { class:'ot' }, '2. Cancel or Correct'))));
      } else if (st.stage === 'ask_vehicle') {
        sp.replaceChildren(el('div', { class:'og two' }, VEHS.map(([id, t, l, note]) => el('button', { type:'button', disabled:st.speaking, class:oc(id), onclick: () => pickVeh(t) }, el('div', null, el('div', { class:'ot' }, id + '. ' + l), el('div', { class:'os' }, note)), '→'))));
      } else if (st.stage === 'ask_opt' && st.fares) {
        sp.replaceChildren(el('div', { style:'font-size:12px;color:var(--muted);margin-bottom:8px' }, 'Simulated fares for ' + (st.veh || '').toUpperCase() + ' · ' + st.fares.km + ' km'), el('div', { class:'og', style:'margin-bottom:10px' }, st.fares.options.map((o) => el('button', { type:'button', disabled:st.speaking, class:oc(o.id), onclick: () => { st.opt = o; st.stage = 'ask_book'; present(); } }, el('div', null, el('div', { class:'ot' }, 'Option ' + o.id + ': ' + o.label), el('div', { class:'os' }, 'ETA ' + o.eta + ' min · ~' + o.minutes + ' min ride')), el('div', { class:'mono', style:'font-size:19px;font-weight:800' }, '₹' + o.fare)))), el('button', { type:'button', disabled:st.speaking, class:oc(4), style:'min-height:42px', onclick: () => { st.stage = 'ask_vehicle'; present(); } }, '4. Back to vehicle selection'));
      } else if (st.stage === 'ask_book' && st.opt) {
        sp.replaceChildren(el('div', { class:'box', style:'display:flex;justify-content:space-between;align-items:center;margin-bottom:12px' }, el('div', null, el('div', { style:'font-size:12px;color:var(--muted)' }, 'Pay cash on arrival'), el('div', { style:'font-size:17px;font-weight:700' }, st.opt.label + ' · ' + (st.veh || '').toUpperCase())), el('div', { class:'mono', style:'font-size:24px;font-weight:800;color:var(--acc)' }, '₹' + st.opt.fare)), el('div', { class:'og two' }, el('button', { type:'button', disabled:st.speaking, class:oc(1,'pri'), onclick:bookNow }, el('div', { class:'ot' }, '1. Confirm Booking'), '✓'), el('button', { type:'button', disabled:st.speaking, class:oc(2), onclick: () => { st.stage = 'ask_opt'; present(); } }, el('div', { class:'ot' }, '2. Cancel'))));
      } else if (st.stage === 'driver_consent' && st.book) {
        sp.replaceChildren(el('div', { class:'box', style:'margin-bottom:12px' }, el('div', { style:'font-size:12px;color:var(--muted)' }, 'Simulated driver assigned'), el('div', { style:'font-size:17px;font-weight:700' }, st.book.driver.name), el('div', { class:'mono', style:'font-size:14px;font-weight:700;color:var(--teal)' }, st.book.driver.reg + ' · ' + st.book.driver.vehicle.toUpperCase())), el('div', { class:'og two' }, el('button', { type:'button', disabled:st.speaking, class:oc(1,'tl'), onclick: () => { st.shared = true; st.stage = 'verify_driver'; present(); } }, el('div', { class:'ot' }, '1. Yes, Share Pickup')), el('button', { type:'button', disabled:st.speaking, class:oc(2), onclick: () => { st.shared = false; st.stage = 'verify_driver'; present(); } }, el('div', { class:'ot' }, '2. No, Keep Private'))));
      } else if (st.stage === 'verify_driver' && st.book) {
        sp.replaceChildren(el('div', { class:'box', style:'margin-bottom:12px' }, el('div', { style:'font-size:12px;color:var(--muted)' }, 'Verify driver & vehicle match'), el('div', { style:'font-size:17px;font-weight:700' }, st.book.driver.name), el('div', { class:'mono', style:'font-size:16px;font-weight:800' }, st.book.driver.reg)), el('div', { class:'og two' }, el('button', { type:'button', disabled:st.speaking, class:oc(1,'pri'), onclick:showOtp }, el('div', { class:'ot' }, '1. Match · Show OTP')), el('button', { type:'button', disabled:st.speaking, class:oc(2), onclick:reset }, el('div', { class:'ot' }, '2. Cancel Ride'))));
      } else if (st.stage === 'otp_ready' && st.otp) {
        sp.replaceChildren(el('div', { class:'otp' }, el('div', null, el('div', { style:'font-size:12px;color:#A8ADB5' }, 'Boarding OTP · Tell ' + st.book.driver.name + ' after boarding'), el('div', { class:'mono', style:'font-size:38px;font-weight:800;letter-spacing:.22em;margin-top:4px' }, st.otp)), el('div', { style:'font-size:12px;color:#D1D5DB;max-width:210px' }, 'Enter this 4-digit code into Driver Demo Screen.')));
      } else if (st.stage === 'in_progress') {
        sp.replaceChildren(el('div', { style:'display:flex;justify-content:space-between;font-size:14px;font-weight:700;margin-bottom:8px' }, el('span', null, 'Simulated journey underway'), el('span', { class:'mono', style:'color:var(--teal)' }, st.prog + '%')), el('div', { class:'ptrk' }, el('div', { class:'pfil', style:'width:' + st.prog + '%' })), el('p', { style:'font-size:12px;color:var(--muted);margin:8px 0 0' }, 'Announcements at 25%, 50%, 75%, and arrival.'));
      } else if (st.stage === 'arrived' && st.opt) {
        sp.replaceChildren(el('div', { class:'gps', style:'margin-bottom:12px' }, el('div', null, el('div', { style:'font-size:12px;color:var(--minti);font-weight:700' }, 'Destination reached'), el('div', { style:'font-size:20px;font-weight:800;color:#064E3B' }, 'Pay ₹' + st.opt.fare + ' in cash')), el('div', { class:'mono', style:'font-size:28px;font-weight:800;color:var(--minti)' }, '₹' + st.opt.fare)), el('button', { type:'button', disabled:st.speaking, class:oc(1,'dark'), style:'width:100%;justify-content:center', onclick:reset }, '1. Book Another Journey'));
      }

      document.getElementById('log').replaceChildren(...st.log.map((i) => el('div', { class:'li' }, el('div', null, el('strong', { style:'margin-right:6px;color:' + (i.role === 'user' ? 'var(--acc)' : i.role === 'system' ? 'var(--teal)' : 'var(--ink)') }, i.role === 'user' ? 'You:' : i.role === 'system' ? 'Script:' : 'Awaaz:'), i.text), el('span', { class:'mono', style:'font-size:11px;color:#8E939A;flex-shrink:0' }, i.ts))));

      const ns = 'http://www.w3.org/2000/svg', svg = document.createElementNS(ns, 'svg'), seFn = (t, a) => { const n = document.createElementNS(ns, t); for (const [k,v] of Object.entries(a)) n.setAttribute(k, v); return n; };
      svg.setAttribute('viewBox', '0 0 420 190'); svg.setAttribute('style', 'width:100%;height:185px;display:block;background:#F4F1EA');
      if (st.pickup && st.dest) {
        const dL = st.dest.lat - st.pickup.lat, dO = st.dest.lon - st.pickup.lon, m = Math.hypot(dO, dL) || 0.01, ux = dO / m, uy = -dL / m;
        const p1 = { x:Math.max(54,Math.min(366,210-ux*120)), y:Math.max(38,Math.min(155,95-uy*120)) }, p2 = { x:Math.max(54,Math.min(366,210+ux*120)), y:Math.max(38,Math.min(155,95+uy*120)) };
        const c = { x:(p1.x+p2.x)/2-(p2.y-p1.y)*0.16, y:(p1.y+p2.y)/2+(p2.x-p1.x)*0.12 }, t = Math.max(0, Math.min(1, st.prog / 100));
        const d = 'M ' + p1.x + ' ' + p1.y + ' Q ' + c.x + ' ' + c.y + ' ' + p2.x + ' ' + p2.y;
        svg.append(seFn('path', { d, fill:'none', stroke:'#CBD5E1', 'stroke-width':4, 'stroke-dasharray':'6 6' }), seFn('path', { d, fill:'none', stroke:'#0F766E', 'stroke-width':4 }), seFn('circle', { cx:p1.x, cy:p1.y, r:8, fill:'#fff', stroke:'#0F766E', 'stroke-width':3 }), seFn('circle', { cx:p2.x, cy:p2.y, r:8, fill:'#fff', stroke:'#D95D16', 'stroke-width':3 }));
        if (['in_progress','arrived','otp_ready','verify_driver'].includes(st.stage)) svg.append(seFn('circle', { cx:(1-t)*(1-t)*p1.x+2*(1-t)*t*c.x+t*t*p2.x, cy:(1-t)*(1-t)*p1.y+2*(1-t)*t*c.y+t*t*p2.y, r:8, fill:'#D95D16', stroke:'#fff', 'stroke-width':2.5 }));
      } else { const tx = seFn('text', { x:210, y:98, 'text-anchor':'middle', fill:'#5C6168', 'font-size':12 }); tx.textContent = 'Enter route to preview'; svg.append(tx); }
      document.getElementById('map').replaceChildren(
        el('div', { style:'padding:12px 16px;border-bottom:1px solid var(--bd);display:flex;justify-content:space-between;align-items:center' }, el('div', null, el('h2', { style:'font-size:15px' }, 'Route & Tracking'), el('div', { style:'font-size:11px;color:var(--muted)' }, 'Simulated demo · Real OpenStreetMap coords')), st.fares ? el('strong', { class:'mono', style:'font-size:13px' }, st.fares.km + ' km') : null),
        svg,
        el('div', { style:'padding:12px 16px;display:flex;flex-direction:column;gap:6px;font-size:13px' }, el('div', null, el('span', { style:'color:var(--muted);font-size:11px' }, 'Pickup' + (st.pickup?.source === 'gps' ? ' · Live GPS' : '')), el('div', { style:'font-weight:600' }, st.pickup?.name || 'Not set yet')), el('div', null, el('span', { style:'color:var(--muted);font-size:11px' }, 'Destination'), el('div', { style:'font-weight:600' }, st.dest?.name || 'Not set yet')))
      );

      const dc = document.getElementById('driver');
      if (!st.book) dc.replaceChildren(el('h2', { style:'font-size:15px;margin-bottom:6px' }, 'Driver Demo Screen'), el('div', { class:'box', style:'color:var(--muted);font-size:13px' }, 'Book a simulated ride to assign a driver and test 3-attempt OTP verification.'));
      else {
        const cv = ['otp_ready','verify_driver','driver_consent'].includes(st.stage) && !st.dlock;
        const oi = el('input', { type:'text', inputmode:'numeric', maxlength:'4', disabled:!cv, value:st.dotp, placeholder:'0000', style:'letter-spacing:.25em;font-family:JetBrains Mono,monospace;font-size:18px', oninput:(e) => { st.dotp = e.target.value.replace(/\D/g, '').slice(0, 4); document.getElementById('dsb').disabled = !cv || st.dotp.length !== 4; } });
        dc.replaceChildren(
          el('h2', { style:'font-size:15px' }, 'Driver Demo Screen'), el('div', { style:'font-size:12px;color:var(--muted);margin-bottom:10px' }, 'Simulated driver console · 3-attempt OTP lock'),
          el('div', { class:'box', style:'margin-bottom:10px' }, el('div', { class:'kv' }, el('span', { style:'color:var(--muted)' }, 'Driver'), el('strong', null, st.book.driver.name)), el('div', { class:'kv' }, el('span', { style:'color:var(--muted)' }, 'Vehicle'), el('strong', { class:'mono' }, st.book.driver.reg)), el('div', { class:'kv' }, el('span', { style:'color:var(--muted)' }, 'Pickup shared'), el('strong', null, st.shared === true ? 'Yes' : st.shared === false ? 'No' : 'Pending'))),
          (st.stage === 'in_progress' || st.stage === 'arrived') ? el('div', { class:'gps', style:'font-weight:600;color:var(--minti)' }, st.stage === 'arrived' ? 'Ride completed. Collect cash fare.' : 'OTP matched. Trip active.') : el('form', { onsubmit:(e) => { e.preventDefault(); checkOtp(st.dotp); } }, el('label', null, 'Enter 4-digit boarding OTP'), el('div', { class:'row' }, oi, el('button', { id:'dsb', type:'submit', class:'btn dark', disabled:!cv || st.dotp.length !== 4 }, 'Start Trip'))),
          st.dmsg ? el('div', { class:'box', style:'margin-top:8px;font-size:12px;font-weight:600;color:' + (st.derr ? 'var(--red)' : 'var(--minti)') }, st.dmsg) : null
        );
      }
    }

    if ('speechSynthesis' in window) { speechSynthesis.getVoices(); speechSynthesis.addEventListener('voiceschanged', () => {}); }
    document.getElementById('lgrd').replaceChildren(...Object.entries(LANGS).map(([c, x]) => el('button', { type:'button', class:'ob', onclick: () => { document.getElementById('lmdl').classList.add('hid'); switchLang(c); } }, el('div', null, el('div', { class:'ot' }, x[1]), el('div', { class:'os' }, x[0] + (x[2] ? ' · Voice' : ''))))));
    const openEmg = () => { document.getElementById('edet').replaceChildren(el('div', { class:'kv' }, el('span', { style:'color:var(--muted)' }, 'Pickup'), el('strong', null, st.pickup?.name || 'Not set')), el('div', { class:'kv' }, el('span', { style:'color:var(--muted)' }, 'Destination'), el('strong', null, st.dest?.name || 'Not set')), el('div', { class:'kv' }, el('span', { style:'color:var(--muted)' }, 'Driver'), el('strong', null, st.book ? st.book.driver.name + ' (' + st.book.driver.reg + ')' : 'None'))); document.getElementById('emdl').classList.remove('hid'); };
    document.getElementById('nav-l').onclick = document.getElementById('tbl').onclick = () => document.getElementById('lmdl').classList.remove('hid');
    document.getElementById('lcls').onclick = () => document.getElementById('lmdl').classList.add('hid');
    document.getElementById('h112').onclick = document.getElementById('m112').onclick = openEmg;
    document.getElementById('ecls').onclick = () => document.getElementById('emdl').classList.add('hid');
    document.getElementById('tbhf').onclick = () => { st.hf = !st.hf; render(); };
    document.getElementById('tbau').onclick = () => { st.voice = !st.voice; render(); };
    document.getElementById('tbrs').onclick = reset;
    document.getElementById('rep').onclick = document.getElementById('mrep').onclick = () => OPTS.has(st.stage) ? present({ listen:true }) : speakOne(st.prompt);
    document.getElementById('mic').onclick = document.getElementById('mmic').onclick = () => locked() ? null : st.listen ? (stopMic(), render()) : startMic();
    document.getElementById('hlp').onclick = () => !st.speaking && (OPTS.has(st.stage) ? present({ pre:gs().help, enPre:STR.en.help, listen:true }) : speakOne(gs().help, st.lang, STR.en.help));
    document.getElementById('cfrm').onsubmit = (e) => { e.preventDefault(); const i = document.getElementById('cinp'); if (locked() || !i.value.trim()) return; const v = i.value; i.value = ''; handleInput(v); };

    render(); present({ pre: STR.en.hello });
  })();
  </script>
</body>
</html>
