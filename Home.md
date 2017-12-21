# Usage Notes

## Decoy proteins
Philosopher packs many TPP tools, and they require specific designation of _decoy_ proteins. The identifier __MUST__ be a prefix, usually followed by an underscore, e.g. for a sequence like:  
`sp|Q8I6R7|ACN2_ACAGO Acanthoscurrin-2 (Fragment) OS=Acanthoscurria gomesiana GN=acantho2 PE=1 SV=1`  
the correct way to mark it as a decoy with a prefix `rev` is:  
`rev_sp|Q8I6R7|ACN2_ACAGO Acanthoscurrin-2 (Fragment) OS=Acanthoscurria gomesiana GN=acantho2 PE=1 SV=1`  

If you're using a different prefix, e.g. "_asdf_", you will need to inform PeptideProphet about it. On the corresponding tab change the text field "Command line parameters": `--decoy asdf`. Note that the string itself is not enclosed in parenthesis,
`--decoy "asdf"` __WILL NOT__ work.

## If something is not working on Linux
- Check file permissions on downloaded MSFragger and Philosopher binaries, you need to have execution permissions.


