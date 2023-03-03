# தமிழ் வாக்கியப் பிரிப்பான்
ஆங்கில வாக்கியப் பிரிப்பான்களால் தமிழின் தனிப்பட்ட அம்சங்களை சரியாகக் கையாள இயலவில்லை. எ.கா.,பெயர் முதலெழுத்துகள், முன்னொட்டுகள், சுருக்கக் குறியீடுகள் ஆகியவை. ஆகவே இதற்காக நான் NLTK Punkt tokenizer-ஐ தமிழுக்கு தயார் செய்துள்ளேன். இது இயந்திர கற்றல் (machine learning) மூலம் சாதாரண சொல்வங்கி (raw text corpus) வைத்து செய்யப்பட்டது. [வாக்கியம் பிரிக்க தேவையான படைப்புகள் Resources கோப்புறையில் உள்ளன](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/SentenceSegment_Python2.pickle). இதற்கான மாதிரி நிரல் POSTagRDR.py கோப்பில் காண்க.

**குறிப்பு**: இது பைதான் 2.7-ல் தயார் செய்யப்பட்டது. ஆகவே பைதான் 3-ல் வேலை செய்யாது. இதை பைதான் 3-ல் வேலை செய்யுமாறு மாற்றுவதற்கு தன்னார்வலர்கள் தேவை!

**Acknowledgement**: Many thanks to [Team NLTK](http://www.nltk.org/team.html) for developing and maintaining the open source library, Natural Language Toolkit (NLTK) and for making it Unicode compatible.