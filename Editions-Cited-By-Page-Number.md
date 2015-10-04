# Proposal for adding logical breaks to works with page-based canonical citation schemes

When users ask for a Stephanus page/section, a Bekker page/column/line etc., we return the chunk of text that contains that chunk. In practice, that is fine because the page/section references are very soft -- the line numbers associated with Bekker pages often reflect the line breaks in a later edition (e.g., the OCT).

How hard is it for us to catch queries such as "Aristotle 344b14", convert it to "334b10" or "334b15" and then call up the full chunk of which this is a part?

## In Plato, use the SP tags to initiate DIVs where these exist in sufficient number.

Where SP tags enclose more than some set amount of text (1000 words? 500 words? ??), we could break the SP into chunks, restarting the SP.

plat.tet1_gk.xml	words [41422] sp tags [361] words-per-sp tag [114] milestoneparas [669] words-per-para-milestone [61] paras [362] words-per-para [114]

plat.tet2_gk.xml	words [79480] sp tags [3846] words-per-sp tag [20] milestoneparas [0] words-per-para-milestone [0] paras [3846] words-per-para [20]

plat.tet3_gk.xml	words [69594] sp tags [2547] words-per-sp tag [27] milestoneparas [442] words-per-para-milestone [157] paras [2547] words-per-para [27]

plat.tet45_gk.xml	words [47989] sp tags [1934] words-per-sp tag [24] milestoneparas [594] words-per-para-milestone [80] paras [1934] words-per-para [24]

plat.tet6_gk.xml	words [68799] sp tags [2403] words-per-sp tag [28] milestoneparas [344] words-per-para-milestone [199] paras [2403] words-per-para [28]

plat.tet789_gk.xml	words [62730] sp tags [1059] words-per-sp tag [59] milestoneparas [0] words-per-para-milestone [0] paras [1060] words-per-para [59]

plat.crito_gk.xml	words [4457] sp tags [95] words-per-sp tag [46] milestoneparas [4] words-per-para-milestone [1114] paras [95] words-per-para [46]

plat.euthyph_gk.xml	words [5593] sp tags [232] words-per-sp tag [24] milestoneparas [0] words-per-para-milestone [0] paras [232] words-per-para [24]


## Where there are no, or very few, SP tags, use the MILESTONE-Paragraphs to divide the text. 

We have preserved in our XML paragraph breaks from the original edition. These are not the rigid paragraph breaks that we get from TEI XML (e.g., we add a P tag within every SP). There are enough of these to provide reasonable chunking.

plat.apol_gk.xml	words [8958] sp tags [0] words-per-sp tag [0] milestoneparas [73] words-per-para-milestone [122] paras [1] words-per-para [8958]

plat.l_gk.xml	words [17304] sp tags [0] words-per-sp tag [0] milestoneparas [57] words-per-para-milestone [303] paras [13] words-per-para [1331]

plat.rep_gk.xml	words [89826] sp tags [1] words-per-sp tag [89826] milestoneparas [4234] words-per-para-milestone [21] paras [11] words-per-para [8166]

plat.sym_gk.xml	words [17737] sp tags [5] words-per-sp tag [3547] milestoneparas [236] words-per-para-milestone [75] paras [5] words-per-para [3547]

plat.laws_gk.xml	words [106375] sp tags [1809] words-per-sp tag [58] milestoneparas [126] words-per-para-milestone [844] paras [1809] words-per-para [58]






## In CAG and the Catena, use the P tags to initiate DIVs

There are enough P tags already in place in CAG and the Catena files so that, on average, there are between c. 30 and 300 words in each chunk in a P tag.


/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_09.xml	words [308634] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [952] words-per-para [**324**]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/catena_3.xml	words [138612] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [4042] words-per-para [**34**]


/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_01.xml	words [475443] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [4337] words-per-para [109]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_02_1.xml	words [229576] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [1180] words-per-para [194]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_02_2.xml	words [415791] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [4819] words-per-para [86]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_02_3.xml	words [136485] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [2188] words-per-para [62]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_03_1.xml	words [122724] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [1890] words-per-para [64]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_03_2.xml	words [133302] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [1874] words-per-para [71]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_04_1.xml	words [119802] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [2398] words-per-para [49]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_04_2.xml	words [473973] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [7629] words-per-para [62]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_05_1-3.xml	words [285800] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [3877] words-per-para [73]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_05_4-6.xml	words [153272] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [637] words-per-para [240]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_06_1-2.xml	words [350224] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [5213] words-per-para [67]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_07.xml	words [408526] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [2735] words-per-para [149]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_08.xml	words [323179] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [4801] words-per-para [67]


/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_10.xml	words [352462] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [5262] words-per-para [66]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_11.xml	words [177331] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [2223] words-per-para [79]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_12_1-2.xml	words [250759] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [5005] words-per-para [50]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_13_1-2.xml	words [384328] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [3933] words-per-para [97]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_13_3.xml	words [329248] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [5537] words-per-para [59]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_14_1.xml	words [388073] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [7048] words-per-para [55]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_15.xml	words [336761] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [4706] words-per-para [71]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_16-17.xml	words [513142] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [6493] words-per-para [79]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_18_1-2.xml	words [324001] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [4771] words-per-para [67]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_19.xml	words [256387] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [3647] words-per-para [70]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_20.xml	words [314870] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [3332] words-per-para [94]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_21_1.xml	words [229851] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [4528] words-per-para [50]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_22_1.xml	words [229856] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [4529] words-per-para [50]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/cag_23.xml	words [288266] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [3174] words-per-para [90]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/catena_1.xml	words [163159] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [2179] words-per-para [74]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/catena_2.xml	words [142119] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [2520] words-per-para [56]


/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/catena_4.xml	words [172301] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [1544] words-per-para [111]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/catena_5.xml	words [147923] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [2562] words-per-para [57]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/catena_6.xml	words [125672] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [1982] words-per-para [63]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/catena_7.xml	words [190537] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [1980] words-per-para [96]

/Users/gcrane2/Dropbox (Perseus DL)/DDD 2014/Greek-justwork/catena_8.xml	words [194167] sp tags [0] words-per-sp tag [0] milestoneparas [0] words-per-para-milestone [0] paras [4266] words-per-para [45]

# Previous Discussion
This is an open question. 

The following exchange between Dr. Thomas Koentges, a researcher at the University of Leipzig, and Bridget Almas, lead developer, might be helpful when deciding how to handle these texts:

K: 

"The Stephanus page-break is not an editorial or authorial decision in the same way a e.g. a verse break or chapter break. It is a print-necessity. CTS would still work the same way if we refer to a sentence as e.g. 448a.3 instead of 448a.3-448b.1. And no paper-Gorgias reader would be confused. My suggestion of using the start of the sentence as decider would just be a digital adaption of the physical Stephanus-pagination-bound citation. It would also make the CTS and the XML look nicer, wouldn't it?"

A:

"So, talking only about the citation scheme for Plato if it's a true statement that each Stefanous page always starts and ends with a complete sentence, then I see no technical problem with adding a sentence level as a sub-citation scheme to the Plato files, so that you can cite by Stefanous page or by Stefanous page and sentence.

However, if it's possible that sentences cross Stefanous pages, then we should not make the sentences part of the citation scheme."

K: 

""However, if it's possible that sentences cross Stefanous pages, then we should not make the sentences part of the citation scheme."

Why? We would pinpoint the sentence more precise than before and as I said before it was not an active editorial decision that led to the sentence starting on one page and ending on another and that we ought to preserve."

A:

"I see only 2 possibilities here, for using Stefanous pages together with sentences which cross them, neither of which make sense to me:

1) you have 343a.5 and 343b.1 referrring to the beginning and end of the same sentence (the 5th sentence in 343a and the 1st in 343b)

2) you have 343a.5 and 343b.5 referring to the beginning and end of the same sentence (the 5th sentence in the work)

If you mean the former, I think it's just making the scheme more confusing

If you mean the latter, it's contrary to the CTS standard and not doable.

Of course, the problem of sentences which cross Stefanous boundaries is very painful, e.g., when trying to extract text to produce annotations which work on full sentences.  And so this might be very valid argument against using Stefanous pages as our "canonical" scheme.  This is an editorial decision which ultimately I believe is Greg's to make.

From the purely technical standpoint, I think we will have to say that any text for which a canonical citation scheme cannot be assigned right now, for whatever reason, will not be available for loading and working with in Perseus/Perseids until after we've addressed all that are. "

K: 

"What I am proposing it's neither of the two options. Using page numbers in a CTS system is problematic anyway. However, it is a good orientation for Plato/Aristotle, but as you correctly pointed out there are issues with incomplete sentence because of the Stephanus pages.

So here is my suggestion: we invent a CTS system that is based on the physical Stephanus pages, but adapted to our needs by applying the simple rule: "If a sentence starts on a Stephanus page, the whole sentence (not only the start of it) belongs to that Stephanus page." That means for a better citation scheme we pretend that the page did not end where it really ends, but ends with the end of its last sentence (I attached a little drawing).

It is a consistent scheme that does not confuse anybody. It would be easily expressed in CTS and XML, In addition you can still use it to cite any paper edition. Because of the page break and because it is always only one sentence, the paper-Stephanus and the digital-Stephanus are never massively out of sync. Problem solved."

C: 

"I will look into this and come up with an opinion. "