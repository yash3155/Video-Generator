# Chapter 9 Part 1: OIS Discounting, CVA, DVA & FVA

## Scene 0: Why Banks Abandoned LIBOR Discounting

_Problem-first hook introducing pre-2007 LIBOR risk, OIS discounting, and the Chapter 9 roadmap_

**s00b1** (novice; facts F01)

- en: Why did global banks suddenly abandon their longtime interbank benchmark rate to discount derivatives after 2008? If that benchmark worked smoothly for decades, what broke inside swap valuation?
- hi: 2008 के बाद वैश्विक बैंकों ने डेरिवेटिव डिस्काउंटिंग के लिए अपनी पुरानी अंतरबैंक संदर्भ दर को अचानक क्यों छोड़ दिया? यदि वह दर दशकों तक ठीक काम करती रही, तो स्वैप मूल्यांकन में क्या गड़बड़ी आई?
- on screen: Novice asks why derivatives desks abandoned their long-trusted benchmark rate after 2008

**s00b2** (mentor; facts F01)

- en: Before 2007, desks discounted swaps using the London Interbank Offered Rate, or LIBOR, which means an unsecured interbank borrowing rate formerly treated as a risk-free benchmark carrying hidden bank default and liquidity risk.
- hi: 2007 से पहले ट्रेडिंग डेस्क लंदन इंटरबैंक ऑफर्ड रेट यानी लिबोर से स्वैप डिस्काउंट करते थे, जिसका अर्थ है बिना जमानत अंतरबैंक उधार दर जिसमें छिपा बैंक डिफ़ॉल्ट और तरलता जोखिम शामिल था।
- on screen: Mentor reveals LIBOR carried unsecured bank default and liquidity risk

**s00b3** (mentor; facts F01, F02)

- en: When credit markets froze, desks shifted to an Overnight Indexed Swap, or OIS, which is a swap exchanging a fixed interest rate for the geometric average of overnight central bank rates.
- hi: जब क्रेडिट बाजार थम गए, तब डेस्क ओवरनाइट इंडेक्स्ड स्वैप यानी ओआईएस पर आ गए, जिसका अर्थ है केंद्रीय बैंक की रातोंरात दरों के ज्यामितीय औसत के बदले निश्चित ब्याज दर का स्वैप।
- on screen: Introduce Overnight Indexed Swap (OIS) as the overnight collateralized discount benchmark

**s00b4** (mentor; facts F01, F04)

- en: In Chapter 9 Part 1, we trace collateralized discounting, multi-curve swap pricing, counterparty credit and funding valuation adjustments, and the global benchmark transition reshaping modern derivatives desks.
- hi: अध्याय 9 के भाग 1 में हम कोलैटरल डिस्काउंटिंग, मल्टी-कर्व स्वैप मूल्य निर्धारण, काउंटरपार्टी क्रेडिट व फंडिंग समायोजन और वैश्विक संदर्भ दर बदलाव को विस्तार से समझेंगे।
- on screen: Preview Chapter 9 roadmap with whereWeAre indicator at current 0

## Scene 1: The LIBOR-OIS Spread Shock of 2008

_Stat counter showing the LIBOR-OIS spread jumping from 10 bps to 364 bps (36.4x) in October 2008_

**s01b1** (mentor; facts F02, F03)

- en: Market stress is measured in basis points, which means hundredths of one percent used for small interest rate spreads. In calm markets, the LIBOR-OIS spread, the gap between unsecured LIBOR and overnight OIS rates reflecting interbank credit stress, sits near 10 to 15 basis points.
- hi: बाजार तनाव को बेसिस पॉइंट्स में मापा जाता है, जिसका अर्थ है ब्याज दर अंतर मापने के लिए एक प्रतिशत का सौवां हिस्सा। शांत बाजार में लिबोर-ओआईएस स्प्रेड यानी अंतरबैंक क्रेडिट तनाव का अंतर केवल 10 से 15 बेसिस पॉइंट्स रहता है।
- on screen: Introduce basis points and LIBOR-OIS spread with calm 10 bps baseline stat

**s01b2** (mentor; facts F03)

- en: During the October 2008 Lehman collapse, interbank trust evaporated overnight. That LIBOR-OIS spread exploded upward to 364 basis points, signaling acute bank default fear and severe wholesale funding illiquidity across global swap desks.
- hi: अक्टूबर 2008 में लेहमन पतन के दौरान बैंकों का आपसी भरोसा रातोंरात खत्म हो गया। यह लिबोर-ओआईएस स्प्रेड उछलकर 364 बेसिस पॉइंट्स पर पहुंच गया, जिसने भारी बैंक डिफ़ॉल्ट भय और तरलता संकट दिखाया।
- on screen: Reveal October 2008 Lehman crisis spike to 364 basis points

**s01b3** (mentor; facts F03)

- en: Dividing 364 by the normal 10 basis point baseline yields a 36.4 times jump. That dramatic surge proved unsecured interbank borrowing rates could never again serve as risk-free discount benchmarks.
- hi: 364 को सामान्य 10 बेसिस पॉइंट स्तर से भाग देने पर 36.4 गुना उछाल मिलता है। इस भारी बढ़ोतरी ने साबित कर दिया कि असुरक्षित अंतरबैंक उधार दरें कभी जोखिम-मुक्त डिस्काउंट मानक नहीं बन सकतीं।
- on screen: Highlight 36.4x spread explosion factor proving LIBOR lost risk-free status

## Scene 2: Why ISDA CSAs Mandate OIS Discounting

_Causal chain proving why ISDA CSA daily variation margin makes OIS discounting mandatory_

**s02b1** (mentor; facts F04)

- en: Most over-the-counter swaps sit under a standard International Swaps and Derivatives Association, or ISDA, agreement from the global derivatives trade body. Paired with it, a Credit Support Annex, or CSA, governs daily cash collateral transfers.
- hi: अधिकांश ओवर-द-काउंटर स्वैप इंटरनेशनल स्वैप्स एंड डेरिवेटिव्स एसोसिएशन यानी आइएसडीए मानक अनुबंध के तहत होते हैं, जिसे डेरिवेटिव नियम बनाने वाले वैश्विक संगठन ने तैयार किया है, और इसके साथ क्रेडिट सपोर्ट एनेक्स यानी सीएसए दैनिक नकद जमानत तय करता है।
- on screen: Show ISDA Credit Support Annex (CSA) collateral condition and daily variation margin action

**s02b2** (mentor; facts F04)

- en: Under a CSA, counterparties exchange variation margin, which means daily cash collateral transferred to cover mark-to-market swap value changes. Because posted cash collateral strictly earns the overnight central bank rate, derivative funding ties directly to overnight rates.
- hi: सीएसए के तहत दोनों पक्ष वेरिएशन मार्जिन का आदान-प्रदान करते हैं, जिसका अर्थ है स्वैप के दैनिक बाजार मूल्य बदलाव को ढकने के लिए दी जाने वाली नकद जमानत। इस जमानत पर केवल रातोंरात केंद्रीय बैंक दर से ब्याज मिलता है।
- on screen: Reveal overnight interest mechanism and no-arbitrage funding result

**s02b3** (mentor; facts F04)

- en: By arbitrage-free pricing, every cash flow funded by overnight-remunerated collateral must be discounted at that exact overnight rate. Consequently, OIS discounting becomes mathematically mandatory whenever daily cash variation margin governs a swap.
- hi: आर्बिट्रेज-मुक्त मूल्य निर्धारण के अनुसार, रातोंरात ब्याज पाने वाले कोलैटरल से जुड़े हर नकद प्रवाह को उसी रातोंरात दर से डिस्काउंट करना होता है। इसलिए सीएसए स्वैप में ओआईएस डिस्काउंटिंग गणितीय रूप से अनिवार्य हो जाती है।
- on screen: Conclude with mandatory OIS zero-curve discounting consequence

## Scene 3: Single-Curve Trap vs. Multi-Curve Reality

_Misconception split contrasting the single-curve LIBOR trap with the Multi-Curve Framework_

**s03b1** (mentor; facts F01, F05)

- en: Before 2008, traders fell into a single-curve trap. They projected future floating swap coupons and discounted all resulting cash flows using one identical LIBOR curve, ignoring bank credit risk embedded inside interbank borrowing rates.
- hi: 2008 से पहले कई ट्रेडर सिंगल-कर्व जाल में फंस गए। वे भविष्य के फ्लोटिंग स्वैप कूपन का अनुमान लगाने और सभी नकद प्रवाहों को डिस्काउंट करने के लिए एक ही लिबोर वक्र उपयोग करते थे, जिससे बैंक जोखिम अनदेखा रह जाता था।
- on screen: Expose single-curve LIBOR novice trap projecting and discounting on one curve

**s03b2** (mentor; facts F05)

- en: Modern desks adopt the Multi-Curve Framework, which means projecting floating coupons on tenor forward curves while discounting all cash flows on one OIS zero curve. Tenor curves track each Interbank Offered Rate, or IBOR, an unsecured interbank benchmark rate across currencies.
- hi: आधुनिक डेस्क मल्टी-कर्व फ्रेमवर्क अपनाते हैं, जिसका अर्थ है अलग अवधि के फॉरवर्ड कर्व पर कूपन अनुमान लगाना और एकल ओआईएस जीरो कर्व पर डिस्काउंट करना। फॉरवर्ड कर्व इंटरबैंक ऑफर्ड रेट यानी आईबोर पर चलते हैं, जो मुद्राओं की असुरक्षित अंतरबैंक दरें हैं।
- on screen: Present Multi-Curve Framework using tenor IBOR forward curves and OIS discounting

**s03b3** (mentor; facts F05)

- en: Decoupling projection from discounting removes the single-curve bias cleanly. Tenor forward curves reflect floating coupon expectations accurately, while the continuous OIS zero curve values every cash flow consistently.
- hi: कूपन अनुमान और डिस्काउंटिंग को अलग करने से सिंगल-कर्व त्रुटि समाप्त हो जाती है। अलग अवधि के फॉरवर्ड कर्व फ्लोटिंग भुगतान सही दिखाते हैं, जबकि सतत ओआईएस जीरो कर्व हर नकद प्रवाह का सही वर्तमान मूल्य निकालता है।
- on screen: Display verdict confirming separate projection and discount curves eliminate mispricing

## Scene 4: Deconstructing Credit Valuation Adjustment (CVA)

_Formula breakdown of CVA = (1 - R) sum v(ti) EPE(ti) qi with LGD, discount factor, and exposure_

**s04b1** (mentor; facts F06)

- en: Without collateral, counterparty default requires Credit Valuation Adjustment, or CVA, meaning a deduction from risk-free derivative value measuring expected loss if the counterparty defaults. One minus recovery rate gives Loss Given Default, or LGD, the fraction permanently lost upon default.
- hi: बिना जमानत वाले सौदों में काउंटरपार्टी डिफ़ॉल्ट जोखिम के लिए क्रेडिट वैल्यूएशन एडजस्टमेंट यानी सीवीए घटाया जाता है, जिसका अर्थ है डिफ़ॉल्ट से होने वाली संभावित हानि। एक में से रिकवरी दर घटाने पर लॉस गिवन डिफ़ॉल्ट यानी एलजीडी मिलता है।
- on screen: Introduce CVA and Loss Given Default (1 - R) term on the formula breakdown

**s04b2** (mentor; facts F06)

- en: Inside the summation, the OIS discount factor brings future losses back to today. Expected Positive Exposure, or EPE, means the probability-weighted average positive market value owed by a counterparty at a future date.
- hi: योग चिह्न के भीतर ओआईएस डिस्काउंट कारक भविष्य के नुकसान को आज के मूल्य पर लाता है। एक्सपेक्टेड पॉजिटिव एक्सपोजर यानी ईपीई का अर्थ है किसी भावी तिथि पर काउंटरपार्टी द्वारा देय औसत धनात्मक बाजार मूल्य।
- on screen: Highlight OIS discount factor v and Expected Positive Exposure (EPE)

**s04b3** (mentor; facts F06)

- en: Finally, marginal default probability weights each future interval so CVA sums expected losses across the contract's life. Over one period, multiplying Loss Given Default, OIS discount factor, EPE, and default probability yields CVA.
- hi: अंत में, सीमांत डिफ़ॉल्ट संभावना हर समय अंतराल को भार देती है ताकि सीवीए पूरे अनुबंध की संभावित क्रेडिट हानि जोड़ सके। एक अवधि के लिए एलजीडी, डिस्काउंट कारक, ईपीई और डिफ़ॉल्ट संभावना का गुणनफल सीवीए देता है।
- on screen: Explain marginal default probability q summed across future intervals

## Scene 5: Worked Example: Single-Period CVA Pricing

_Worked example computing $117,600 single-period CVA from $10,000,000 EPE with prediction prompt_

**s05b1** (mentor; facts F06, F11)

- en: Let us apply the CVA formula to a concrete uncollateralized swap. Assume Expected Positive Exposure is $10,000,000, recovery rate is 40% (0.40), the 1-year OIS discount factor is 0.98, and marginal default probability is 2.0% (0.02).
- hi: आइए बिना जमानत वाले स्वैप पर सीवीए सूत्र लागू करें। मान लें एक्सपेक्टेड पॉजिटिव एक्सपोजर $10,000,000 है, रिकवरी दर 40% (0.40), 1-वर्षीय ओआईएस डिस्काउंट कारक 0.98 और सीमांत डिफ़ॉल्ट संभावना 2.0% (0.02) है।
- on screen: Display four inputs: $10,000,000 EPE, 0.40 recovery, 0.98 OIS factor, 0.02 default probability

**s05b2** (mentor; facts F06, F11)

- en: First, one minus 0.40 gives 0.60 LGD, and multiplying 0.98 by $10,000,000 and 0.02 gives $196,000 discounted exposure. Predict before finishing: when 0.60 scales $196,000, will final CVA land above half of $196,000 or below half?
- hi: पहले एक में से 0.40 घटाने पर 0.60 एलजीडी मिलता है, और 0.98 को $10,000,000 व 0.02 से गुणा करने पर $196,000 मिलता है। आगे बढ़ने से पहले अनुमान लगाएं: 0.60 से गुणा करने पर अंतिम सीवीए $196,000 के आधे से अधिक होगा या कम?
- on screen: Compute 0.60 LGD and $196,000 discounted exposure, then pose prediction question

**s05b3** (mentor; facts F06, F11)

- en: Because 0.60 exceeds 0.50, CVA lands above half: multiplying 0.60 Loss Given Default by $196,000 discounted expected exposure produces exactly $117,600, which is deducted from the swap's risk-free value.
- hi: चूंकि 0.60 आधे से बड़ा है, इसलिए सीवीए आधे से अधिक आता है: 0.60 एलजीडी को $196,000 से गुणा करने पर ठीक $117,600 सीवीए प्राप्त होता है, जिसे स्वैप के जोखिम-मुक्त मूल्य से घटाया जाता है।
- on screen: Reveal final $117,600 CVA deduction and confirm conclusion

## Scene 6: DVA Paradox, FVA & The Complete XVA Stack

_Progressive cards explaining DVA own-default paradox, FVA margin funding, and MVA, KVA, XVA_

**s06b1** (mentor; facts F07)

- en: Counterparty risk runs both ways. Debit Valuation Adjustment, or DVA, means a value increase reflecting the institution's own default probability on its derivative liabilities. Paradoxically, when a bank's own credit worsens, accounting DVA books a paper gain.
- hi: काउंटरपार्टी जोखिम दोनों तरफ काम करता है। डेबिट वैल्यूएशन एडजस्टमेंट यानी डीवीए का अर्थ है संस्थान की अपनी डिफ़ॉल्ट संभावना के कारण देनदारियों के मूल्य में बढ़ोतरी। विडंबना यह है कि बैंक की अपनी साख गिरने पर डीवीए कागजी लाभ दिखाता है।
- on screen: Reveal card 1: Debit Valuation Adjustment (DVA) and the own-credit paradox

**s06b2** (mentor; facts F07)

- en: Next comes Funding Valuation Adjustment, or FVA, which is the cost of borrowing unsecured cash above the overnight rate to fund uncollateralized positions and variation margin. Unlike theoretical DVA gains, FVA represents real treasury funding expenses.
- hi: इसके बाद फंडिंग वैल्यूएशन एडजस्टमेंट यानी एफवीए आता है, जिसका अर्थ है बिना जमानत वाली पोजीशन और वेरिएशन मार्जिन को फंड करने के लिए ओवरनाइट दर से ऊपर उधार लेने की वास्तविक लागत।
- on screen: Reveal card 2: Funding Valuation Adjustment (FVA) for uncollateralized margin

**s06b3** (mentor; facts F07)

- en: Upfront initial margin, which means an upfront collateral buffer posted to absorb losses while replacing a defaulting counterparty, drives Margin Valuation Adjustment, or MVA, its lifetime funding cost. Adding Capital Valuation Adjustment, or KVA, for regulatory capital completes Valuation Adjustments, or XVA.
- hi: शुरुआती सुरक्षा जमानत यानी इनिशियल मार्जिन को फंड करने की आजीवन लागत मार्जिन वैल्यूएशन एडजस्टमेंट यानी एमवीए कहलाती है। नियामक पूंजी लागत यानी केवीए घटाने पर संपूर्ण वैल्यूएशन एडजस्टमेंट्स यानी एक्सवीए ढांचा पूरा होता है।
- on screen: Reveal card 3: MVA, KVA, and holistic XVA pricing equation

## Scene 7: Post-LIBOR Transition to Global RFRs

_Diagram flow tracing LIBOR manipulation to global RFR transition (SOFR, SONIA, ESTR, TONA) and ISDA fallbacks_

**s07b1** (mentor; facts F08)

- en: Beyond credit spreads, LIBOR collapsed completely after a manipulation scandal and severe market illiquidity proved that bank panel estimates were unreliable, prompting global regulators to mandate a permanent phase-out.
- hi: क्रेडिट स्प्रेड के अलावा, हेरफेर घोटाले और बाजार अतरलता ने साबित किया कि बैंकों के अनुमान पर आधारित लिबोर भरोसेमंद नहीं रहा, जिसके बाद वैश्विक नियामकों ने इसे स्थायी रूप से समाप्त करने का निर्देश दिया।
- on screen: Show LIBOR manipulation scandal leading to regulatory phase-out

**s07b2** (mentor; facts F08)

- en: Regulators replaced LIBOR with nearly Risk-Free Rates, or RFRs, meaning overnight benchmarks backed by ISDA fallback spreads. For US dollars, the Secured Overnight Financing Rate, or SOFR, tracks overnight Treasury repo transactions.
- hi: नियामकों ने लिबोर की जगह लगभग जोखिम-मुक्त दरें यानी आरएफआर लागू कीं और पुराने सौदों के लिए आइएसडीए फॉलबैक स्प्रेड जोड़े। अमेरिकी डॉलर के लिए सिक्योर्ड ओवरनाइट फाइनेंसिंग रेट यानी सोफर ट्रेजरी रेपो लेनदेन पर चलता है।
- on screen: Introduce Risk-Free Rates (RFR), SOFR, and ISDA fallback spreads

**s07b3** (mentor; facts F02, F08)

- en: Alongside SOFR, Sterling Overnight Index Average, or SONIA, serves British pounds as an overnight benchmark, Euro Short-Term Rate, or ESTR, serves euros, and Tokyo Overnight Average Rate, or TONA, anchors Japanese yen derivatives.
- hi: सोफर के साथ ब्रिटिश पाउंड के लिए स्टर्लिंग ओवरनाइट इंडेक्स एवरेज यानी सोनिया, यूरो के लिए यूरो शॉर्ट-टर्म रेट यानी एस्टर और जापानी येन के लिए टोक्यो ओवरनाइट एवरेज रेट यानी टोना प्रमुख वैश्विक मानक बन गए हैं।
- on screen: Complete global RFR flow with SONIA, ESTR, and TONA

## Scene 8: Guided Walkthrough: The Six-Part XVA Stack

_Guided table walkthrough of holistic XVA pricing turning $12.5M risk-free value into $11.55M_

**s08b1** (mentor; facts F07, F09)

- en: Let us walk through a guided 5-year swap XVA valuation together. Starting from a $12.5M risk-free OIS value, subtracting $0.8M CVA leaves $11.7M, and adding $0.3M DVA brings the credit-adjusted subtotal to $12.0M.
- hi: आइए 5-वर्षीय स्वैप के लिए संपूर्ण एक्सवीए गणना का अभ्यास करें। $12.5M जोखिम-मुक्त ओआईएस मूल्य से $0.8M सीवीए घटाने पर $11.7M बचता है, और $0.3M डीवीए जोड़ने पर उप-योग $12.0M पहुंचता है।
- on screen: Show row 1: $12.5M risk-free swap minus $0.8M CVA plus $0.3M DVA equals $12.0M

**s08b2** (mentor; facts F07, F09)

- en: Next, we deduct funding and initial margin expenses. Subtracting $0.2M FVA lowers the price to $11.8M, and subtracting $0.1M MVA brings the running valuation down to $11.7M.
- hi: इसके बाद फंडिंग और इनिशियल मार्जिन खर्च घटाते हैं। $0.2M एफवीए घटाने पर मूल्य $11.8M होता है, और $0.1M एमवीए घटाने पर चलित मूल्यांकन $11.7M पर आ जाता है।
- on screen: Show row 2: deduct $0.2M FVA and $0.1M MVA to reach $11.7M

**s08b3** (mentor; facts F07, F09)

- en: Finally, deducting $0.15M KVA for regulatory capital cost yields an all-in derivative price of $11.55M. This guided six-part XVA stack shows how credit, funding, and capital reduce risk-free value.
- hi: अंत में, नियामक पूंजी लागत के लिए $0.15M केवीए घटाने पर डेरिवेटिव की कुल कीमत $11.55M निकलती है। यह छह-चरणीय एक्सवीए गणना दिखाती है कि क्रेडिट, फंडिंग और पूंजी जोखिम-मुक्त मूल्य को कैसे समायोजित करते हैं।
- on screen: Highlight row 3: deduct $0.15M KVA for $11.55M total XVA price

## Scene 9: Active Recall: Holistic XVA Swap Valuation

_Interactive 3-beat quiz calculating $7.45M total XVA price from an $8.0M 3-year swap_

**s09b1** (mentor; facts F07, F10)

- en: Now apply the complete XVA equation independently. A 3-year swap carries an $8.0M risk-free OIS value, $0.5M CVA, $0.2M DVA, $0.1M FVA, $0.05M MVA, and $0.1M KVA. What is its total adjusted price?
- hi: अब स्वयं संपूर्ण एक्सवीए समीकरण हल करें। एक 3-वर्षीय स्वैप का जोखिम-मुक्त ओआईएस मूल्य $8.0M, सीवीए $0.5M, डीवीए $0.2M, एफवीए $0.1M, एमवीए $0.05M और केवीए $0.1M है। इसका कुल समायोजित मूल्य क्या होगा?
- on screen: Present 3-year swap XVA quiz scenario with $8.0M V0 and four options

**s09b2** (mentor; facts F07, F10)

- en: Pause and verify every sign carefully: subtract CVA, add DVA, then subtract FVA, MVA, and KVA from $8.0M before choosing.
- hi: रुकें और हर चिह्न ध्यान से जांचें: $8.0M में से सीवीए घटाएं, डीवीए जोड़ें, और फिर एफवीए, एमवीए व केवीए घटाकर सही विकल्प चुनें।
- on screen: Hold 3.5-second thinking pause for independent arithmetic

**s09b3** (mentor; facts F07, F10)

- en: Option B is right: $7.45M. Starting from $8.0M, subtracting $0.5M CVA, adding $0.2M DVA, and deducting $0.1M FVA, $0.05M MVA, and $0.1M KVA yields $7.45M, whereas $7.50M omits MVA, $7.95M omits CVA, and $8.45M adds CVA.
- hi: विकल्प बी सही है: $7.45M। $8.0M से $0.5M सीवीए घटाने, $0.2M डीवीए जोड़ने और $0.1M एफवीए, $0.05M एमवीए तथा $0.1M केवीए घटाने पर $7.45M आता है, जबकि $7.50M, $7.95M और $8.45M गलत विकल्प हैं।
- on screen: Reveal Option B $7.45M and explain $7.50M, $7.95M, $8.45M distractors

## Scene 10: Chapter 9 Synthesis & Bridge to Chapter 10

_Technical panel synthesizing Chapter 9 and bridging forward to Chapter 10 Option Types, Positions & Contract Specifications_

**s10b1** (mentor; facts F04, F05)

- en: Chapter 9 connects collateral rules directly to curve architecture: daily variation margin earning overnight interest under ISDA CSAs mandated OIS discounting, while the Multi-Curve Framework separated tenor coupon projection from continuous OIS discounting.
- hi: अध्याय 9 जमानत नियमों को सीधे वक्र संरचना से जोड़ता है: आइएसडीए सीएसए के तहत दैनिक वेरिएशन मार्जिन पर रातोंरात ब्याज ने ओआईएस डिस्काउंटिंग को अनिवार्य किया, और मल्टी-कर्व फ्रेमवर्क ने कूपन अनुमान व डिस्काउंटिंग को अलग किया।
- on screen: Synthesize OIS/CSA discounting and Multi-Curve separation pillars

**s10b2** (mentor; facts F07, F08)

- en: Together with OIS discounting and multi-curve pricing, holistic XVA adjusts price for credit, debit, funding, margin, and capital costs as global RFRs—SOFR, SONIA, ESTR, and TONA—replace LIBOR across overnight swap markets.
- hi: बिना जमानत वाले सौदों में संपूर्ण एक्सवीए ढांचा सीवीए, एफवीए, एमवीए व केवीए घटाकर डीवीए जोड़ता है, और नियामकों ने लिबोर से सोफर, सोनिया, एस्टर व टोना की ओर बदलाव पूरा किया।
- on screen: Synthesize holistic XVA pricing and post-LIBOR RFR transition

**s10b3** (mentor; facts F01, F08)

- en: Next in Chapter 10 Part 1, we enter options markets to examine option types, call and put positions, payoff profiles, margin rules, and standard contract specifications.
- hi: आगे अध्याय 10 के भाग 1 में हम ऑप्शन बाजारों में प्रवेश करेंगे और ऑप्शन के प्रकार, कॉल व पुट पोजीशन, पेऑफ प्रोफाइल, मार्जिन नियम तथा कॉन्ट्रैक्ट विशिष्टताओं का अध्ययन करेंगे।
- on screen: Bridge forward to Chapter 10 Part 1 Option Types, Positions & Contract Specifications

## Scene 11: Summary Thread: Eight OIS & XVA Rules

_Fixed 6-beat summary thread codifying all 8 rules of OIS discounting, Multi-Curve pricing, XVA, and RFRs_

**s11b1** (mentor; facts F01)

- en: Let us consolidate all 8 essential rules from Chapter 9 Part 1 on OIS discounting, multi-curve swap pricing, holistic XVA valuation, and post-LIBOR benchmark reform.
- hi: आइए अध्याय 9 भाग 1 से ओआईएस डिस्काउंटिंग, मल्टी-कर्व स्वैप मूल्य निर्धारण, संपूर्ण एक्सवीए मूल्यांकन और लिबोर के बाद के सुधारों के सभी 8 प्रमुख नियमों को संक्षेप में दोहराएं।
- on screen: Introduce 8 rules summary thread for Chapter 9 Part 1

**s11b2** (mentor; facts F01, F02, F03)

- en: Rule 1 warns that unsecured LIBOR carries bank default and liquidity risk, breaking risk-free discounting. Rule 2 defines OIS tracking overnight central bank rates, with the LIBOR-OIS spread spiking 36.4x in 2008.
- hi: नियम 1 बताता है कि असुरक्षित लिबोर में बैंक डिफ़ॉल्ट और तरलता जोखिम होता है। नियम 2 के अनुसार ओआईएस रातोंरात केंद्रीय बैंक दरों को मापता है, और 2008 में लिबोर-ओआईएस स्प्रेड 36.4 गुना उछला था।
- on screen: Display Rules 1 and 2 covering LIBOR credit risk and OIS spread gauge

**s11b3** (mentor; facts F04, F05)

- en: Rule 3 shows ISDA CSAs pay overnight interest on daily variation margin, mandating OIS discounting. Rule 4 applies Multi-Curve pricing, projecting floating coupons on tenor IBOR curves and discounting on OIS.
- hi: नियम 3 दिखाता है कि आइएसडीए सीएसए दैनिक वेरिएशन मार्जिन पर रातोंरात ब्याज देते हैं, जिससे ओआईएस डिस्काउंटिंग अनिवार्य होती है। नियम 4 मल्टी-कर्व मूल्य निर्धारण में कूपन अनुमान और ओआईएस डिस्काउंट को अलग रखता है।
- on screen: Display Rules 3 and 4 covering CSA discounting and Multi-Curve separation

**s11b4** (mentor; facts F06, F07)

- en: Rule 5 computes CVA counterparty default loss from LGD, OIS discount factor, EPE, and default probability. Rule 6 contrasts DVA own-default accounting relief against FVA unsecured margin borrowing charges.
- hi: नियम 5 एलजीडी, ओआईएस डिस्काउंट, ईपीई और डिफ़ॉल्ट संभावना से सीवीए हानि की गणना करता है। नियम 6 अपनी साख पर आधारित डीवीए लाभ और असुरक्षित मार्जिन उधार लागत एफवीए के अंतर को स्पष्ट करता है।
- on screen: Display Rules 5 and 6 covering CVA default pricing and DVA/FVA asymmetry

**s11b5** (mentor; facts F07, F08)

- en: Rule 7 builds the holistic XVA stack, where total derivative price equals risk-free value minus CVA, FVA, MVA, and KVA plus DVA. Rule 8 summarizes post-LIBOR RFRs SOFR, SONIA, ESTR, TONA, and ISDA fallbacks.
- hi: नियम 7 संपूर्ण एक्सवीए समीकरण बनाता है, जहां कुल मूल्य जोखिम-मुक्त मूल्य में से सीवीए, एफवीए, एमवीए व केवीए घटाकर और डीवीए जोड़कर मिलता है। नियम 8 सोफर, सोनिया, एस्टर, टोना व आइएसडीए फॉलबैक बताता है।
- on screen: Display Rules 7 and 8 covering holistic XVA stack and post-LIBOR RFRs

**s11b6** (mentor; facts F01, F04, F07, F08)

- en: Review all 8 rules of OIS discounting, multi-curve pricing, and XVA valuation before moving ahead into Chapter 10 option markets and contract specifications.
- hi: अध्याय 10 के ऑप्शन बाजारों और कॉन्ट्रैक्ट विशिष्टताओं में आगे बढ़ने से पहले ओआईएस डिस्काउंटिंग, मल्टी-कर्व और एक्सवीए के इन सभी 8 नियमों की अच्छी तरह समीक्षा करें।
- on screen: Show compact 8-rule grid consolidating Chapter 9 Part 1
