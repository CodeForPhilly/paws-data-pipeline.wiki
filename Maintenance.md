# How will PAWS interact with the product? 

A PAWS user will log into the UI (https://test.pawsdp.org/) and go to the Admin page, and upload the most recent report of volunteer records from Volgistics. At the next regularly scheduled run time for the pipeline, the pipeline will run the matching logic and identify any new matches, automatically calling the ShelterLuv and the Salesforce APIs. After the matching is complete, the pipeline will push data to PAWS' Salesforce. Within Salesforce, the RFM logic will run and attach an updated RFM score to each constituent. 

# Open Questions

1) We registered the [pawsdp.org](http://pawsdp.org/) domain but could we get a subdomain from PAWS ([dp.phillypaws.org](http://dp.phillypaws.org/) ?) to make renewal easier for PAWS?

