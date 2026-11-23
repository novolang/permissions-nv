# permissions-nv

Ask the person for a permission of the phone by name and read the answer.

A phone gives a program a permission when the person allows it, and tells the program little about what the person said.  The system answers a
request for a permission nobody asked for and a request for one that was refused in the same way, and it never says that it will not ask again.
This package reads the state from three facts: whether the permission is granted, whether the app has asked before (a line in a file of the app's
own directory) and whether the system would show its own explanation before asking again.

| State | Meaning |
| --- | --- |
| `Granted` | the app may use it |
| `Undetermined` | the app has not asked |
| `Denied` | the person refused and the system will ask again; explain first (`should_explain`) |
| `DeniedForever` | the person refused for good; the system answers a request with no dialog, and only `open_settings` leads to the permission |
| `Unknown` | the name is not one the platform knows, or the call failed |

## Use

A program lists the permission in `[mobile] permissions` of its `novo.toml` (the build refuses an app that lacks one a package needs), then asks:

```novo norun:fragment
use permissions
use android

fn main() [io, fs, ffi, time, mutate]
    let b = android.backend()
    match permissions.request(b, permissions.asked_path(), "bluetooth", 60000)
        Granted       => println("go")
        Denied        => println("explain, then ask again")
        DeniedForever => permissions.open_settings(b)
        _             => ()
```

A name is a neutral name (`bluetooth`, `camera`, `microphone`, `location`, `notifications`, `internet`, `vibrate`, `wake_lock`) or a full Android
permission.  What a neutral name stands for is the platform's and the phone's: `bluetooth` is Nearby devices from Android 12 and the location
permission below it; `notifications` is nothing below Android 13.

`request` returns when the dialog has closed.  A `NativeActivity` has no callback for the answer, so the backend says whether the dialog is still
on the screen (the activity pauses while it is) and the request polls it every 50 milliseconds, up to the limit it is given.

## The backend

`Backend` is a trait of five calls (`granted`, `rationale`, `request`, `pending`, `settings`).  `android.backend()` implements it over the runtime
of an app built with `novo mobile build`, which links the JNI unit when the program names its functions.  A test implements it with a script, as
`tests/permissions_tests.nv` does.  Another platform writes another implementation; nothing above the trait names Android.

## Modules

| Module | Contents |
| --- | --- |
| `permissions` | `State`, `Backend`, `derive`, `state`, `request`, `should_explain`, `open_settings`, the file of asked names |
| `android` | `backend()`, the runtime's functions as `@ffi` declarations; built for a phone only |

## Install and test

```
novo pkg add permissions-nv
novo test tests/permissions_tests.nv
bash tests/coverage.sh                  # the lines of src/ the suite reaches
```
