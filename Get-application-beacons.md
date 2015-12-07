### Get beacon groups register in your application.

The are beacons grouped by beacon UUID. Each beacon entry has UUID configured while and major and minor are both set 0.

```java
        QuestSDK.getInstance().listApplicationBeacons(new QueryCallback<ListResult<Beacon>>() {
            @Override
            public void onComplete(ListResult<Beacon> result) {
                Log.d(TAG, "onComplete");
                /* The data are beacons grouped by beacon UUID */
            }

            @Override
            public void onFailure(Throwable t) {
                Log.e(TAG, "List App Beacons failure");
            }
        });
```