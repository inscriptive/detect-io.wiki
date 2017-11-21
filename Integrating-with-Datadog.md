To integrate with your Datadog setup:

* [Create](https://app.datadoghq.com/account/settings#api) a revokable application key for Detect.io.
* Navigate to the `Add Metrics > Datadog` tab of your Detect.io project page, and enter both the API and Application keys as they appear on your Datadog [account settings page](https://app.datadoghq.com/account/settings#api)
* Enter a Datadog [query string](https://docs.datadoghq.com/graphing/) and hit `Preview`. Depending on the query, the preview may consist of multiple time series.
* Hit `Create` to create the time series shown in the preview. Detect.io will immediately start watching for anomalies.