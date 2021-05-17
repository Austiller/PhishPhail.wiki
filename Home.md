PhishPhail is a work-in-progress django web-app that allows you to create ML models to identify potentially malicious sites via certstreams.


Recently add support for tags, brand and keyword management

### Listing of FQDN's Found
View the FQDN's, Domains and Subdomains identified by the model in real time. You can even download reporting data in CSV file-format
> ![FQDN List](https://i.imgur.com/COesdIM.png)


### View FQDN details, including associated keywords and brands.
View associated brands, tags and keywords with the found FQDN. PhishPhail is capable of identifying brands and keywords that have also been squated.  
> ![FQDN Details](https://i.imgur.com/6ivJYU3.png)

### Add/Manage Keywords
Add, remove and tag keywords commonly associated with phishing urls, e.g. giftcard, ipod,winner etc
>![Manage Keywords](https://i.imgur.com/aRIOCZW.png)

### Add/Manage Brands 
Keep track of brands specific to your use-cases
>![Manage Tracked Brands](https://i.imgur.com/RJSrAPD.png)

### Add/Manage Squated Words
Add, remove or tag words that are often squated 
>![Manage Frequently Squated Words](https://i.imgur.com/0QwNiLL.png)

### View/Manage Tags
View other keywords, brands and squated words that share the same tag.
>![Manage Frequently Squated Words](https://i.imgur.com/VDtVcqw.png)


### You can Manage multiple models
>![Manage Models](https://i.imgur.com/4dna9Sb.png)

### View Model Details:
>![](https://i.imgur.com/9A8onXR.png)

### Update Training Sets:
>![update training sets](https://i.imgur.com/dc5YPyD.png)

### Requirements:
* certstream==1.10
* Django>=2.1.3
* pandas==1.2.4
* django-background-tasks==1.2.5
* django-crispy-forms==1.7.2
* django-filter==2.2.0
* psycopg2==2.7.7
* python-Levenshtein==0.12.0
* scikit-learn==0.20.0
* scipy==1.1.0
* sklearn==0.0
* StringDist==1.0.9
* tldextract==2.2.0
* XlsxWriter==1.1.2
* redis==3.5.3
* celery==5.0.5
* django-taggit==1.4.0

### Coming Soon:

* **Django-REST Framework:** Incorporating the Django-REST Framework will allow for integrations with existing security tools, allowing for the potential to automate the update process for the training set.   
* **Live Summary Metrics:** Live Charts and summary metrics of the model status and found FQDNs