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

date,impressions reçues,impressions prises,revenu,key,inventaire,fillRate,cpm,site,emplacement,position,format,annonceur,impressions envoyees,discrepencies
2017-03-01,NA,3511,10.79,1113,AMS Market Place,NA,3.0731985189405,DZFoot,DZFoot_1x1_habillage_RG_ATF,Haut,1600 x 1000,Sublime Skinz,15432,NA

|Field|Example of value|Format|Description|
|---|---|---|---|
|date|2017-03-01|YYYY-MM-DD||
|impressions reçues|10000|INTEGER OR NA||
|impressions prises|10000|INTEGER OR NA||
|revenu|10000,90|FLOAT OR NA||
|key|1113|STRING OR NA||
|inventaire|AMS Market Place|STRING={AMS Market Place, AdNetwork Fill, Premium}||
|fillRate|2.15%|PERCENTAGE (2-decimals) OR NA|#num prises/#num reçues|
|cpm|3.07|FLOAT (2-decimals) OR NA|(revenue / impressions prises)*1000|
|site|DZFoot|STRING||
|emplacement|DZFoot_1x1_habillage_RG_ATF|STRING||
|position|Haut|STRING||
|format|1600 x 1000|STRING||
|annonceur|Sublime Skinz|STRING||
|impressions envoyees|15432|INTEGER OR NA||
|discrepencies|2.15%|PERCENTAGE (2-decimals) OR NA|(1 - (#impr. reçues / #impr. envoyées) * 100'|