---
title: Vahan Tracker — इस्तेमाल करने का तरीका
---

# Vahan Tracker

BT और used-car purchase वाले केसों में Vahan पर तीन चीज़ें देखनी होती हैं:

- **HPT** — पुराने बैंक की HP हटी या नहीं
- **TO** — गाड़ी का owner बदला या नहीं
- **HPA** — नए बैंक की HP चढ़ी या नहीं

Vahan Tracker एक Chrome extension है जो यह काम एक-एक केस करके आपके साथ करता है। केसों की लिस्ट आपकी टीम की **Google Sheet** में रहती है। Extension Vahan का "Know Your Application Status" पेज खोलता है, गाड़ी नंबर भरता है, और **CAPTCHA आप खुद भरते हैं**। फिर extension Vahan का जवाब पढ़कर Sheet में लिख देता है और अगला केस खोल देता है।

> Extension CAPTCHA को कभी पढ़ता, अंदाज़ा लगाता या भरता नहीं है।

---

## 1. Extension लगाना (हर कंप्यूटर पर एक बार)

1. अपनी टीम के admin से **`vahan-tracker-….zip`** लें और उसे unzip करें। एक फ़ोल्डर बनेगा, जैसे `vahan-tracker-0.5.1`।
2. Chrome में address bar में `chrome://extensions` खोलें।
3. ऊपर दाईं ओर **Developer mode** चालू करें।
4. **Load unpacked** दबाएँ और वही फ़ोल्डर चुनें।
5. ऊपर puzzle (🧩) वाले बटन से **Vahan Tracker** को pin करें। अब उसका icon दबाने पर दाईं ओर **side panel** खुलेगा।

**नया version आए तो:** पुराने फ़ोल्डर की जगह नया फ़ोल्डर रखें और `chrome://extensions` पर Vahan Tracker का ↻ (reload) बटन दबाएँ। या पुराना हटाकर नया फ़ोल्डर फिर से **Load unpacked** करें।

## 2. Google Sheet से जोड़ना (पहली बार)

1. Sheet के मालिक से कहें कि आपके Gmail को Sheet में **Editor** access दे (Sheet का **Share** बटन)।
2. Side panel में अपनी Sheet का link paste करें (Sheet खोलकर address bar से copy करें) और **Google से जोड़ें** दबाएँ।
3. Google की screen खुलेगी। अपना account चुनें।
4. अगर लिखा आए **"Google hasn't verified this app"**, तो नीचे **Advanced** दबाएँ, फिर **Go to Vahan Tracker (unsafe)**। यह screen इसलिए आती है कि app अभी Google से verify नहीं कराया गया है; extension सिर्फ़ आपकी जोड़ी हुई Sheet पढ़ता-लिखता है ([Privacy Policy](privacy.html))।
5. Sheet की permission पर **Allow / Continue** दबाएँ।

जुड़ने के बाद side panel में दिखेगा कि आज कितनी गाड़ियाँ चेक करनी हैं।

- Chrome में कई Google accounts हों तो extension वह account लेता है जिससे Chrome profile में **sync** चालू है। गलत account जुड़ जाए तो side panel में ⚙ → **Google से अलग करें** दबाएँ, या सही Gmail वाले Chrome profile में extension लगाएँ।
- "Checked By" में आपका Gmail अपने आप लिखा जाता है, नाम टाइप नहीं करना पड़ता।

**Sheet नहीं है?** Side panel में **＋ नई Sheet बनाएँ** दबाएँ। आपकी Google Drive में तैयार Sheet बनेगी — टीम की Excel वाले सारे columns (Name, Veh Number, Lendor, Product, RTO, Status, Remarks …) और उनके बाद extension के columns, dropdown और तारीख के format के साथ। उसे टीम के साथ Share करें; बाकी लोग उसका link डालकर जुड़ें।

**पुरानी Sheet से जोड़ा?** जो columns नहीं हैं, extension उन्हें आख़िर में जोड़ देता है; आपके columns और data नहीं बदलते। Excel वाले नाम भी पहचाने जाते हैं: **Veh Number** = गाड़ी नंबर, **Name** = ग्राहक, **Lendor** = नया बैंक, **Product** = केस का प्रकार।

## 3. रोज़ का इस्तेमाल

1. Extension का icon दबाएँ और **▶ चेक शुरू करें** दबाएँ।
2. Vahan का पेज खुलेगा। गाड़ी नंबर भरा होगा और CAPTCHA वाला box नारंगी घेरे में होगा।
3. **CAPTCHA टाइप करें और Enter दबाएँ।** Extension Vahan की सारी applications पढ़ता है, ज़रूरी "Click here for details" खुद खोलता है, नतीजा Sheet में लिखता है और कुछ सेकंड बाद अगला केस खोल देता है।
4. CAPTCHA गलत हुआ तो ऊपर की पट्टी में **"CAPTCHA गलत था"** आएगा। नया CAPTCHA भरकर फिर Enter दबाएँ — केस वही रहेगा।
5. रोकना हो या कोई केस छोड़ना हो तो Vahan पेज की ऊपर वाली पट्टी में **रोकें** / **छोड़ें** बटन हैं। बाद में side panel में **▶ जारी रखें** दबाएँ।

**टीम में कई लोग एक साथ:** हर केस खोलने से पहले extension Sheet के **Checking Now** column में आपका email लिख देता है। दूसरों का extension वह केस छोड़कर अगला ले लेता है। आप रोकें/छोड़ें दबाएँ या browser बंद हो जाए, तो यह निशान हट जाता है (ज़्यादा से ज़्यादा 10 मिनट में)।

**20 घंटे का नियम:** जो केस पिछले 20 घंटे में चेक हो चुका है, वह लिस्ट में नहीं आता। उसे फिर से देखना हो तो side panel में **↻ ये N केस भी दोबारा चेक करें** दबाएँ। Sheet में कुछ बदलने की ज़रूरत नहीं।

## 4. Sheet में क्या लिखा जाता है

हर काम (HPT, TO, HPA) के लिए **चार अलग columns** भरते हैं, ताकि आप Sheet में **filter** लगा सकें — जैसे "HPT = Pending" वाले सारे केस, या किसी तारीख के बाद Done हुए केस।

| Column | क्या लिखा जाता है |
|---|---|
| **HPT** | एक शब्द: `Done`, `Pending`, `Rejected` या `Not filed` |
| **HPT Date** | असली तारीख: Done हो तो approve होने की, नहीं तो application की तारीख |
| **HPT Remark** | कहाँ अटका है, कौन-सा दफ़्तर, Vahan की remark — जैसे `at verification · SDM Lopoke · Form 29 not signed` |
| **HPT Appl No** | Vahan की सबसे नई HPT application का नंबर |
| **TO, TO Date, TO Remark, TO Appl No** | यही, ownership transfer के लिए |
| **HPA, HPA Date, HPA Remark, HPA Appl No** | यही, नए बैंक की HP के लिए |
| **RC** | `Posted` (नई RC डाक से भेजी गई) या `Printed` (बनी, अभी भेजी नहीं) |
| **RC Date** | RC भेजने / छपने की तारीख |
| **Post No** | India Post का tracking नंबर — इससे नई RC की delivery देख सकते हैं |
| **RTO** | खाली हो तो Vahan से दफ़्तर का नाम भर दिया जाता है; आपका लिखा कभी नहीं बदलता |
| **Vahan Result** | सारी बातें एक जगह, application numbers के साथ |
| **Last Checked** | कब चेक हुआ |
| **Checked By** | किसके Gmail से चेक हुआ |
| **Checking Now** | अभी कौन चेक कर रहा है (extension खुद भरता और हटाता है) |
| **Vahan History** tab | हर check का पूरा रिकॉर्ड |

Remark में ये बातें भी मिल सकती हैं:

| Remark में | मतलब |
|---|---|
| `last one 12-Mar-2022 = old loan` | (HPA = `Not filed`) HPA मिली, पर वह सबसे नई HPT/TO से पुरानी है, यानी पुराने loan की। नए बैंक की HPA अभी नहीं चढ़ी |
| `… · last check kept` | इस बार Vahan ने सब कुछ नहीं दिखाया (पेज या details समय पर नहीं खुले)। इसलिए पिछली बार का status, तारीख और Appl No वैसे ही रखे गए — कोई `Done` गलती से `Pending` नहीं बनता। केस बाद में दोबारा चेक करें |

**Vahan Result** का नमूना:

```
HPT: Done 21-Sep-2026 · PB260817V6719547
TO: Done 04-Dec-2026 · PB261203V6672810
HPA: Done 07-Dec-2026 · PB261206V7214104
RC: printed 09-Dec-2026 · posted 11-Dec-2026, post no. TA301426155IN · PB261206V7214104
```

Fees, अफ़सरों के नाम और पुरानी applications जानबूझकर नहीं लिखी जातीं।

**सिर्फ़ गाड़ी नंबर से Vahan पर क्या नहीं मिलता:** मालिक का नाम, मोबाइल, dealer, lender, loan की रकम या गाड़ी का model। Vahan यह सब सिर्फ़ chassis और engine नंबर के साथ दिखाता है, इसलिए ये columns टीम ही भरती है।

## 5. आप Sheet में क्या भरें

| Column | क्या करें |
|---|---|
| **Veh Number** (या Registration No) | गाड़ी नंबर — **बस यही ज़रूरी है**। spaces या hyphen चलेंगे (`PB 08-EU 0689`) |
| **Application No** | हो तो भरें; तब Vahan पर इसी से खोज होगी |
| **Product** (या Case Type) | dropdown से: `Used Car Purchase`, `Used Car Refinance`, `Commercial`, `Multiplier` |
| **Status** | आपकी टीम का अपना column — extension इसे कभी नहीं बदलता। केस पूरा होने पर `Closed` लिखें; उसके बाद वह केस चेक नहीं होगा |
| **Case ID** | अपने आप भरता है — **इसे न बदलें**, और row copy करें तो Case ID मिटा दें |

Sheet को sort करना, rows ऊपर-नीचे करना या नई rows जोड़ना सुरक्षित है — चेक के बीच में भी। नतीजा row के नंबर से नहीं, उस row पर लगे एक छिपे निशान से लिखा जाता है, जो सेव के बाद अपने आप हट जाता है।

> अभी extension केस को अपने आप `Closed` नहीं करता। HPT / TO / HPA देखकर Status में `Closed` आप खुद लिखें।

## 6. जब कुछ गड़बड़ हो

| दिक्कत | क्या करें |
|---|---|
| "Google hasn't verified this app" | **Advanced → Go to Vahan Tracker (unsafe)** दबाएँ (ऊपर step 2.4) |
| "access blocked" या "Error 403" | Admin को बताएँ |
| "इस Google account को Sheet में edit का access नहीं है" | Sheet के मालिक से अपने Gmail के लिए **Editor** access माँगें |
| "किसी भी tab की पहली row में Registration No नहीं मिला" | केसों वाले tab की पहली row में column के नाम हों |
| "Sheet की row का गाड़ी नंबर बदल गया है" | जाँच के बीच किसी ने row का नंबर बदला। नतीजा गलत गाड़ी पर न जाए, इसलिए सेव रोका गया — केस दोबारा चलाएँ |
| "यह केस Sheet में 2 rows में है" | किसी ने row copy की और Case ID भी साथ copy हो गया। एक row हटाएँ (या उसका Case ID मिटाएँ), फिर केस दोबारा चलाएँ |
| "Sheet की rows इसी समय बार-बार हिल रही हैं" | उसी पल कोई Sheet बार-बार sort कर रहा था। थोड़ी देर बाद फिर चलाएँ, केस फिर से आएगा |
| Vahan का home page खुल गया | कुछ न करें; extension खुद वापस status पेज पर ले जाता है। न हो तो side panel में **▶ जारी रखें** दबाएँ |
| "फ़ॉर्म नहीं भर पाए" | Vahan ने अपना पेज बदला है — admin को बताएँ |

---

[Privacy Policy](privacy.html)
