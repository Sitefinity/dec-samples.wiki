### Custom personalization methods
The Sitefinity Insight JavaScript SDK provides a functionality for personalization by persona, campaign and lead scoring. 
It exposes the following methods:
* **personalizationClient.isInPersonas**(scoringIds, doneCallback, failCallback, subjectKey)
* **personalizationClient.isInCampaigns**(campaignIds, doneCallback, failCallback) 
* **v2.personalizationClient.isInLeads**(scoringIds, doneCallback, failCallback, subjectKey) - **personalizationClient.isInLeads** is deprecated!


#### Client instance
```js
var sfInsightClient = new sfDataIntell.Client({
    apiKey: '<please paste the apiKey of you datacenter here>',
    authToken: 'appauth <please paste the access token of your datacenter here>',
    subjectKey: '164f2d19-4724-4de4-ac2c-50b06f9a6ab7', // This can be left null or empty to auto generate id
    source: 'QuantumInsightDemo',
    trackPageVisits: true,
    instrument: true
});
// Pass more information about the subject
var subjectMetadata = {
    'FirstName': 'John',
    'LastName': 'Doe',
    'Email': 'john.doe@progress.com'
};
sfInsightClient.subjectMetadataClient.writeSubjectMetadata(subjectMetadata);
```
#### Example by Persona
```js
// sfInsightClient must be initialized beforehand
sfInsightClient.personalizationClient.isInPersonas(
    '1,3,5', // Personas' ids to check for
    function (data, textStatus, jqXHR ) { ... }, // done callback
    function (jqXHR, textStatus, errorThrown) { ...}, // fail callback
    '164f2d19-4724-4de4-ac2c-50b06f9a6ab7' // (optional) subject Id
    });
});
```	

#### Example by Campaign
```js
// sfInsightClient must be initialized beforehand
sfInsightClient.personalizationClient.isInCampaigns(
    '7,11', // Campaign's ids to check for
    function (data, textStatus, jqXHR ) { ... }, // done callback
    function (jqXHR, textStatus, errorThrown) { ...} // fail callback
    });
});
```	


#### Example by Lead Scoring V2
```js
sfInsightClient.v2.personalizationClient.isInLeads(
    '13,17,19',  // Lead scoring's ids to check for
    function (data, textStatus, jqXHR ) { ... }, // done callback
    function (jqXHR, textStatus, errorThrown) { ...}, // fail callback
    '164f2d19-4724-4de4-ac2c-50b06f9a6ab7' // (optional) subject Id
    });
});
```	