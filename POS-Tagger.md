# தமிழ் சொல்வகைக் குறியிடும் கருவி (POS tagger) 
சொல்வகைக் குறியீடு (POS tagging) செய்வதன் ஒரு நோக்கம் பல்பொருள் ஒரு சொல் (homonym) போன்ற தெளிவிலா உரையைத் தெளிவுபடுத்துவதாகும். தமிழ் சொல்வகைக் குறியீடு செய்யத் தேவையான நிரல்கள், கருவிகள் மற்றும் படைப்புகள் இங்கே உள்ளன.

[RDRPOSTagger என்ற கட்டற்ற சொல்வகைக் குறியீடு செய்யும் மென்பொருளை (POS tagger) ](https://github.com/datquocnguyen/RDRPOSTagger) பயன்படுத்தி நீங்கள் உங்கள் தமிழ் உரையை குறியீடு செய்யலாம்.

இந்தக் கருவி 30 சொல்வகைகள் கொண்ட அமிர்தா குறிச்சொல் தொகுப்பு (Amrita Tagset) படி குறியீடு செய்யத் தயார் செய்யப்பட்டுள்ளது. [அமிர்தா குறிச்சொல் தொகுப்பு Resources folder-ல் காண்க.](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/AmritaTagset.txt) குறியீடு செய்த சொல்வங்கி (tagged corpus) பயன்படுத்தி, இயந்திர கற்றல் (machine learning) மூலம் இது செய்யப்பட்டது.

## RDRPOSTagger பயன்படுத்தி சொல்வகைக் குறியீடு செய்வது எப்படி?

1. RDRPOSTagger என்ற கட்டற்ற சொல்வகைக் குறியீடு (POS tagger) செய்யும் மென்பொருளை பயன்படுத்தி நீங்கள் உங்கள் தமிழ் உரையைக் குறியீடு செய்யலாம்.

2. இந்த தளத்தில் இருந்து குறியீடு செய்யும் விதிகள் கோப்பு (.RDR) மற்றும் அகராதி கோப்பு (.DICT) பதிவிறக்கம் செய்தல்.

3. கட்டளை வரியில் (command line) குறியீடு செய்தல்: Your tobetagged.txt file should be in the same format as the rawtest file in the data directory of RDRPOSTagger. Change directory to where you have installed RDRPOSTagger.py and then run this command: python RDRPOSTagger.py tag /path/TrainedModel.RDR /path/GeneratedLexicon.DICT /path/tobetagged.txt It will create a new file named tobetagged.txt.TAGGED in the same folder.

4. பைதான் நிரல் மூலம் குறியீடு செய்தல்: Use the POSTagRDR.py file provided to do the tagging programmatically.

5. மாதிரி குறியீடு செய்த வாக்கியம்: என்ன/QW செய்வது/VBG என்று/COM அவர்களுக்குத்/PRP தெரியவில்லை/VAX ./.

## குறிப்புகள்:

1. RDRPOSTagger பைதான் 2.7-ல் எழுதப்பட்டது. ஆகவே பைதான் 3-ல் வேலை செய்யாது.

2. இந்த ஆவணங்கள் அனைத்தும் லினக்ஸ் (உபுண்டு 14.04) அடிப்படையானவை.

3. நீங்கள் விண்டோஸ் பயன்படுத்துகிறீர்கள் எனில், அதை அமைப்பது எப்படி என்று ஒரு சில வரிகளை எழுதினால் மற்ற விண்டோஸ் பயனர்களுக்கு மிகவும் உதவியாக இருக்கும்.

**Acknowledgement**: Many thanks to Dat Quoc Nguyen and his team at the Department of Computing, Macquarie University, Sydney, Australia for providing RDRPOSTagger software as open source. And particularly for his super fast help with resolving the issues that I ran into while trying to train this tool for Tamil tagging.

# Notes from my work with training the RDRPOSTagger for Tamil
When you download the RDRPOSTagger zip file from GitHub, it comes with a HTML file named FullUsage.html. Open this User Guide in any browser for detailed instructions on how to use the tool. 
## Training the tagger for Tamil using a tagged corpus
This tool can be used for training the tagger for Tamil using a tagged corpus through machine learning. The following steps are based on Ubuntu Linux and Python 2.7.
## Tips for preparing a tagged Tamil text for training
1. Manually scan and remove
* URL fragments that have //
2. GEdit Find-and-replace - Punctuation clean-up (only commas, full stops and question marks are allowed):
* Remove any single and double quotes.
* Remove (or replace with comma) any semicolons and colons.
* Remove any paranthses (){}[]
* Remove any mathematics symbols ><=+x|
* Convert all exclamation marks to dots.
* Add a space in front of all commas.
* Add a space in front of all sentence-ending dots and question marks.
3. Insert a carriage return at the end of each sentence so that there is one sentence per line.
## Convert your existing POS tag format to the one that the RDRPOSTagger expects
I wrote a small Python script for converting the Amrita tag format that I had to the RDR format. [I have uploaded ConvertAmritaToRDR.py to the TamilNLP repo here](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/ConvertAmritaToRDR.py).
## Training for Tamil using the clean formatted Tamil corpus
Once the tagged corpus is available (RDR calls this the gold standard training corpus) and is in the RDRPOSTagger format, training is very simple:
1. Change directory to
`/your/path/RDRPOSTagger/pSCRDRtagger`
2. [The Tamil text file that I used for training is here](https://github.com/AshokR/TamilNLP/blob/master/tamilnlp/Resources/tamil_corpus_tagged_in_rdr_format.txt).
3. Run the command
`python RDRPOSTagger.py train /your/path/tamil_corpus_tagged_in_rdr_format.txt` 
If all goes well, this will produce two files. A model file with the extension .RDR and a lexicon file with an extension .DICT will be generated in the same directory containing the gold standard training corpus. These files can then be used for tagging raw Tamil text.
## Tamil POS Tagging using the model and lexicon files generated in the training process
Run this command:
`python RDRPOSTagger.py tag /your/path/Tamil.RDR /your/path/Tamil.DICT /your/path/Tamil_text_to_be_tagged.txt`

