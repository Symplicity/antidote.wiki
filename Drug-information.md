The data in antidote comes from the [openFDA](https://open.fda.gov/api/reference/) and [RxNorm](http://rxnav.nlm.nih.gov/APIsOverview.html) APIs (the Prescribable content that has an open licence). The import is done through an artisan command that is scheduled to run monthly 

`php artisan import:drug`

the command has several options that allow it to be used for debugging purposes. The options can be seen by running 

`php artisan help import:drug`

`  --limit - to limit the number of drugs imported`  
`  --skip - number of records to be skipped from the beginning`  
`  --ids - provide a csv list of rxcuis to be imported`  
`  --names - provide a csv list of drug names to be imported`  
`  --debug - do not save in the db, only print in console`  
`  --verbose - show the calls to the APIs`  

It utilizes the `OpenFDA`, `RXNorm` and `RXClass` services found in `app\Services` that make the actual API calls. To relate the data rxcuis assigned in the RXNorm database are used ([more in RXNorm Technical Documentation](http://www.nlm.nih.gov/research/umls/rxnorm/docs/index.html)). The normalized drug form rxcuis are linked to the openfda.rxcui field in the OpenFDA data through a process of harmonization ([more on the openfda field in the openFDA API](https://open.fda.gov/api/reference/#openfda-fields)).
