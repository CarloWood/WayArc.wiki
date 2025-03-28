# Debug support

WayArc uses [cwds](https://github.com/CarloWood/cwds), a git submodule providing application-side
[libcwd](https://github.com/CarloWood/libcwd) support code.

WayArc uses many so-called `aicxx` git submodules, of which there are a great number: e.g. [utils](https://github.com/CarloWood/ai-utils), [threadsafe](https://github.com/CarloWood/threadsafe), [events](https://github.com/CarloWood/events), [evio](https://github.com/CarloWood/evio), [threadpool](https://github.com/CarloWood/threadpool), [ai-statefultask](https://github.com/CarloWood/ai-statefultask) and many more, each of which use [cwds](https://github.com/CarloWood/cwds) for debug output. Therefore, so will WayArc as a whole.

This debugging library comes with a few peculiarities;

* A runtime configuration file is required for libcwd, conventionally named `.libcwdrc` but you can change that by setting the environment variable [LIBCWD_RCFILE_NAME](https://carlowood.github.io/libcwd/reference-manual/group__chapter__environment.html). That file specifies among other things which debug channels are turned on and should be placed in your home directory:

    ```bash
    silent = on
    channels_default = off

    channels_on = warning,notice

    gdb = /usr/bin/gdb -x $REPOBASE/.gdbinit $GDBCOMMANDFILE
    xterm = konsole --name "attach_gdb" --hide-menubar --nofork --workdir "$PWD" --geometry 165x24-0-0 -e %s
    ```

    This example assumes you set an environment variable `REPOBASE` (pointing to the root of your current project) that contains a `.gdbinit` file to use when running the current project.
    Also WayArc has such an [`.gdbinit`](https://github.com/CarloWood/WayArc/blob/master/.gdbinit) as part of its repository.

    However, this rc file would be used by every project that uses libcwd. One way to get around this is to have a `.libcwdrc` file in the current directory from which the application is started. If such a file exists it is used instead of the one in your home directory.

    The downside of that approach is that if you have many projects, then you end up specifying `gdb` and `xterm` in every such rc file. Therefore you might want to use the one above in your home directory and then set a project-specific environment variable `LIBCWD_RCFILE_OVERRIDE_NAME` to point at an rc file that will be read *after* the former, which then can be used to just specify the debug channels that you want to see.
For example, here is what I use:

    ```bash
    $ cat $LIBCWD_RCFILE_OVERRIDE_NAME
    # This is an override file; just define the debug channels that we need.

    # libcwd default debug channels.
    channels_on = warning,notice,debug
    channels_off = bfd,demangler,malloc,system

    # utils
    channels_on = delayloop,tracker
    channels_off = semaphore

    # evio
    channels_on = tls,decoder,xmlrpc

    # threadpool
    channels_on = threadpool, timer
    channels_off = threadpoolloop, timers

    # statefultask
    channels_on = statefultask,stinternal,broker
    channels_off = action

    # dbus-task
    channels_on = dbus

    # WayArc debug channels.
    channels_on = wlroots
    channels_off = events
    ```

* Every source file must begin with `#include "sys.h"` at the very top. The project must provided [this header](https://github.com/CarloWood/WayArc/blob/master/sys.h) in the root of the project and must, in turn, `#include "cwds/sys.h"`.
Originally this header was intended to work around OS bugs: make sure that problems with certain system headers could be worked around; but in general it is just a nice thing to have: the guarantee that *every* source file begins with including the same header. Perhaps we'll use it to include pre-compiled headers one day, for example.

* Every source file that uses one of the debug macros defined by either [libcwd](https://carlowood.github.io/libcwd/reference-manual/index.html) or [cwds](https://github.com/CarloWood/cwds/blob/master/debug.h#L92) must of course include a header. This header must always be called `debug.h` and must be included regardless of whether we're in debug mode or not. If not in debug mode, it [defines the debug macros to be empty](https://github.com/CarloWood/cwds/blob/master/debug.h#L38), or empty statements, or in some cases replaces them with code independent of libcwd (for example [`DoutFatal`](https://carlowood.github.io/libcwd/reference-manual/group__group__fatal__output.html) is replaced such that it writes to `std::cerr` and then calls `std::exit(EXIT_FAILURE)`, as opposed to the specified 'fatal' debug channel and then core dump). Also this header, [debug.h](https://github.com/CarloWood/WayArc/blob/master/debug.h), is provided in the root of the project and in turn builds on including `"cwds/debug.h"` that does most of the work for us.

* All `cwds` code is put in its own namespace. By default this is `debug`, but can, and is, overridden in the case of WayArc by having `set(NamespaceDebug debug_cwds)` in the [CMakeLists.txt](https://github.com/CarloWood/WayArc/blob/master/CMakeLists.txt) in the root of the project. Nevertheless (despite that it is fixed at `debug_cwds`) one is supposed to use the macro `NAMESPACE_DEBUG` instead of `debug_cwds`. This macro is defined in [config.h](https://github.com/CarloWood/cwds/blob/master/config.h.in), or rather in the config.h that will be generated in the `build` directory and it included from [cwds/debug.h](https://github.com/CarloWood/cwds/blob/master/debug.h#L88).

* The debugging code, `libcwd`, `cwds` and debug code specific to WayArc needs to be initialized. This is done by calling `Debug(debug::init());` at the very top of `main`. `Debug` is a libcwd macro that evaluates to nothing unless debug code is compiled in (for example by choosing `-DCMAKE_BUILD_TYPE=Debug` during configuration with `cmake`). The namespace `debug` here is specific to WayArc, and thus so it the `init()` function, which is defined in the file [logging.cxx](https://github.com/CarloWood/WayArc/blob/master/src/logging.cxx). This function takes care of initialization of cwds by calling `Debug(NAMESPACE_DEBUG::init());` as well as initializing the debug code of [wlroots](https://github.com/CarloWood/wlroots) by calling `wlr_log_init(WLR_DEBUG, &log_libcwd);`. By passing `&log_libcwd` all debug output written by wlroots is written to the libcwd debug channel `dc::wlroots`.

## Adding more debug channels

In order to declare a new debug channel, for example `wayarc`, one must add the following to some header:

```cpp
#include "debug.h"

#if defined(CWDEBUG) && !defined(DOXYGEN)
NAMESPACE_DEBUG_CHANNELS_START
extern channel_ct wayarc;
NAMESPACE_DEBUG_CHANNELS_END
#endif
```

as well as define it in some `.cxx` file as follows

```cpp
#ifdef CWDEBUG
NAMESPACE_DEBUG_CHANNELS_START
channel_ct wayarc("WAYARC");
NAMESPACE_DEBUG_CHANNELS_END
#endif
```

## Writing debug output

Debug output is written using `Dout` as usual.
For example,

```cpp
Dout(dc::notice, "foo = " << foo);
```

where the first argument is the debug channel (that can be turned on or off) and everything after it is passed to an `ostream`.
The above is equivalent with something similar to `std::cout << "NOTICE: " << "foo = " << foo << '\n'`: the whole thing is just appended to some `<<` that writes to a `std::ostream`. For debug output to work correctly, it must be possible to write every single object to an ostream, where it is serialized in a way to give the developer the maximum amount of information about the state of the object, all on a single line (you should not output any newlines).

If debug output is added to a function to show that it is being entered, one should use `DoutEntering` and simply print the name of the function, all arguments and the current `this` pointer, if any, between square brackets.
For example,

```cpp
vk::Result wait_for_fences(vk::ArrayProxy<vk::Fence const> const& fences, vk::Bool32 wait_all, uint64_t timeout) const
{
  DoutEntering(dc::vkframe, "LogicalDevice::wait_for_fences(" << fences << ", " << wait_all << ", " << timeout << ") [" << this << "]");
```

If one is inside a template, the template argument(s) can be converted to a string using `type_info_of<T>().demangled_name()`.
For example,

```cpp
template<typename EVENT_TYPE>
void Listener<EVENT_TYPE>::init(wl_signal* signal_ptr)
{
  DoutEntering(dc::events, "Listener<" << type_info_of<EVENT_TYPE>().demangled_name() << ">::init(" << (void*)signal_ptr << ") [" << this << "]");
```

Also [variadic templates](https://en.wikipedia.org/wiki/Variadic_template) can have their types and arguments printed, using the `cwds` provided `join` and `join_more` using [fold-expressions](https://en.cppreference.com/w/cpp/language/fold).
For example,

```cpp
template<typename... Args>
void InputDevice::set_protocol_decoder(Sink& decoder, Args... input_create_buffer_arguments)
{
#ifdef CWDEBUG
  LibcwDoutScopeBegin(LIBCWD_DEBUGCHANNELS, ::libcwd::libcw_do, dc::evio)
  LibcwDoutStream << "Entering InputDevice::set_protocol_decoder<";
  LibcwDoutStream << join(", ", libcwd::type_info_of<Args>().demangled_name()...) << ">(" <<
    (void*)&decoder << join_more(", ", input_create_buffer_arguments...) << ") [" << this << ']';
  LibcwDoutScopeEnd;
  NAMESPACE_DEBUG::Indent __cwds_debug_indent(DEBUGCHANNELS::dc::evio.is_on() ? 2 : 0);
#endif
```

Where `DoutEntering` was split up by its four parts `LibcwDoutScopeBegin`, writing to `LibcwDoutStream`, `LibcwDoutScopeEnd` and incrementing the indendation using `NAMESPACE_DEBUG::Indent` (also provided by `cwds`). Not that this split-up is needed here, but sometimes you need access to the underlying `ostream` and then this is the way to do that.

