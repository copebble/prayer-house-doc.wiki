# Trouble Shooting

## 📌 NestedScrollView 관련
```
Build scheduled during frame.
While the widget tree was being built, laid out, and painted, a new frame was scheduled to rebuild the widget tree.
This might be because setState() was called from a layout or paint callback.
```
NestedScrollView에서 반복해서 스크롤 up or down을 하면 위와 같은 에러메시지가 나오게 됨

link: https://github.com/flutter/flutter/issues/104798

### RefreshIndicator

NestedScrollView에서 RefreshIndicator를 바로 사용할 수 없는 것 같다. (에러 발생)  

```dart
RefreshIndicator.adaptive(
  // TODO 알아보기             
  notificationPredicate: (notification) {
    if (notification is OverscrollNotification || Platform.isIOS) {
      return notification.depth == 2;
    }
    return notification.depth == 0;
  },
  onRefresh: () async {
    //임의의 새로고침 지연시간
    await Future.delayed(500.ms, () => {});
  },
  color: Colors.grey,
  child: NestedScrollView(...)
```
[RefreshIndicator.adaptive](https://api.flutter.dev/flutter/material/RefreshIndicator/RefreshIndicator.adaptive.html) 활용