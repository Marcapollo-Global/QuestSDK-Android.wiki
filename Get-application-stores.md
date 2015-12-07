### Get stores registered in your application

```java
QuestSDK.getInstance().listApplicationStores(new QueryCallback<ListResult<Store>>() {
    @Override
    public void onComplete(ListResult<Store> result) {
        /* Handle store list */
    }

    @Override
    public void onFailure(Throwable t) {
        Log.e(TAG, "List App Stores failure");
        t.printStackTrace();
    }
});
```