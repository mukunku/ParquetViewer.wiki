# ParquetViewer Analytics

Starting with [version 2.7.1](https://github.com/mukunku/ParquetViewer/releases/tag/v2.7.1) the app now gives users the ability to opt-in to share anonymous usage data; helping make the app better. 

Data being shared can be seen in [AllEvents.cs](https://github.com/mukunku/ParquetViewer/blob/master/src/ParquetViewer/Analytics/AllEvents.cs)

## Privacy Policy

The app uploads the anonymous usage data to Amplitude, the app's analytics provider. ParquetViewer values user privacy at the utmost level and commits to the following:
* Users are always opted-out by default and need to opt-in to share anonymous usage data.
* PII is never logged. (Example: IP address, country, etc. is **never** recorded)
* Parquet data is **never** logged.

## How to Opt-in / Opt-out

You may toggle analytics sharing on/off at any time by clicking on `Help → Share Usage Data`