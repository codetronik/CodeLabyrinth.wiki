Convert function calls to dynamic calls.

```
// Original
printf("1");

// Replace
void *handle = dlopen(NULL, RTLD_NOW | | RTLD_GLOBAL);
void *func = dlsym(handle, "printf");
func("1");
```
dlopen and dlsym calls significantly slow down the program.<br>
I recommend using only a few api.