# Corpus testing and symbol rescoring

_This requires rspamd >= 1.7_

This will detail the procedures for testing a corpus of ham/spam mail into ham and spam logs for the purposes of generating the optimum symbol scores for maximum accuracy.

## TODO

- Fix log output from `rspamadm corpus_test` to include the input filename to make it possible to look at all of the mail in the corpus which hits a specific symbol.

- Set-up nightly corpus testing and automatic symbol rescoring with score updates pushed out via rpamd_update.

- Create procedure for rspamd users to be able to upload their ham and spam logs for inclusion into nightly corpus testing and rescoring.