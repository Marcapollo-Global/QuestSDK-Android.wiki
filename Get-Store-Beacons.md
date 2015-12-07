Get beacons in a specified store

```java
QuestSDK.getInstance().listStoreBeacons(store.getUuid(), new QueryCallback<ListResult<Beacon>>() {
    @Override
    public void onComplete(ListResult<Beacon> result) {
        /* handle store beacons */
    }

    @Override
    public void onFailure(Throwable t) {
        Log.e(TAG, "List Store Beacons failure");
    }
});
```