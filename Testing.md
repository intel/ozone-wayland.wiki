**GYP_DEFINES**:
<pre>
Static Build: 'component=static_library use_aura=1 use_ozone=1'
Shared Build: 'component=shared_library use_aura=1 use_ozone=1'
Embedded Build: 'component=static_library embedded=1'
Shared Embedded Build: 'component=shared_library embedded=1'
</pre>

<table>
  <tr>
    <td><b>Target</b></td>
    <td><b>Static Build</b></td>
    <td><b>Shared Build</b></td>
    <td><b>Embedded Build</b></td>
    <td><b>Shared Embedded Build</b></td>
  </tr>
  <tr>
    <td>aura_unittests</td>
    <td>Compiles and Links. All tests pass.</td>
    <td>Need to check.</td>
    <td>
      Compiles and Links.
      <a href="https://github.com/01org/ozone-wayland/issues/212#issuecomment-36453679">
      <div style="height:100%;width:100%">
        All tests crash.
      </div>
      </a>
    </td>
    <td>
      Compiles and Links.
      <a href="https://github.com/01org/ozone-wayland/issues/212#issuecomment-36453679">
      <div style="height:100%;width:100%">
        All tests crash.
      </div>
      </a>
    </td>
  </tr>
  <tr>
    <td>base_unittests</td>
    <td>Compiles and Links. Some test fails</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>cacheinvalidation_unittests </td>
    <td>Compiles and Links. All tests pass.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>cc_unittests </td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>chrome</td>
    <td>Compiles and Links</td>
    <td>Compiles. Doesn't Link</td>
    <td>Not supported</td>
    <td>Not supported</td>
  </tr>
  <tr>
    <td>compositor_unittests</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>components_unittests</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Need to check.</td>
    <td>Compiles, Links.
      <a href="https://github.com/01org/ozone-wayland/issues/212#issuecomment-36453679">
        <div style="height:100%;width:100%">
          19 tests crash.
        </div>
      </a>
    </td>
    <td>Compiles, Links.
      <a href="https://github.com/01org/ozone-wayland/issues/212#issuecomment-36453679">
        <div style="height:100%;width:100%">
          19 tests crash.
        </div>
      </a>
    </td>
  </tr>
  <tr>
    <td>content_browsertests</td>
    <td>Compiles and Links. Tests fail.</td>
    <td>Need to check.</td>
    <td>Compiles, Links.
      <a href="https://github.com/01org/ozone-wayland/issues/212#issuecomment-36596904">
        <div style="height:100%;width:100%">
          388 tests fail.
        </div>
      </a>
    </td>
    <td>Compiles, Links.
      <a href="https://github.com/01org/ozone-wayland/issues/212#issuecomment-36596904">
        <div style="height:100%;width:100%">
          388 tests fail.
        </div>
      </a>
    </td>
  </tr>
  <tr>
    <td>content_unittests</td>
    <td>Compiles and Links. Tests fail.</td>
    <td>Need to check.</td>
    <td>Compiles, Links.
      <a href="https://github.com/01org/ozone-wayland/issues/212#issuecomment-36453679">
        <div style="height:100%;width:100%">
          205 tests crash.
        </div>
      </a>
    </td>
    <td>Compiles, Links.
      <a href="https://github.com/01org/ozone-wayland/issues/212#issuecomment-36453679">
        <div style="height:100%;width:100%">
          205 tests crash.
        </div>
      </a>
    </td>
  </tr>
  <tr>
    <td>content_shell</td>
    <td>Compiles and Links</td>
    <td>Compiles and Links</td>
    <td>Compiles and Links</td>
    <td>Compiles and Links</td>
  </tr>
  <tr>
    <td>crypto_unittests</td>
    <td>Compiles and Links. All tests pass..</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>device_unittests</td>
    <td>Compiles and Links. All tests pass.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>events_unittests</td>
    <td>Compiles and Links. All tests pass.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>views_examples_with_content_exe</td>
    <td>Compiles and Links. Drop Down Menu doesn't work.</td>
    <td>Need to check.</td>
    <td>Not supported.</td>
    <td>Not supported.</td>
  </tr>
  <tr>
    <td>gpu_unittests</td>
    <td>
      Compiles.
      <a href="https://github.com/01org/ozone-wayland/issues/204">
      <div style="height:100%;width:100%">
        Doesn't link
      </div>
      </a>
    </td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>interactive_ui_tests</td>
    <td>
      <a href="https://code.google.com/p/chromium/codesearch#chromium/src/chrome/browser/extensions/extension_commands_global_registry_apitest.cc&q=SendNativeKeyEventToXDisplay&sq=package:chromium&l=36">
      <div style="height:100%;width:100%">
        Need to port GlobalCommandsApiTest to Ozone
      </div>
      </a>
    </td>
    <td>Need to check.</td>
    <td>Not supported.</td>
    <td>Not supported.</td>
  </tr>
  <tr>
    <td>ipc_tests</td>
    <td>Compiles and Links. All tests pass.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>media_unittests</td>
    <td>Compiles and Links. All tests pass.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>net_unittests</td>
    <td>Need to check.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>ppapi_unittests</td>
    <td>Need to check.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>sandbox_linux_unittests</td>
    <td>Need to check.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>sql_unittests</td>
    <td>Need to check.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>sync_unit_tests</td>
    <td>Need to check.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>ui_unittests</td>
    <td>Need to check.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>url_unittests</td>
    <td>Need to check.</td>
    <td>Need to check.</td>
    <td>Compiles, Links and all tests pass.</td>
    <td>Compiles, Links and all tests pass.</td>
  </tr>
  <tr>
    <td>views_examples_exe</td>
    <td>
      Compiles.
      <a href="https://github.com/01org/ozone-wayland/issues/204">
      <div style="height:100%;width:100%">
        Doesn't link
      </div>
      </a>
    </td>
    <td>Need to check.</td>
    <td>Not supported.</td>
    <td>Not supported.</td>
  </tr>
  <tr>
    <td>views_unittests</td>
    <td>
      Compiles.
      <a href="https://github.com/01org/ozone-wayland/issues/204">
      <div style="height:100%;width:100%">
        Doesn't link
      </div>
      </a>
    </td>
    <td>Need to check.</td>
    <td>Not supported.</td>
    <td>Not supported.</td>
  </tr>
</table>