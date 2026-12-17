# Cisco Umbrella S3 Collector

This collector template allows you to collect the Umbrella logs

## Configuring

You must replace two placeholders in the configuration:

`cisco-managed-us-west` in the S3 bucket (unless that is the correct value!)

`'your_account_id'` in the Path expression with your account ID

And you'll need to configure auth on your own


Update the schedule to preference. By default it's set to run every 10 minutes, looking at a 10 minute window 30 mins ago: `-30m@m` to `-20m@m`. The gap is due to Cisco sometimes being slow to update the bucket contents. We want to give them time to settle.


### Event Breaker

Import the provided event breaker. If you change the name of the EB, update the collector to reference the correct one.

## Author
Jon Rust <jon@cribl.io>
