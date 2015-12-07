Get the store(s) that a given beacon belongs to.

```java
QuestSDK.getInstance().listBeaconStores(beacon, new QueryCallback<ListResult<Store>>() {
    @Override
    public void onComplete(ListResult<Store> result) {
        /* handle stores */
    }

    @Override
    public void onFailure(Throwable t) {
        Log.e(TAG, "List Beacon Stores failure");
    }
});
```