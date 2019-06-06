This page contains description of `GeoDataSdk` public interface.

### Method initialize
```java
static boolean GeoDataSdk.initialize(Context context, String apiKey)
```
This method initializes GeoDataSDK.
##### Parameters
* `context` -- application context;
* `apikey` -- application security key (must not be null);
##### Return value
`true` if GeoDataSDK was initialized successfully, `false` otherwise.

### Method finish
```java
static void finish(Context context)
```
This method stops coordinates' collecting and uploading.
##### Parameters
* `context` -- application context.

### Method setServiceInterval
```java
static void GeoDataSdk.setServiceInterval(Context context, long millis)
```
This method modifies coordinates' collecting frequency. **Default:** 1 minute.
##### Parameters
* `context` -- application context;
* `millis` -- interval time in milliseconds.

### Method setUploadInterval
```java
static void GeoDataSdk.setUploadInterval(Context context, long millis)
```
This method modifies coordinates' upload frequency. **Default:** 1 hour.
##### Parameters
* `context` -- application context;
* `millis` -- interval time in milliseconds.

### Method setStatisticsEnabled
```java
static void setStatisticsEnabled(Context context, boolean enabled)
```
This method sets `enabled` state of coordinates' collecting and uploading. **Default:** true.
##### Parameters
* `context` -- application context;
* `enabled` -- true if coordinates should be collected and uploaded, false otherwise.

### Method setDebugEnabled
```java
static void setDebugEnabled(Context context, boolean enabled)
```
This method sets `enabled` state of debug `logcat` output. **Default:** false.
##### Parameters
* `context` -- application context;
* `enabled` -- true if debug output is needed, false otherwise.