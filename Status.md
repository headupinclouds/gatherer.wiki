* `RE` - Runtime Error
* `BE` - Build Error

                        | iOS 9.0 | iOS 9.1 | iOS 8.4 | Android (API 19) | OSX (libcxx) | 
------------------------|---------|---------|---------|------------------|--------------|
camera_test             | [RE][1] |    ?    |    ?    |      [RE][1]     |       ?      |
preview                 |    x    |    x    |    x    |         x        |       ?      |
ogles_gpgpu_test        |    x    |    x    |    x    |         x        |       ?      |
qt-camera               | [RE][2] |    ?    |    ?    |      [RE][4]     |       ?      |
preview-qt              | [RE][3] |    ?    |    ?    | **ok** (*synth*) |       ?      |
opencv-qt-video         |    x    |    x    |    x    |         x        |       ?      |
OGLESGPGPUVideoCam      | **ok**  |    ?    |    ?    |         x        |       x      |

[1]: https://github.com/headupinclouds/gatherer/issues/47
[2]: https://github.com/headupinclouds/gatherer/issues/48
[3]: https://github.com/headupinclouds/gatherer/issues/49
[4]: https://github.com/headupinclouds/gatherer/issues/50