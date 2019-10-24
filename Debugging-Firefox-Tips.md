_Some helpful tips when debugging Firefox_

# Debug-output

Firefox has lots of debugging output, but it does not show per default.

Some more output is shown, if you compile with `--enable-debug`, but still only very little.


Additionall loggers can be activated by starting Firefox with `-MOZ_LOG <YourDebugger:LEVEL>`

If you have a rough idea of where in the codebase you want more output, go looking for `LOG`, or `MOZ_LOG`, or `MSE_DEBUG` or similar macros in the code.

Search the macro-definition. It should be a `LazyLogModule` object associated with it. This one has a name associated with it (a string-value). That is the name to use for `-MOZ_LOG`.

## Example:

```
static mozilla::LazyLogModule sFormatDecoderLog("MediaFormatReader");
mozilla::LazyLogModule gMediaDemuxerLog("MediaDemuxer");

#define LOG(arg, ...)                                                  \
  DDMOZ_LOG(sFormatDecoderLog, mozilla::LogLevel::Debug, "::%s: " arg, \
            __func__, ##__VA_ARGS__)
#define LOGV(arg, ...)                                                   \
  DDMOZ_LOG(sFormatDecoderLog, mozilla::LogLevel::Verbose, "::%s: " arg, \
            __func__, ##__VA_ARGS__)
```

So, if you want to see the output of "LOG()"-statements, you have to start firefox with `./mach run -MOZ_LOG MediaFormatReader:5`, to see "LOGV()"-output, you need to run `./mach run -MOZ_LOG MediaDemuxer:3`

Or both with `./mach run -MOZ_LOG MediaFormatReader:5,MediaDemuxer:3`
