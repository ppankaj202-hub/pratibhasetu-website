# PratibhaSetu Production Website — Gujarati Deployment

## ZIP માં શું છે?
- `index.html` — Home page
- `about.html` — About PratibhaSetu
- `privacy-policy.html` — Privacy Policy (આપેલા Android source ZIP માં દેખાતા Firebase ઉપયોગના આધારે તૈયાર કરેલી)
- `terms.html` — Terms & Conditions
- `contact.html` — Support
- `account-deletion.html` — Account deletion request
- `guardian-consent.html` — વાલી/કાનૂની સંરક્ષકની ઈમેલ લિંક દ્વારા સ્પષ્ટ સંમતિ
- `assets/` — Original logo, banner અને CSS

## GitHub પર અપડેટ કરવાની રીત
1. આ ZIP Extract કરો.
2. GitHub માં `pratibhasetu-website` repository ખોલો.
3. ZIP માંથી બધી files અને `assets` folder repository ના root માં upload કરો. `index.html` root માં જ હોવી જોઈએ.
4. જૂની સમાન નામની files replace કરો અને Commit changes કરો.
5. Repository → Actions માં Pages deployment સફળ થાય ત્યાં સુધી રાહ જુઓ.
6. Browser માં `Ctrl + F5` દબાવી site reload કરો.

## Public URLs
- Home: https://ppankaj202-hub.github.io/pratibhasetu-website/
- Privacy Policy: https://ppankaj202-hub.github.io/pratibhasetu-website/privacy-policy.html
- Support: https://ppankaj202-hub.github.io/pratibhasetu-website/contact.html
- Account deletion: https://ppankaj202-hub.github.io/pratibhasetu-website/account-deletion.html
- Guardian consent: https://ppankaj202-hub.github.io/pratibhasetu-website/guardian-consent.html
- Terms: https://ppankaj202-hub.github.io/pratibhasetu-website/terms.html

## Google Play production checklist — જરૂરી
1. Privacy Policy માં લખેલી દરેક વાત actual Firebase project, deployed Rules, SDK અને data handling સાથે મેળ ખાતી હોવી જોઈએ.
2. Account deletion email inbox સતત monitor કરો. વિનંતી મળ્યા પછી Authentication user તથા સંબંધિત Firestore personal data ની વાસ્તવિક deletion પ્રક્રિયા બનાવો અને ચલાવો. માત્ર email link પૂરતી નથી.
3. Google Play Console ના Data safety form માં app ની actual data collection/sharing/retention મુજબ જ જવાબ આપો.
4. જો app માં self-service account deletion ઉમેરશો તો આ page પર તે રીત પણ અપડેટ કરો.
5. Guardian consent માટે Android appની `requestGuardianConsent` callable function અને `acceptGuardianConsent` HTTPS function deploy હોવી જરૂરી છે. Website page માત્ર explicit checkbox + button પછી consent endpointને POST કરે છે.
6. Website static છે; consent verification માટે Firebase Cloud Function જરૂરી છે.
7. આ પેચમાં Android, Cloud Functions, Firestore Rules અને website બદલાય છે. પહેલાં Demo Firebase projectમાં test કરો; Productionમાં deploy કરતાં પહેલાં endpoint/project configuration અને કાનૂની consent wording ચકાસો.
