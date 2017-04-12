AMS.Connect should be able to retrieve data from REST API of several PROVIDERS
We'd like to call PROVIDERS data with `AMS.Connect/<PROVIDERS>`. By default it should retrieve today datas.

## Dispatcher
In order to achieve it we should implement a Dispatcher that will call the correct PROVIDER Controller.

## PROVIDER Controllers

- Load config, include url, params and authentication type, ie. `HTTP Basic authentication`
- Call Request Service
- Call PROVIDER Presenter

## PROVIDER Presenters

- Process response if successfull
- Return processed response (AMS Format)

## Request Service
Make Request and Log it

## Logger Service

# Push local changes

> First, add the modified files to the local git repository:`$ git add .`
Now commit the changes to the repository:
`$ git commit -m "Demo"`
Now deploy, just as you did previously:
`$ git push heroku master`

# AMS Format


|Field|Example of value|Format|Description|Sublime|Criteo|
|---|---|---|---|---|---|
|date|2017-03-01|YYYY-MM-DD||2017-03-01|2017-03-01|
|impressions reçues|10000|INTEGER OR NA||NA|21|
|impressions prises|10000|INTEGER OR NA|3511|0|
|revenu|10000,90|FLOAT OR NA||10.79|0|
|key|1113|STRING OR NA||1113|383686|
|inventaire|AMS Market Place|STRING={AMS Market Place, AdNetwork Fill, Premium}||AMS Market Place|AdNetwork Fill|
|fillRate|2.15%|PERCENTAGE (2-decimals) OR NA|#num prises/#num reçues|NA|0%|
|cpm|3.07|FLOAT (2-decimals) OR NA|(revenue / impressions prises)*1000|/!\3.0731985189405|NA|
|site|DZFoot|STRING||DZFoot|Mango Surf|
|emplacement|DZFoot_1x1_habillage_RG_ATF|STRING||DZFoot_1x1_habillage_RG_ATF|MangoSurf_728x90_RG_ATF|
|position|Haut|STRING||Haut|Haut
|format|1600 x 1000|STRING||1600 x 1000|728 x 90|
|annonceur|Sublime Skinz|STRING||Sublime Skinz|Criteo|
|impressions envoyees|15432|INTEGER OR NA||15432|NA|
|discrepencies|2.15%|PERCENTAGE (2-decimals) OR NA|(1 - (#impr. reçues / #impr. envoyées) * 100'|NA|NA