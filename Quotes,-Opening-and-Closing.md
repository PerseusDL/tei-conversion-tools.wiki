Note: as of the date of this edit, `@rend="merge"` is the preferred means of handling `<q>` or `<quote>` that span containers.

The first `<q>` or `<quote>` has no `@rend="merge"` attribute, but all subsequent ones should. 

This also applies when using the `<said>` tag.


***
(Older information)


The question of how to handle quotes is not yet entirely settled. 

Paraphrasing @balmas: Q/Quotes to HTML entities or milestones indicating start/end quote.  We need to solve this problem for quotes that cross the hierarchy or else stick to creating opening/closing quotes at each hierarchy break.  I think there are arguments for either approach and honestly don't care which we use as long as we just decide something and document what we decided.  I think the use of entities and/or milestones is easier to implement reliably than the re-opening/closing quote business though. 

A couple of solutions have been proposed. One is using `<milestone type="startquote"/>` and `<milestone type="endquote"/>`. Another is using `<quote rend="merge">`, if the quote element should be joined with the proceeding one. 

For now, [ask what to do in your particular case](Questions-and-Decisions,-Asking-and-Reaching).