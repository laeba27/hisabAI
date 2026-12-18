# HisabAI

Speak your khata, collect your udhaar, get a loan that fits.

## 1. Team and Theme

- **Team:** [team name]
- **Members:** [name 1], [name 2], [name 3]
- **Theme:** Credit. Problem statement: *Credit for the merchant and the micro-enterprise.*

## 2. Customer and Problem

Our customer runs a small kirana or general store in a Tier 2 to 4 town and sells on udhaar to regular customers. Most owners still write udhaar in a paper notebook and ask for payment face to face. Khata apps exist, but many owners stop using them because typing every entry while serving customers is slower than writing. So money stays stuck with customers, entries get missed, and reminding people feels awkward. Lenders never see this side of the business, so loans are hard to get or come in the wrong size.

## 3. The Idea

HisabAI is a voice and photo khata inside the Paytm for Business app. The shopkeeper photographs the notebook or just speaks: "Ramesh ko 300 udhaar likh do", "Ramesh ka kitna baaki hai?", "reminder bhej do". The app keeps the khata, sends WhatsApp reminders with a Paytm payment link once the shopkeeper confirms, and updates itself when the customer pays. Udhaar, supplier bills and QR sales together show the shop's real cash gap, and a partner lender uses this to offer a working capital loan of the right size.

AI does the core work. Sarvam models read handwritten pages and bills in Indian languages, understand the shopkeeper's voice and answer back, match UPI payer names to khata names, and read customer replies like "Monday ko dunga". When it is not sure, it asks a one-tap question instead of guessing. Without AI the shopkeeper has to type, and that is why they left khata apps.

## 4. Market and Capture

- **Segment:** kirana and small shops that sell on credit. India has about 1.2 to 1.5 crore kirana stores, and Paytm has 1.64 crore merchants on subscription plans.
- **Market:** at ₹20,000 to ₹30,000 of udhaar per shop, roughly ₹30,000 crore is stuck with customers at any time. These shops need ₹50,000 to ₹2 lakh of working capital each.
- **Capture in 12 to 24 months:** 10 lakh Paytm shops using HisabAI, and 1.5 lakh of them taking a loan of about ₹50,000, which is around ₹750 crore distributed.

## 5. Why Paytm

Paytm owns the QR code and the Soundbox at the counter, so it can match a customer's payment to the khata automatically. A standalone khata app cannot. The AI Soundbox already speaks 11 languages, and Paytm already distributes merchant loans with partner lenders. HisabAI adds data Paytm does not have today: what customers owe the shop, and what the shop owes its suppliers.

## 6. Regulatory and Partner Route

- Loans come from RBI-regulated banks and NBFCs under the RBI Digital Lending Directions, with Paytm as the lending service provider. The lender decides, the shopkeeper sees a Key Fact Statement, and money moves directly between lender and shop.
- Under the DPDP Act the shopkeeper gives consent, and customer data is used only for that shop's khata and reminders. We store text, not voice recordings.
- Reminders go through the WhatsApp Business Platform, and only to customers who agreed to get them.
- **Open questions:** Will lenders use khata data, or only Paytm-verified payment flows? Does Sarvam's speech API keep data in India, as RBI requires for payment data?

## 7. First Pilot

45 days with 10,000 Soundbox merchants who keep a paper khata, in one Hindi city and one Tamil city. Half get HisabAI, half get a plain digital khata.

- **Metric:** share of udhaar value repaid through Paytm within 30 days.
- **Target:** at least 25%, and twice the control group. We stop if it is under 10%, or if fewer than 40% of shops still use it in week 4.
- **Credit check:** 5% of pilot shops become loan-ready and accept an offer.

## 8. What We Need

- **People:** 2 engineers, 1 product manager, a part-time designer, 1 risk analyst and 2 field staff per city.
- **Budget:** about ₹15 lakh for AI and WhatsApp usage, onboarding and small merchant incentives.
- **Data:** Soundbox merchant list, QR settlement data and UPI payer names, with consent.
- **Partners:** Sarvam AI, a WhatsApp Business provider and one lending partner.
