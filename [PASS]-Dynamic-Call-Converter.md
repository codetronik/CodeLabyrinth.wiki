Convert function calls to dynamic calls.

```
// Original
printf("1");

// Replace
void *handle = dlopen(NULL, RTLD_NOW | | RTLD_GLOBAL);
void *func = dlsym(handle, "printf");
func("1");
```
Repeated calls from dlopen and dlsym have a significant impact on performance.<br>
I recommend using only a few api.