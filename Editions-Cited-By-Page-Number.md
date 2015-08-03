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
