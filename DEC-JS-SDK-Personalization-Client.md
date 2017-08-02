### Custom personalization methods
The Digital Experience Cloud JavaScript SDK provides a functionality for personalization by persona, campaign and lead scoring. 
It exposes the following methods:
* **personalizationClient.isInPersonas**(scoringIds, doneCallback, failCallback, subjectKey)
* **personalizationClient.isInCampaigns**(campaignIds, doneCallback, failCallback) 
* **v2.personalizationClient.isInLeads**(scoringIds, doneCallback, failCallback, subjectKey) - personalizationClient.isInLeads is depricated!


#### Client instance
```
var clientOptions = {
	apiKey: 'data_center_api_key_guid',
	authToken: 'appauth data_center_application_key_guid',
	source: 'data_source_name',
	autoTracking: false,
	subjectKey: 'subject_key''
};
var decClient = new sfDataIntell.Client(clientOptions);
```
#### Example by Persona
```
<script>
	$(function() {
		var decClient = new sfDataIntell.Client({
			apiKey: '4d96b1a8-ddaf-f9d9-a597-e7fa8c64b4bf',
			authToken: 'appauth 4CBD4B71-7AD7-8499-5567-31659C8E8F22',
			source: 'data_source_name',
			autoTracking: false
		});
	
		decClient.personalizationClient.isInPersonas(
			'1,3,5', 
			function (data, textStatus, jqXHR ) { ... }, 
			function (jqXHR, textStatus, errorThrown) { ...}
		});
	});
</script>
```	


#### Example by Campaign
```
<script>
	$(function() {
		var decClient = new sfDataIntell.Client({
			apiKey: '4d96b1a8-ddaf-f9d9-a597-e7fa8c64b4bf',
			authToken: 'appauth 4CBD4B71-7AD7-8499-5567-31659C8E8F22',
			source: 'data_source_name',
			autoTracking: false
		});
	
		decClient.personalizationClient.isInCampaigns(
			'7,11', 
			function (data, textStatus, jqXHR ) { ... }, 
			function (jqXHR, textStatus, errorThrown) { ...}
		});
	});
</script>
```	


#### Example by Lead Scoring
```
<script>
	$(function() {
		var decClient = new sfDataIntell.Client({
			apiKey: '4d96b1a8-ddaf-f9d9-a597-e7fa8c64b4bf',
			authToken: 'appauth 4CBD4B71-7AD7-8499-5567-31659C8E8F22',
			source: 'data_source_name',
			autoTracking: false
		});
	
		decClient.personalizationClient.isInLeads(
			'13,17,19', 
			'{"data_source_name":["subject_name_1", "subject_name_2"]}', 
			function (data, textStatus, jqXHR ) { ... }, 
			function (jqXHR, textStatus, errorThrown) { ...}
		});
	});
</script>
```	