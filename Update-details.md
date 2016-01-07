Below is a summary of updates to forms not detailed in commits.

1-7-2016:
* Repo renamed to fl_islandora_forms.
* This wiki page created to help in logging form changes.

Oct 2015:

2. The value options for relatedItem type attribute had a number of problems. I fixed these last week. isReferencedBy, otherFormat, otherVersion, and reviewOf all had spaces in them. Preceding was spelled wrong. These problems can likely be attributed to the forms.

3. There’s still a typo in a subfield of languageOfCataloging that I fixed but need to proliferate across all forms. It wouldn’t cause invalid MODS, just prevent users from editing that particular field.

4. Matthew at FSU pointed out that Full MODS typeOfResource has the invalid option sound recording-music – should be sound recording-musical. This is now fixed.

5. Referencing the mods schema in the form builder does appear to apply the correct sequencing to elements but so far I’ve had no luck using the same method to validate the formatting of a date.

6. typeOfResource has a problem in Simple MODS - 'software multimedia' does not have a necessary comma in place. Full MODS not affected. I’ve fixed the problem but still need to proliferate the fix.

