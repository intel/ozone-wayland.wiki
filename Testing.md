Using `GYP_DEFINES='component=static_library use_aura=1 use_ozone=1'` the following targets work:
* `chrome`
* `chrome_app_list_unittests`
* `content_shell`
* `views_examples_with_content_exe`

do *not* work:
* `gpu_unittests` (linking issues, https://github.com/01org/ozone-wayland/issues/204)
* `interactive_ui_tests` (need to port [GlobalCommandsApiTest](https://code.google.com/p/chromium/codesearch#chromium/src/chrome/browser/extensions/extension_commands_global_registry_apitest.cc&q=SendNativeKeyEventToXDisplay&sq=package:chromium&l=36) to Ozone)
* `views_examples_exe` (linking issues, https://github.com/01org/ozone-wayland/issues/204)
* `views_unittests` (linking issues, https://github.com/01org/ozone-wayland/issues/204)