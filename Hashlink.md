You can use Hashlink (HLC) backend as hxcpp alternative for native targets in `Kha/make`:
* `windows-hl`
* `linux-hl`
* `osx-hl`
* `android-hl`
* `ios-hl`

Hashlink can generate more readable code with 2x - 3x faster compilation times (without compilation cache), but also can be little slower in some parts (like GC) and less stable as backend.