# v2

## Add Log Handlers

Add Log Handlers to warn via slack or email some kind of issues in the platform;

## New 'Email Based' Providers

Following the Adtech case, we now have the possibility to add non-api providers sending the data via email amsconnect+<provider>

## Dynamic Providers

Using the email library, implement dynamic providers without classes definition. When access the endpoint `/<non-implemented-provider>`, the dispatcher will not find a class to handle, but it will verify if there's a email to amsconnect+<non-implemented-provider>

## Performance

 - Processing Time:
   - If the Adserving Table File gets too big, migrate to a database (mongodb or firebase) to reduce processing time;

