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

date,impressions reçues,key,inventaire,fillRate,cpm,site,emplacement,position,format,annonceur,impressions envoyees,discrepencies,impressions prises,revenu
date,impressions reçues,key,inventaire,fillRate,cpm,site,emplacement,position,format,annonceur,impressions envoyees,discrepencies,impressions facturables,campagne,impressions prises,revenu
2017-03-01,ND,ND,Premium,ND,14.00,Allo Surf,AlloSurf-Loading-1x1,Haut,1 x 1,Protest,826,ND,2083,Campagne Protest - Fevrier 2017,826,11.564

All float are 2-decimals
 
|Field|Format|Description|Sublime|Criteo|Adsense|Rubicon|Adtech|
|---|---|---|---|---|---|---|---|
|date|YYYY-MM-DD||2017-03-01|2017-03-01|2017-03-01|2017-03-01|2017-03-01|
|impressions reçues|INTEGER OR NA||NA|21|42|10345|ND|
|impressions prises|INTEGER OR NA||3511|0|42|6136|2,083.33|
|revenu|FLOAT OR NA||10.79|0|0|/!\8.8704890920548|/!\0.028|
|key|STRING OR NA||1113|383686|1022077801|393178-10|ND|
|inventaire|STRING={AMS Market Place, AdNetwork Fill, Premium}||AMS Market Place|AdNetwork Fill|AdNetwork Fill|AMS Market Place|Premium|
|fillRate|PERCENTAGE OR NA|#num prises/#num reçues|NA|0%|100%|/!\59.313678105365%|ND|
|cpm|FLOAT OR NA|(revenue / impressions prises)*1000|/!\3.0731985189405|NA|0|/!\1.4456468533336|14.40|
|site|STRING||DZFoot|Mango Surf|DZFoot|Allo Surf|Allo Surf|
|emplacement|STRING||DZFoot_1x1_habillage_RG_ATF|MangoSurf_728x90_RG_ATF|DZFoot_300x250_RG_ATF|AlloSurf_300x250_RG_ATF|AlloSurf-Loading-1x1|
|position|STRING||Haut|Haut|Haut|Haut|Haut|
|format|STRING||1600 x 1000|728 x 90|300 x 250|300 x 600|1 x 1|
|annonceur|STRING||Sublime Skinz|Criteo|Google Adsense|Rubicon|Protest|
|impressions envoyees|INTEGER OR NA||15432|NA|NA|11283|826|
|impressions facturables|INTEGER OR NA||/!\ |/!\ |/!\ |/!\ |/!\2,083.33|
|discrepencies|PERCENTAGE OR NA|(1 - (#impr. reçues / #impr. envoyées) * 100'|NA|NA|NA|/!\8.3133918284144%|ND|
|campagne|STRING OR ND||/!\ |/!\ |/!\ |/!\ |Campagne Protest - Fevrier 2017|
