# Trouble Shooting

## NestedScrollView 관련
```
Build scheduled during frame.
While the widget tree was being built, laid out, and painted, a new frame was scheduled to rebuild the widget tree.
This might be because setState() was called from a layout or paint callback.
```
NestedScrollView에서 반복해서 스크롤 up or down을 하면 위와 같은 에러메시지가 나오게 됨

link: https://github.com/flutter/flutter/issues/104798