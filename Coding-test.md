# Mysql Task1
`select campaigns.id, campaigns.advertiser_id, count(campaigns.id) as count_id
from campaigns 
inner join advertisers ON campaigns.advertiser_id = advertisers.id
inner join ads ON ads.campaign_id = campaigns.id
where advertisers.id = 100
group by campaigns.id, campaigns.advertiser_id
having count_id >= 50`

# Mysql Task2
`select campaigns.id, campaigns.advertiser_id, count(ads.id) as count_id
from campaigns 
left join ads ON ads.campaign_id = campaigns.id
group by campaigns.id, campaigns.advertiser_id, ads.id
having count_id = 0`

# API Task
### selecting a specific ad:
	REQUEST_METHOD:GET,
	URL:http://localhost/ad,
	REQUEST_BODY: ?id={ad.id}
### selecting all ads of a specific campaign
	REQUEST_METHOD:GET,
	URL:http://localhost/ad,
	REQUEST_BODY: ?campaign_id={campaign.id}
### selecting all ads of a specific advertiser 
	REQUEST_METHOD:GET,
	URL:http://localhost/ad,
	REQUEST_BODY: ?advertiser_id={advertiser.id}
### creating an ad
	REQUEST_METHOD:POST,
	URL:http://localhost/ad,
	REQUEST_BODY: ?title={title}&text={text}&sponsoredBy={sponsoredBy}&trackingUrl={trackingUrl}
### modifying a specific ad
	REQUEST_METHOD:PUT,
	URL:http://localhost/ad,
	REQUEST_BODY: ?id={id}&title={title}&text={text}&sponsoredBy={sponsoredBy}&trackingUrl={trackingUrl}
	