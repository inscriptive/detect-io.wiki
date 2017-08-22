# API Reference

## Creating a Timeseries and Appending Data

The simplest way to create a timeseries with Detect.io is to simply start appending to it!
To append to a timeseries, make an HTTP POST to the `/append` endpoint with a JSON payload.


| Name | Description |
|------|-------------|
| **timeseries_id** | The timeseries's unique ID within the project |
| **api_token** | The API token for the project |
| **interpolation_period_millis** | The duration, in milliseconds, to which Detect.io should interpolate samples of this timeseries. This must be set for the first call to `/append`, but is not necessary thereafter. |
| **samples** | A list of samples |

Samples have the following structure:

| Name | Description |
|------|-------------|
| **timestamp** | A number of milliseconds since the epoch |
| **value** | A floating point value |

