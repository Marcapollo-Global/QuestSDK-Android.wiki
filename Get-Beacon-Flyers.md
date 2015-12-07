```java
QuestSDK.getInstance().listBeaconFlyers(beacon, new QueryCallback<ListResult<Flyer>>() {
    @Override
    public void onComplete(ListResult<Flyer> result) {
        /* handle flyers */
    }

    @Override
    public void onFailure(Throwable t) {
        Log.e(TAG, "List Beacon Flyers failure");
    }
});
```