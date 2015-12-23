* `RE` - Runtime Error
* `BE` - Build Error

                                     | iOS 9.0 | iOS 9.1 | iOS 8.4 | Android (API 19) | OSX (libcxx) | 
-------------------------------------|---------|---------|---------|------------------|--------------|
camera_test                          | [RE][1] | [RE][1] | [RE][1] |      [RE][1]     |    **ok**    |
preview                              |    x    |    x    |    x    |         x        |    **ok**    |
ogles_gpgpu_test                     |    x    |    x    |    x    |         x        |    **ok**    |
qt-camera                            | **ok**  |  **ok** | **ok**  |      [RE][4]     |    **ok**    |
preview-qt                           | [RE][3] | [RE][3] | [RE][3] | **ok** (*synth*) |    **ok**    |
opencv-qt-video                      |    x    |    x    |    x    |         x        |    **ok**    |
OGLESGPGPUVideoCam                   | **ok**  | **ok**  | **ok**  |         x        |       x      |
declarative-camera                   | **ok**  | **ok**  | **ok**  | **ok**           |    [RE][5]   |
qmlvideofilter (USE_OGLES_GPGPU=ON)  |  ???    |         | ???     |                  |     ???      |
qmlvideofilter (USE_OGLES_GPGPU=OFF) |  ???    | [RE][6] | ???     |                  |     ???      |

[1]: https://github.com/headupinclouds/gatherer/issues/47
[2]: https://github.com/headupinclouds/gatherer/issues/48
[3]: https://github.com/headupinclouds/gatherer/issues/49
[4]: https://github.com/headupinclouds/gatherer/issues/50
[5]: https://github.com/headupinclouds/gatherer/issues/55
[6]: https://github.com/headupinclouds/gatherer/issues/93