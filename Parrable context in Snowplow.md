# Parrable context in Snowplow

[Snowplow](http://snowplowanalytics.com/product/) is a data collector that saves data either in real-time or batch into your own AWS account and allows 'context' extensions to collect partner's data. 

Now that the integration is set up, by having the Snowplow JS tracker and the parrable loader in a page, the data from the parrable object can be passed into the Snowplow collector and saved the schemas setup on the AWS account where data is being collected. Besides capturing the `eid` and `output`, by configuring the API Enrichment setup on Snowplow, the `eid` can be decrypted into `browserid` and saved into its correct schemas. The data form here is then used for analyzing by the client.



![snowplow](./snowplow.png)

## Iglu central (Schemas, Redshift SQL, JSON Path)

https://github.com/snowplow/iglu-central/releases/tag/r70

https://github.com/snowplow/iglu-central/releases/tag/r64 (original, patched in r70)

https://github.com/snowplow/iglu-central/tree/master/schemas/com.parrable

## Javascript tracker

https://github.com/snowplow/snowplow-javascript-tracker/issues/525

https://github.com/Parrable/snowplow-javascript-tracker/releases/tag/parrable-alpha

## Enrichment API

https://github.com/Parrable/com.parrable-snowplow-pipeline/blob/master/jobs/qa/snowplow/enrichments/api_request_enrichment_config.json.tmpl

https://github.com/snowplow-proservices/com.parrable-snowplow-pipeline/blob/master/jobs/qa/snowplow/enrichments/api_request_enrichment_config.json.tmpl

----

deployed snowplow tag in http://snowplow.parrabletest1.com/

vanilla tag: 

```javascript
<!-- Snowplow starts plowing -->
<script type="text/javascript">

    ;(function(p,l,o,w,i,n,g){if(!p[i]){p.GlobalSnowplowNamespace=p.GlobalSnowplowNamespace||[];
    p.GlobalSnowplowNamespace.push(i);p[i]=function(){(p[i].q=p[i].q||[]).push(arguments)
    };p[i].q=p[i].q||[];n=l.createElement(o);g=l.getElementsByTagName(o)[0];n.async=1;
    n.src=w;g.parentNode.insertBefore(n,g)}}(window,document,"script","//d9syzsog0czf0.cloudfront.net/LPCT2B1QbA7mcTDHMi42LjI.js","snowplow"));

    window.snowplow('newTracker', 'co', 'com-parrable-qa.collector.snplow.net', {
      platform: 'web',
      post: true,
      contexts: {
        webPage: true,
        performanceTiming: true
      }
    });
    window.snowplow('enableActivityTracking', 30, 30); // Ping every 30 seconds after 30 seconds
    window.snowplow('enableLinkClickTracking');
    window.snowplow('trackPageView');
</script>
<!-- Snowplow stop plowing -->
```

Redshift access credentials through Passpack, using IP `52.54.94.41`

Parrable context tag (after Parrable loader using tag `ceb6ed99-caef-4c87-bbbe-361528d5e792`)

```javascript
<!--Snowplow starts plowing-->
<script>
  ;(function(p,l,o,w,i,n,g){if(!p[i]){p.GlobalSnowplowNamespace=p.GlobalSnowplowNamespace||[];
  p.GlobalSnowplowNamespace.push(i);p[i]=function(){(p[i].q=p[i].q||[]).push(arguments)
  };p[i].q=p[i].q||[];n=l.createElement(o);g=l.getElementsByTagName(o)[0];n.async=1;
  n.src=w;g.parentNode.insertBefore(n,g)}}(window,document,"script","http://snowplow.parrabletest1.com/snowplow.js","snowplow"));
  
  window.snowplow('newTracker', 'co', 'com-parrable-qa.collector.snplow.net', {
  platform: 'web',
  post: true,
  contexts: {
      webPage: true,
      performanceTiming: true,
      parrable: true
  }
  });
  window.snowplow('enableActivityTracking', 30, 30); // Ping every 30 seconds after 30 seconds
  window.snowplow('enableLinkClickTracking');
  window.snowplow('trackPageView');
</script>
<!--Snowplow stop plowing -->
```

Fork of js tracker for Parrable context present at 

* http://snowplow.parrabletest1.com/snowplow.js
* [http://cdn.parrable.com/js/sp.js](http://cdn.parrable.com/js/sp.js) (min version, recommended)
* http://cdn.parrable.com/js/snowplow.js](http://cdn.parrable.com/js/snowplow.js) (unmin version, for debug)

----

# Data

SNOWPLOW connection

> database: `snowplow`

> schema: `atomic`

> table: `events`, `com_parrable_encrypted_payload_1`, `com_parrable_decrypted_payload_1`

Data of collector saved on `events` table. 

Data of parrable context saved on `com_parrable_encrypted_payload_1` table and `com_parrable_decrypted_payload_1`

----

## Testing

1. AWS Setup

   1. Setup an AWS account as documented [here](https://github.com/snowplow/snowplow/wiki/AWS-sub-account-setup)
   2. Create IAM user credentials for the user setting up the Snowplow pipeline as d
   3. Documented [here](https://github.com/snowplow/snowplow/wiki/Setup-IAM-permissions-for-users-installing-Snowplow).
   4. Share the IAM user credentials (username, password, login URL) securely via Passpack.com. Our Passpack account is ‘alexanderdean’ (nickname 'alexdean'). Instructions on sharing data securely via Passpack can be found [here](https://help.passpack.com/knowledgebase/idx.php/35/184/article/How-to-Share-a-Password-with-Someone.html)

2. Testing of vanilla Snowplow and Redshift access

3. Testing of Parrable forked JS tracker (and JSON Schemas, SQL) -> eid showing up

4. Testing of Enrichment API setup -> browserid showing up

5. Load testing by client

   ​