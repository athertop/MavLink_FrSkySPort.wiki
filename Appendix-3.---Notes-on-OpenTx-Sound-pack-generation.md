The project includes a scrip (opentx_soundfile_generator.sh) located in the repo path /Support_scripts/soundgen which can be used on an Apple Mac to generate custom OpenTx sound packs. To use the script, we first require a data (csv) file containing the details of filenames and the text which will be used for each sound file to be generated.

This csv file can be created by initially downloading the OpenTx provided sound pack CSV file - one is provided for each language in the downloads section of the OpenTx website. For example, browsing to the download section here: http://voices-21.open-tx.org/opentx-taranisplus/en allows the download of a csv file called english-taranis.csv

For OpenTx 2.2, the csv file is most often located  

The CSV file, is actually a semi-colon (rather than comma) seperated variable file containing one line per voice file in the format:

path;filename;EN_phrase_to_be_generated;DE_phrase_to_be_generated;PT_phrase_to_be_generated

**path** - this relates to the path name under the /SOUNDS/<lang>/ folder, so for SYSTEM located voice files, this will be SYSTEM, and for voice files located directly under /SOUNDS/<lang>/ this will be blank.

**filename** - this is the filename which will be generated - this should not include the .wav extension as the script will assume this - so filename only here.

**EN_phrase_to_be_generated** - This is the phrase which will be used by the script if within the script you have chosen the English language - by setting LANG="en" in the script.

**DE_phrase_to_be_generated** - This is the phrase which will be used by the script if within the script you have chosen the German language - by setting LANG="de" in the script.

**PT_phrase_to_be_generated** - This is the phrase which will be used by the script if within the script you have chosen the Portugese language - by setting LANG="pt" in the script.
