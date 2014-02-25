Using `GYP_DEFINES='component=static_library use_aura=1 use_ozone=1'` the following targets work:
* `chrome`
* `content_shell`
* `chrome_app_list_unittests`
* `views_examples_with_content_exe`

do *not* work:
* `gpu_unittests` (linking issues, https://github.com/01org/ozone-wayland/issues/204)
* `views_unittests` (linking issues, https://github.com/01org/ozone-wayland/issues/204)