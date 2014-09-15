 * use NER-Tagger to predefine classes used for domain fitting
    * person names should match exactly (watch out for second names)
    * places?
 * Label preprocessing (introduce several label variants for one mentioning instead of operating on one, add score to them maybe)
    * lemmatising
    * treat abbreviations separately
 * Candidate detection
    * incooperate entity scores e.g. prominence too lower the number of candidates and speed up the process
 * Index
    * index entities with brackets once with and once without brackets