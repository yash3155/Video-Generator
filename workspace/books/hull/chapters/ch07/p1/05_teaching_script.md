# Chapter 7 Part 1: Mechanics & Valuation of Interest Rate Swaps

## Scene 0: Interest Rate Swaps & Debt Mismatches

_Hook: Converting floating SOFR corporate debt without principal exchange_

**s00b1** (novice; facts F01)

- en: How can a corporate treasurer turn a variable bank loan tied to market rates into steady fixed payments? Why avoid paying heavy fees to cancel and refinance the entire loan?
- hi: कोई कॉर्पोरेट ट्रेजरर बाजार दरों से जुड़े परिवर्तनीय बैंक लोन को स्थिर निश्चित किस्तों में कैसे बदल सकता है? और पूरा लोन दोबारा रीफाइनेंस करने के भारी खर्च से कैसे बचा जाए?
- on screen: Novice asks how firms lock floating loans without refinancing

**s00b2** (mentor; facts F01)

- en: They sign an Interest Rate Swap, or IRS, meaning a private agreement exchanging fixed for floating interest payments. Traded over-the-counter, or OTC, it involves private bilateral trading between institutions off public exchanges. It uses notional principal, a reference balance never changing hands, against SOFR, the Secured Overnight Financing Rate.
- hi: वे एक Interest Rate Swap, यानी IRS करते हैं, जिसका अर्थ है निश्चित और परिवर्तनीय ब्याज भुगतान बदलने का निजी अनुबंध। यह over-the-counter यानी OTC, अर्थात एक्सचेंज के बाहर द्विपक्षीय सौदा होता है, जिसमें वास्तविक राशि बदले बिना नोशनल प्रिंसिपल पर Secured Overnight Financing Rate यानी SOFR से गणना होती है।
- on screen: Define Interest Rate Swap (IRS), OTC, and notional principal

**s00b3** (mentor; facts F03, F04)

- en: In real markets, bank intermediaries quote tight pricing fees between offsetting contracts, while apparent credit-rating borrowing savings often hide dangerous short-term renewal traps. Standardized legal master contracts then unify mutual obligations safely.
- hi: वास्तविक बाजार में बैंक मध्यस्थ विपरीत सौदों के बीच छोटा शुल्क लेकर जोखिम संभालते हैं, जबकि उधार लागत में दिखने वाली सस्ती बचत अक्सर अल्पकालिक नवीनीकरण जोखिम छिपाती है। मानक कानूनी अनुबंध आपसी देनदारियों को सुरक्षित जोड़ते हैं।
- on screen: Preview dealer spread, QSD illusion, and ISDA agreements

**s00b4** (mentor; facts F01, F03, F04)

- en: In Part 1 of Chapter 7, we trace periodic cash flow math, bank intermediary books, credit-spread structuring, master legal agreements, and complete mark-to-market valuation models used on institutional desks.
- hi: अध्याय 7 के भाग 1 में हम आवधिक नकदी प्रवाह गणित, बैंक मध्यस्थ खातों, क्रेडिट-स्प्रेड संरचना, मानक कानूनी अनुबंधों और संस्थागत डेस्क पर उपयोग होने वाले संपूर्ण मूल्यांकन मॉडलों को समझेंगे।
- on screen: Display Part 1 roadmap on WHERE WE ARE panel

## Scene 1: Net Periodic Swap Cash Flow

_Formula breakdown: Fixed vs Floating Payers and NetFlow = L * (Rfloat - Rfix) * tau_

**s01b1** (mentor; facts F01, F02)

- en: Every swap pairs opposite roles. The Fixed Rate Payer is the counterparty paying a constant contractual fixed coupon while receiving floating interest, scaled by notional principal L without ever transferring L itself.
- hi: हर स्वैप में विपरीत पक्ष होते हैं। Fixed Rate Payer वह पक्ष होता है जो स्थिर अनुबंधित कूपन देता है और परिवर्तनीय ब्याज पाता है, जिसकी गणना बिना राशि बदले नोशनल प्रिंसिपल L पर होती है।
- on screen: Define Fixed Rate Payer and notional principal L

**s01b2** (mentor; facts F01, F02)

- en: Opposite stands the Floating Rate Payer, meaning the counterparty paying the resetting variable benchmark rate while receiving the constant fixed rate. On each reset, we subtract contractual fixed rate Rfix from floating rate Rfloat.
- hi: इसके विपरीत Floating Rate Payer होता है, जिसका अर्थ है परिवर्तनीय बेंचमार्क दर चुकाने और स्थिर दर पाने वाला पक्ष। प्रत्येक सेटलमेंट पर हम फ्लोटिंग दर Rfloat में से अनुबंधित फिक्स्ड दर Rfix घटाते हैं।
- on screen: Define Floating Rate Payer and rate spread Rfloat minus Rfix

**s01b3** (mentor; facts F02)

- en: Finally, multiply that rate gap by accrual fraction tau, the day count fraction of a year between dates. Both parties offset gross legs into one single net cash transfer on settlement date.
- hi: अंत में इस दर अंतर को एक वर्ष के दिन-गणना अंश यानी tau से गुणा किया जाता है। सेटलमेंट तिथि पर दोनों पक्ष सकल भुगतान के बजाय केवल एक शुद्ध नकद अंतर हस्तांतरित करते हैं।
- on screen: Highlight accrual fraction tau and net single transfer

## Scene 2: Worked Example: Semi-Annual Net Swap Flow

_Worked example: $100M semi-annual net cash flow ($350,000)_

**s02b1** (mentor; facts F02, F10)

- en: Let us compute a real settlement step by step. Take a $100,000,000 notional swap with a 4.50% fixed rate, a 5.20% six-month floating reset, and a 0.50 year accrual fraction.
- hi: आइए एक वास्तविक सेटलमेंट की गणना चरणबद्ध तरीके से करें। मान लीजिए $100,000,000 नोशनल स्वैप पर फिक्स्ड दर 4.50%, छह माह की फ्लोटिंग दर 5.20% और अवधि अंश 0.50 वर्ष है।
- on screen: Present $100M, 5.20% SOFR, 4.50% fixed, and 0.50 accrual inputs

**s02b2** (mentor; facts F02, F10)

- en: Subtracting 4.50% from 5.20% gives a 0.70%, or 70 basis point, rate spread. Before scaling by the 0.50 half-year accrual, what annualized dollar gap does 0.70% create on $100,000,000?
- hi: 5.20% में से 4.50% घटाने पर 0.70% यानी 70 बेसिस पॉइंट का दर अंतर मिलता है। 0.50 छमाही अंश से गुणा करने से पहले, $100,000,000 पर 0.70% का वार्षिक डॉलर अंतर कितना होगा?
- on screen: Ask prediction question on annualized 70 bps dollar differential

**s02b3** (mentor; facts F02, F10)

- en: The annualized differential is $700,000. Multiplying $700,000 by the 0.50 accrual fraction leaves $350,000. Because floating exceeds fixed, the floating payer transfers $350,000 net to the fixed payer.
- hi: वार्षिक अंतर $700,000 आता है। इस $700,000 को 0.50 अवधि अंश से गुणा करने पर $350,000 मिलता है। चूंकि फ्लोटिंग दर अधिक है, फ्लोटिंग पक्ष फिक्स्ड पक्ष को $350,000 देता है।
- on screen: Reveal semi-annual $350,000 net payment from floating payer

## Scene 3: Swap Dealers & Bid-Ask Spreads

_Causal chain: Swap Dealer intermediation and 3 to 6 bps bid-ask spread_

**s03b1** (mentor; facts F03)

- en: Corporations rarely swap directly because finding matching terms creates search friction and uneven counterparty credit risk. Instead, a Swap Dealer, meaning a global bank intermediary entering offsetting bilateral contracts, steps directly between both sides.
- hi: कंपनियां सीधे स्वैप कम ही करती हैं क्योंकि सही साथी खोजने में कठिनाई और असमान क्रेडिट जोखिम होता है। इसलिए एक Swap Dealer, यानी विपरीत द्विपक्षीय अनुबंध करने वाला वैश्विक बैंक मध्यस्थ, दोनों के बीच आता है।
- on screen: Show direct corporate search friction and Swap Dealer intervention

**s03b2** (mentor; facts F03)

- en: How do dealers avoid taking permanent rate bets? They run offsetting client contracts and temporarily warehouse any unmatched exposure until another corporation arrives to balance the trading book.
- hi: डीलर स्थायी ब्याज दर दांव से कैसे बचते हैं? वे विपरीत ग्राहक अनुबंध जोड़ते हैं और जब तक नया ग्राहक संतुलन न बनाए, तब तक अस्थायी अनमेच्ड जोखिम को अपने पास संभालकर रखते हैं।
- on screen: Highlight dealer offsetting swap warehousing mechanism

**s03b3** (mentor; facts F03)

- en: Once matched, net market rate exposure cancels out across the dealer book. For providing liquidity and absorbing default exposure, dealers earn a bid-ask spread, meaning a 3 to 6 basis point fee between fixed rates paid and received.
- hi: सौदे मेल खाते ही डीलर के खाते का शुद्ध बाजार जोखिम समाप्त हो जाता है। तरलता देने के बदले डीलर एक bid-ask spread कमाते हैं, जिसका अर्थ है ली और दी जाने वाली फिक्स्ड दर के बीच 3 से 6 बेसिस पॉइंट का शुल्क।
- on screen: Reveal neutral market risk and 3 to 6 bps bid-ask spread

## Scene 4: Quality Spread Differential & Structuring

_Table compare: AAA vs BBB QSD matrix and 20 / 30 / 20 bps structuring_

**s04b1** (mentor; facts F04, F11)

- en: Compare borrowing quotes across credit tiers. Company A holds AAA, or Triple-A, meaning the highest credit rating with minimal default risk, borrowing at 4.00% fixed or SOFR plus 0.10%. Company B holds BBB, or Triple-B, meaning a lower investment-grade rating paying 5.20% fixed or SOFR plus 0.60%.
- hi: क्रेडिट श्रेणियों के उधार कोट की तुलना करें। कंपनी A के पास Triple-A यानी AAA रेटिंग है, जिसका अर्थ है न्यूनतम डिफ़ॉल्ट जोखिम वाली सर्वोच्च क्रेडिट श्रेणी, जो 4.00% फिक्स्ड या SOFR जोड़ 0.10% पर उधार लेती है। कंपनी B के पास Triple-B यानी BBB रेटिंग है, यानी 5.20% फिक्स्ड या SOFR जोड़ 0.60% चुकाने वाली निचली श्रेणी।
- on screen: Compare AAA 4.00%/SOFR+0.10% and BBB 5.20%/SOFR+0.60% borrowing quotes

**s04b2** (mentor; facts F04, F11)

- en: Notice the Quality Spread Differential, or QSD, meaning the difference between fixed-rate credit spreads and floating-rate credit spreads across borrowers. Fixed costs differ by 1.20%, while floating costs differ by only 0.50%, leaving a 0.70%, or 70 basis point, QSD.
- hi: यहां Quality Spread Differential, यानी QSD उभरता है, जिसका अर्थ है उधारकर्ताओं के बीच फिक्स्ड क्रेडिट स्प्रेड और फ्लोटिंग क्रेडिट स्प्रेड का अंतर। फिक्स्ड में अंतर 1.20% है जबकि फ्लोटिंग में 0.50% है, जिससे 0.70% यानी 70 बेसिस पॉइंट का QSD बनता है।
- on screen: Highlight 1.20% minus 0.50% equals 70 bps QSD row

**s04b3** (mentor; facts F11)

- en: A dealer splits that 70 bps pool. Company A borrows 4.00% fixed, receives 4.10% fixed, and pays SOFR for net SOFR minus 0.10%, saving 20 bps. Company B borrows SOFR plus 0.60% and pays 4.30% fixed for 4.90% net, saving 30 bps while the dealer keeps 20 bps.
- hi: डीलर इस 70 बेसिस पॉइंट को बांटता है। कंपनी A 4.00% फिक्स्ड उधार लेकर डीलर से 4.10% पाती है और SOFR देकर 20 बेसिस पॉइंट बचाती है। कंपनी B SOFR जोड़ 0.60% उधार लेकर 4.30% फिक्स्ड देती है, जिससे शुद्ध 4.90% पर 30 और डीलर को 20 बेसिस पॉइंट बचते हैं।
- on screen: Display dealer allocation saving AAA 20 bps, BBB 30 bps, keeping 20 bps

## Scene 5: Comparative Advantage vs. Rollover Risk

_Misconception split: Comparative advantage myth vs rollover refinancing risk_

**s05b1** (mentor; facts F05, F11)

- en: Many students fall into a trap here. They treat the 0.70% spread difference and the 30 bps BBB discount as free arbitrage, assuming synthetic fixed debt carries identical risk to a 5-year fixed bond.
- hi: कई छात्र यहां एक भ्रम में फंस जाते हैं। वे 0.70% स्प्रेड अंतर और BBB की 30 बेसिस पॉइंट बचत को मुफ्त आर्बिट्राज मान लेते हैं, जैसे सिंथेटिक फिक्स्ड कर्ज 5-वर्षीय फिक्स्ड बॉन्ड जितना सुरक्षित हो।
- on screen: Show left trap assuming 30 bps savings are free

**s05b2** (mentor; facts F05)

- en: Hull exposes the hidden cost: rollover refinancing risk, which means the danger that short-term 6-month floating bank loans face wider credit spreads or outright non-renewal whenever the borrower's credit quality weakens.
- hi: हल यहां छिपी लागत उजागर करते हैं: rollover refinancing risk, यानी 6 महीने वाले फ्लोटिंग बैंक लोन पर हर नवीनीकरण के समय क्रेडिट स्प्रेड बढ़ने या ऋण न मिलने का वास्तविक खतरा।
- on screen: Define rollover refinancing risk on 6-month floating loans

**s05b3** (mentor; facts F05)

- en: By contrast, 5-year fixed bond investors lock credit spreads for the entire maturity and absorb default exposure upfront. Thus, the apparent swap discount merely compensates Company B for bearing periodic short-term credit reviews.
- hi: इसके विपरीत, 5-वर्षीय फिक्स्ड बॉन्ड निवेशक पूरी अवधि के लिए क्रेडिट स्प्रेड लॉक कर देते हैं। इसलिए स्वैप की यह बचत मुफ्त नहीं, बल्कि कंपनी B द्वारा उठाए जाने वाले आवधिक क्रेडिट जोखिम का मुआवजा है।
- on screen: Reveal Hull verdict comparing 5-year fixed lock vs short-term review

## Scene 6: ISDA Master Agreement & Legal Netting

_Progressive cards: ISDA Master Agreement, bilateral netting, and Confirmations_

**s06b1** (mentor; facts F06)

- en: Institutional swaps rely on the International Swaps and Derivatives Association, or ISDA, meaning the global trade organization establishing standardized Master Agreements and legal rules for over-the-counter derivatives across default events.
- hi: संस्थागत स्वैप सौदे International Swaps and Derivatives Association, यानी ISDA पर निर्भर करते हैं, जिसका अर्थ है डेरिवेटिव सौदों के लिए मानक मास्टर एग्रीमेंट और डिफ़ॉल्ट नियम तय करने वाली वैश्विक संस्था।
- on screen: Present ISDA Master Agreement and Trade Confirmation cards

**s06b2** (mentor; facts F06)

- en: Crucially, the Master Agreement enforces bilateral netting, which means offsetting mutual payment obligations and close-out default values into one single net transfer between two counterparties, sharply cutting credit exposure.
- hi: मास्टर एग्रीमेंट में bilateral netting अनिवार्य होती है, जिसका अर्थ है दोनों पक्षों के आपसी भुगतानों और डिफ़ॉल्ट के समय क्लोज-आउट मूल्य को मिलाकर केवल एक शुद्ध राशि तय करना।
- on screen: Highlight close-out bilateral netting upon counterparty default

**s06b3** (mentor; facts F06)

- en: Under that master legal umbrella, desks execute brief Trade Confirmations for each new swap. Each confirmation specifies exact notional principal, fixed swap coupon, floating benchmark, and payment reset calendar dates.
- hi: इस मास्टर ढांचे के अंतर्गत हर नए सौदे के लिए संक्षिप्त ट्रेड कन्फर्मेशन जारी होते हैं। प्रत्येक कन्फर्मेशन में सटीक नोशनल प्रिंसिपल, फिक्स्ड दर, फ्लोटिंग बेंचमार्क और रीसेट तिथियां दर्ज रहती हैं।
- on screen: Highlight standardized OTC reset calendars and legal certainty

## Scene 7: Bond Portfolio Valuation

_Formula breakdown: Bond Portfolio Valuation Vswap = Bfloat - Bfix_

**s07b1** (mentor; facts F07)

- en: How do banks value an existing swap mid-life? Under Bond Portfolio Valuation, treat the floating leg as a floating-rate bond with present value Bfloat, which snaps back to notional principal L right after every coupon reset.
- hi: बैंक किसी सक्रिय स्वैप का मूल्य कैसे निकालते हैं? बॉन्ड पोर्टफोलियो मूल्यांकन में फ्लोटिंग हिस्से को एक फ्लोटिंग-रेट बॉन्ड Bfloat मानते हैं, जिसका मूल्य हर कूपन रीसेट के तुरंत बाद नोशनल L के बराबर हो जाता है।
- on screen: Deconstruct Bfloat floating bond leg and par reset property

**s07b2** (mentor; facts F07)

- en: Next, value the fixed leg as an ordinary fixed-coupon bond, Bfix. We discount every remaining contractual fixed coupon plus notional L at maturity using the current risk-free zero rates.
- hi: इसके बाद फिक्स्ड हिस्से का मूल्य एक सामान्य फिक्स्ड-कूपन बॉन्ड Bfix के रूप में निकालते हैं। इसमें शेष सभी निश्चित कूपनों और परिपक्वता पर नोशनल L को जोखिम-मुक्त शून्य दरों से डिस्काउंट किया जाता है।
- on screen: Deconstruct Bfix fixed bond discounted at risk-free zero rates

**s07b3** (mentor; facts F07)

- en: To the fixed-rate payer, mark-to-market swap value Vswap equals Bfloat minus Bfix because the payer receives floating and owes fixed. For the fixed receiver, swap value flips to Bfix minus Bfloat.
- hi: फिक्स्ड दर देने वाले पक्ष के लिए स्वैप का मार्क-टू-मार्केट मूल्य Vswap बराबर Bfloat घटा Bfix होता है, क्योंकि वह फ्लोटिंग पाता है। फिक्स्ड पाने वाले के लिए यही सूत्र Bfix घटा Bfloat बन जाता है।
- on screen: Summarize Vswap = Bfloat - Bfix reset identity

## Scene 8: FRA Strip Valuation & Zero Bootstrapping

_Diagram flow: FRA Strip valuation and Par Swap Rate zero bootstrapping_

**s08b1** (mentor; facts F08)

- en: A second valuation method decomposes the swap into Forward Rate Agreements, or FRAs, which are single-period forward rate contracts. Treating zero-curve implied forward rates F as realized cash flows, each forward payoff equals notional L times forward minus fixed rate, times accrual tau, discounted continuously to today.
- hi: दूसरा मूल्यांकन तरीका स्वैप को Forward Rate Agreements यानी FRAs में बांटता है, जिनका अर्थ है एक-अवधि के फॉरवर्ड ब्याज अनुबंध। शून्य वक्र की निहित फॉरवर्ड दरों F को वास्तविक मानकर हर फॉरवर्ड नकदी प्रवाह को निरंतर रूप से आज के मूल्य पर डिस्काउंट किया जाता है।
- on screen: Connect Par Swap Quotes to FRA Strip implied forward rates

**s08b2** (mentor; facts F08, F09)

- en: Summing those discounted forward values matches Bond Portfolio Valuation identically. This gives the Par Swap Rate, meaning the unique fixed coupon rate making an initial swap's mark-to-market value equal zero and its fixed bond equal par 100.
- hi: इन सभी डिस्काउंट किए गए फॉरवर्ड मूल्यों का योग बॉन्ड पोर्टफोलियो मूल्यांकन के ठीक बराबर आता है। यहीं से Par Swap Rate मिलती है, जिसका अर्थ है वह अनूठी फिक्स्ड कूपन दर जिस पर शुरुआती स्वैप मूल्य शून्य और फिक्स्ड बॉन्ड सममूल्य 100 होता है।
- on screen: Show present value summation of discounted FRA cash flows

**s08b3** (mentor; facts F09)

- en: Because market par swap quotes fix the bond price at 100 across maturities, institutional desks use them to bootstrap the continuous risk-free zero curve, which is the term structure of zero-coupon rates across maturities.
- hi: चूंकि बाजार के पार स्वैप कोट परिपक्वताओं पर बॉन्ड मूल्य को 100 पर स्थिर रखते हैं, संस्थागत डेस्क इनसे सतत जोखिम-मुक्त zero curve तैयार करते हैं, यानी सभी अवधियों की शून्य-कूपन ब्याज दरों का वक्र।
- on screen: Complete continuous zero curve bootstrapping output

## Scene 9: Active Recall: Bond Portfolio Valuation

_Interactive quiz: $50M active swap bond valuation (+$1,300,000)_

**s09b1** (mentor; facts F07, F12)

- en: Test your valuation skill independently. A fixed-rate payer holds an active $50,000,000 notional swap. Before settlement, the floating bond leg equals $50,800,000 and the fixed bond leg equals $49,500,000. What is Vswap?
- hi: अब अपने मूल्यांकन कौशल की जांच करें। एक फिक्स्ड-रेट पेयर के पास $50,000,000 नोशनल का सक्रिय स्वैप है। सेटलमेंट से पहले फ्लोटिंग बॉन्ड $50,800,000 और फिक्स्ड बॉन्ड $49,500,000 है। Vswap कितना होगा?
- on screen: Present $50M bond portfolio swap valuation scenario

**s09b2** (mentor; facts F07, F12)

- en: Take a moment to compute carefully. Remember which bond leg the fixed-rate payer receives and which leg the payer owes, then subtract using both actual bond values without assuming par.
- hi: रुककर ध्यान से गणना करें। याद रखें कि फिक्स्ड-रेट पेयर कौन सा बॉन्ड पाता है और कौन सा चुकाता है, फिर पार मानने के बजाय दोनों वास्तविक बॉन्ड मूल्यों को घटाकर विकल्प चुनें।
- on screen: Thinking pause for learner calculation

**s09b3** (mentor; facts F07, F12)

- en: Option B is right: +$1,300,000. Subtracting Bfix $49,500,000 from Bfloat $50,800,000 yields +$1,300,000. Meanwhile, -$1,300,000 flips the fixed payer sign, and +$800,000 or +$500,000 mistakenly assume one leg equals $50,000,000 par.
- hi: विकल्प B सही है: +$1,300,000। फ्लोटिंग बॉन्ड $50,800,000 में से फिक्स्ड बॉन्ड $49,500,000 घटाने पर +$1,300,000 आता है। -$1,300,000 चिह्न पलट देता है, जबकि +$800,000 व +$500,000 गलत ढंग से $50,000,000 सममूल्य मान लेते हैं।
- on screen: Reveal Option B: +$1,300,000 solution

## Scene 10: Part 1 Synthesis & Bridge to Part 2

_Wisdom synthesis and forward bridge to Chapter 7 Part 2 Currency Swaps & Credit Risk_

**s10b1** (mentor; facts F01, F03, F06)

- en: Chapter 7 Part 1 ties together institutional swap plumbing. Plain vanilla swaps exchange net interest on notional principal, Swap Dealers warehouse temporary mismatches, and ISDA Master Agreements enforce close-out bilateral netting.
- hi: अध्याय 7 का भाग 1 स्वैप की संस्थागत व्यवस्था को जोड़ता है। प्लेन वनीला स्वैप नोशनल पर शुद्ध ब्याज बदलते हैं, स्वैप डीलर अस्थायी अंतर संभालते हैं, और ISDA समझौते द्विपक्षीय नेटिंग लागू करते हैं।
- on screen: Synthesize IRS cash flows and dealer/ISDA architecture

**s10b2** (mentor; facts F05, F07, F09)

- en: Economically, Hull's rollover refinancing critique reveals QSD savings reflect short-term credit risk. Mathematically, valuing swaps as bond portfolios or FRA strips gives identical prices and bootstraps continuous zero curves.
- hi: आर्थिक दृष्टि से हल का रोलओवर जोखिम तर्क दिखाता है कि QSD बचत अल्पकालिक क्रेडिट जोखिम की कीमत है। गणितीय रूप से बॉन्ड पोर्टफोलियो और FRA स्ट्रिप समान मूल्य व शून्य वक्र देते हैं।
- on screen: Highlight rollover risk discipline and dual swap valuation

**s10b3** (mentor; facts F01, F06, F09)

- en: Next in Chapter 7 Part 2, Currency Swaps and Credit Risk, we extend these tools across borders where parties exchange multi-currency principal, measure foreign-exchange comparative advantage, and evaluate default credit exposure.
- hi: आगे अध्याय 7 के भाग 2, करेंसी स्वैप्स और क्रेडिट रिस्क में, हम इन सिद्धांतों को सीमा पार ले जाएंगे जहां दोनों पक्ष अलग मुद्राओं में मूलधन बदलते हैं और डिफ़ॉल्ट क्रेडिट जोखिम मापते हैं।
- on screen: Bridge forward to Part 2 Currency Swaps and Credit Risk

## Scene 11: Summary Thread: Eight Interest Rate Swap Rules

_Summary thread: Eight foundational rules of Interest Rate Swaps_

**s11b1** (mentor; facts F01)

- en: Let us lock in all eight foundational rules of plain vanilla interest rate swaps from Chapter 7 Part 1 before advancing to Chapter 7 Part 2.
- hi: आइए अध्याय 7 भाग 2 पर आगे बढ़ने से पहले भाग 1 के प्लेन वनीला ब्याज दर स्वैप के सभी आठ बुनियादी नियमों को पक्का कर लें।
- on screen: Overview header introducing 8 rules of Interest Rate Swaps

**s11b2** (mentor; facts F01, F02, F03)

- en: Rule 1 nets fixed and floating interest cash flows on notional principal without transferring principal. Rule 2 has Swap Dealers warehouse offsetting bilateral swaps for a 3 to 6 bps bid-ask spread.
- hi: नियम 1 बिना मूलधन बदले नोशनल पर फिक्स्ड और फ्लोटिंग ब्याज का शुद्ध आदान-प्रदान करता है। नियम 2 में स्वैप डीलर विपरीत अनुबंध संभालकर 3 से 6 बेसिस पॉइंट का स्प्रेड कमाते हैं।
- on screen: Rules 1 and 2 side by side

**s11b3** (mentor; facts F04, F05)

- en: Rule 3 defines Quality Spread Differential across AAA and BBB fixed versus floating credit spreads. Rule 4 explains rollover refinancing risk on 6-month floating loans, proving apparent QSD gains compensate credit risk.
- hi: नियम 3 AAA और BBB उधारकर्ताओं के बीच फिक्स्ड बनाम फ्लोटिंग क्रेडिट स्प्रेड से QSD को परिभाषित करता है। नियम 4 बताता है कि 6-माह के फ्लोटिंग लोन का रोलओवर जोखिम QSD बचत का कारण है।
- on screen: Rules 3 and 4 side by side

**s11b4** (mentor; facts F06, F07)

- en: Rule 5 enforces close-out bilateral netting under ISDA Master Agreements and Trade Confirmations. Rule 6 prices a fixed-payer swap as floating bond value Bfloat minus fixed bond value Bfix, where Bfloat resets to L.
- hi: नियम 5 ISDA मास्टर एग्रीमेंट और ट्रेड कन्फर्मेशन के तहत क्लोज-आउट द्विपक्षीय नेटिंग लागू करता है। नियम 6 फिक्स्ड-पेयर स्वैप का मूल्य फ्लोटिंग बॉन्ड Bfloat घटा फिक्स्ड बॉन्ड Bfix के रूप में निकालता है।
- on screen: Rules 5 and 6 side by side

**s11b5** (mentor; facts F08, F09)

- en: Rule 7 decomposes swaps into Forward Rate Agreements discounted using zero-curve implied forward rates. Rule 8 uses the Par Swap Rate, where initial swap value equals zero, to bootstrap continuous risk-free zero curves.
- hi: नियम 7 स्वैप को शून्य वक्र से निकली फॉरवर्ड दरों वाले Forward Rate Agreements में तोड़ता है। नियम 8 शून्य शुरुआती मूल्य वाली Par Swap Rate से सतत जोखिम-मुक्त शून्य वक्र तैयार करता है।
- on screen: Rules 7 and 8 side by side

**s11b6** (mentor; facts F01, F05, F09)

- en: Review all 8 rules of Interest Rate Swaps carefully. Next in Chapter 7 Part 2, Currency Swaps and Credit Risk, we extend these frameworks across currencies and counterparty default exposure.
- hi: अध्याय 7 भाग 1 के इन सभी आठ नियमों की अच्छी तरह समीक्षा करें। अगले भाग 2, करेंसी स्वैप्स और क्रेडिट रिस्क में हम इन सिद्धांतों को विदेशी मुद्राओं और डिफ़ॉल्ट जोखिम तक बढ़ाएंगे।
- on screen: Compact overview of all 8 rules and Part 2 transition
