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