# ஹன்ஸ்பெல் சொற்பட்டியல் மற்றும் ஒட்டுக்கோப்புகள்
ஹன்ஸ்பெல் (Hunspell) சொற்பிழைத்திருத்தி முதலில் ஹங்கேரிய மொழிக்காகத் வெளியிடப்பட்டது. இப்பொழுது லிபர் ஆபிஸ், ஓபன் ஆபிஸ், பயர்பாஃக்ஸ் முதலான பல கட்டற்ற மென்பொருட்களில் பல மொழிகளுக்கு சொற்பிழைத்திருத்தியாக முன்னணி பங்கு வகிக்கிறது. முக்கியமாக தமிழில் அடிச்சொல்லை வைத்துச் சொல் வேறுபாடுகளை உருவாக்க இது மிகவும் உகந்தது. 

இது சொற்பிழைகளைக் கண்டுபிடிக்க இரண்டு கோப்புகளைப் பயன்படுத்துகிறது. இவற்றில் [.dic கோப்பு ஒரு சொற்பட்டியல்](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/ta_IN.dic) ஆகும். இது தவிர குறியிடப்பட்ட அடிச்சொற்களும் இக்கோப்பில் இடம் பெருகின்றன. அடுத்து [.aff கோப்பு சொல் ஒட்டுகளுக்கான விதிகளைக் கொண்டிருக்கிறது](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/ta_IN.aff). எந்தெந்த ஒட்டுகள் ஒரு அடிச்சொல்லுடன் சேர்ந்து மாற்று சொற்களை உருவாக்கும் என்ற விதிகள் இக்கோப்பில் விவரிக்கப்பட்டிருக்கின்றன.

## சொற்பட்டியல் 
இந்த சொற்பட்டியலில் சுமார் 330,000 சொற்கள் உள்ளன. இந்த சொற்பட்டியலை இத்தளத்தில் சில மாதங்களுக்கு முன் நான் வெளியிட்ட சுமார் 6 மில்லியன் சொற்கள் கொண்ட விக்கிப்பீடியா தமிழ் உரைத்தொகுப்பிலிருந்து தயாரித்தேன். உரைத்தொகுப்பிலிருந்து தயாரித்ததால் இந்த அகராதியில் பல்வேறு எழுத்துக்கோர்வைகளில் ஆங்கில ஒலிபெயர்ப்புச் சொற்களும் (மெக்சிகோ, மெக்சிக்கோ, மெக்ஸிகோ, மெக்ஸிக்கோ), பெயர்ச்சொற்களும் (காரவேலன், ஸ்ரீலக்ஷ்மி), பேச்சுத்தமிழ்ச் சொற்களும் (அங்கனெதான், அச்சடிச்சாங்களாம்) சேர்ந்துள்ளன.

## ஒட்டுக்கோப்பு
ஒட்டுக்கோப்பில் குறியிடப்பட்ட அடிச்சொல்லுக்கு பின்னொட்டுகள் மற்றும் முன்னொட்டுகள் சேர்ப்பதற்கான விதிகள் உள்ளன. முன்னொட்டுகள் சேர்ப்பதற்கான விதிகளில் நான் ஏதும் மாற்றம் செய்யவில்லை. முந்தைய வெளியீடு செய்த குழுவினருக்கு மிக்க நன்றி. இந்த விதிகளை பெரும்பாலும் அண்ணா பல்கலைக்கழகம் வெளியிட்டுள்ள [தமிழ் வினைச்சொல்](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/FlowChart-of-Tamil-verb-forms-by-AUKBC.pdf) மற்றும் [பெயர்ச்சொல் பாய்வு அட்டவணைப்படியே](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/FlowChart-of-Tamil-noun-forms-by-AUKBC.pdf) செய்துள்ளேன். 
* வினைச்சொல்: இதற்கான பின்னொட்டு விதிகள் ஒவ்வொரு அடிச்சொல்லுக்கும் சுமார் 8500 சொல் வேறுபாடுகளை உருவாக்குகின்றன. 1000-க்கும் மேலான வினைச்சொற்களைக் குறியிட்டுள்ளேன். [நான் இதற்குப் பயன்படுத்திய வினைச்சொல் விரிதாள் இங்கே](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/வினைச்சொல்.ods). ஒட்டு விதிகளுடன் கூடிய [வினைச்சொல் பட்டியல் இங்கே](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/Tamil_Verbs_tagged.dic).
* பெயர்ச்சொல்: இதற்கான பின்னொட்டு மற்றும் முன்னொட்டு விதிகள் சேர்ந்து ஒவ்வொரு அடிச்சொல்லுக்கும் சுமார் 2500 சொல் வேறுபாடுகளை உருவாக்குகின்றன. 4000-க்கும் மேலான பெயர்ச்சொற்களைக் குறியிட்டுள்ளேன். [நான் இதற்குப் பயன்படுத்திய பெயர்ச்சொல் விரிதாள் இங்கே](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/பெயர்ச்சொல்.ods). ஒட்டு விதிகளுடன் கூடிய [பெயர்ச்சொல் பட்டியல் இங்கே](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/Tamil_Nouns_tagged.dic).
* பதிலிடு பெயர்: [பதிலிடு பெயர் விரிதாள் இங்கே](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/பதிலிடு%20பெயர்.ods)

ஆக மொத்தம் இந்த சுமார் 30,000 வரிகள் கொண்ட ஒட்டுக்கோப்பு 2 கோடிக்கு மேலான வினைச்சொல் மற்றும் பெயர்ச்சொல் வேறுபாடுகளை உருவாக்குகின்றது!

நீங்கள் இக்கோப்புகளை லிபர் ஆபிஸ், ஓபன் ஆபிஸ் முதலான அலுவலக உற்பத்தித்திறன் மென்பொருட்களிலும், பயர்பாஃக்ஸ் முதலான உலாவிகளிலும், ஜிஎடிட், நோட்பாட்++, ஈமாக்ஸ் முதலான உரைத்தொகுப்பிகளிலும் ஹன்ஸ்பெல் நிறுவி பயன்படுத்தலாம். நான் இதுவரை ஜிஎடிட்டில் (உபுன்டு லினக்ஸ்) மட்டுமே சோதித்துப்பார்த்துள்ளேன்:
1. In Ubuntu Linux, Gedit uses Hunspell by default for spell checking.
2. If it is not already installed, use your computer's software installer or package manager to install Hunspell.
3. Copy the downloaded dictionary file (ta_IN.dic) and the affix file (ta_IN.aff) to the /usr/share/hunspell folder where Hunspell stores the .dic and .aff files for all the other languages.
4. In Gedit, go to Tools -> Set Language. You should now see 'Tamil (India)' as one of the options. Select it.
5. Open a Tamil text file.
6. Go to Tools -> Check Spelling. You should now be able to check the spelling of Tamil text.

![ஜிஎடிட்டில் ஹன்ஸ்பெல் சொற்பிழைத்திருத்தி](https://github.com/AshokR/TamilNLP/blob/master/Images/gedit_tamil_spell_check.png)

## Developer notes

### Generating inflected forms of Tamil verbs

* You can keep [a single base verb in a dic file](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/unmunch/ta_IN_single.dic) and run the Hunspell unmunch command (This is deprecated in newer versions of Hunspell. Instead use wordforms command.) to generate the first pass inflected forms:

`unmunch ta_IN_single.dic ta_IN.aff > listwords_firstpass.txt`

* You can then [use that generated file as a dic file](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/unmunch/listwords_firstpass.dic) and run the Hunspell unmunch command again as a second pass to generate [all the inflected (surface) forms](https://github.com/AshokR/TamilNLP/blob/master/Resources/unmunch/listwords.txt) for that base verb:

`unmunch listwords_firstpass.dic ta_IN.aff > listwords.txt`

### Generating inflected forms of Tamil nouns

We can follow the same process as above, to generate the inflected forms of Tamil nouns in two passes. [Sample unmunch files for nouns are in the unmunch/nouns folder](https://github.com/AshokR/TamilNLP/tree/master/tamilnlp/Resources/unmunch/nouns).

நீங்கள் .dic மற்றும் .aff அடங்கிய சுருக்கப்பட்ட கோப்பை [இத்தளத்தின் வெளியீடு பக்கத்தில் இருந்து பதிவிறக்க முடியும்](https://github.com/AshokR/TamilNLP/releases). ஏதாவது பிரச்சினை வந்தால் அல்லது பரிந்துரை இருந்தால் இங்கு ஒரு புதிய Issue உருவாக்குங்கள்.