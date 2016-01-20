* `RE` - Runtime Error
* `BE` - Build Error

                                     | iOS 9.0 | iOS 9.1 | iOS 8.4 | Android (API 19) | OSX (libcxx) | 
-------------------------------------|---------|---------|---------|------------------|--------------|
ogles_gpgpu_test                     |    x    |    x    |    x    |         x        |    **ok**    |
OGLESGPGPUVideoCam                   | **ok**  | **ok**  | **ok**  |         x        |       x      |
declarative-camera                   | **ok**  | **ok**  | **ok**  | **ok**           |    [BE][1]   |
qmlvideofilter                       |  ???    | **ok**  | ???     | **ok**           |    [RE][2]   |

[1]: https://github.com/headupinclouds/gatherer/issues/55
[2]: https://github.com/headupinclouds/gatherer/issues/99