# The Wayland Way of Doing Events

wlroots uses events from libwayland-server; [wl_signal](https://wayland.freedesktop.org/docs/html/apc.html#Server-structwl__signal) and [wl_listener](https://wayland.freedesktop.org/docs/html/apc.html#Server-structwl__listener).

wlroots has many objects that have an `events` struct containing a number of `wl_signal` objects. For example (from [wlr/types/wlr_output.h](https://gitlab.freedesktop.org/wlroots/wlroots/-/blob/master/include/wlr/types/wlr_output.h)

```cpp
struct wlr_output {
  ...
	struct {
		// Request to render a frame
		struct wl_signal frame;
		// Emitted when software cursors or backend-specific logic damage the
		// output
		struct wl_signal damage; // struct wlr_output_event_damage
		// Emitted when a new frame needs to be committed (because of
		// backend-specific logic)
		struct wl_signal needs_frame;
		// Emitted right before commit
		struct wl_signal precommit; // struct wlr_output_event_precommit
		// Emitted right after commit
		struct wl_signal commit; // struct wlr_output_event_commit
		// Emitted right after a commit has been presented to the user for
		// enabled outputs
		struct wl_signal present; // struct wlr_output_event_present
		// Emitted after a client bound the wl_output global
		struct wl_signal bind; // struct wlr_output_event_bind
		struct wl_signal description;
		struct wl_signal request_state; // struct wlr_output_event_request_state
		struct wl_signal destroy;
	} events;
  ...
};
```

One can get notified that a given signal was emitted by initializing a `wl_listener` object
with a free function, that in turn is linked to one those signal objects.

Typically this would work as follows:

```cpp
// The callback function. This must be a free function.
static void my_callback(struct wl_listener* listener, void* data)
{
  struct wlr_output_event_commit* event_commit = static_cast<struct wlr_output_event_commit*>(data);
  SomeType* event_client = wl_container_of(listener, event_client, commit);
  // Handle the signal here...
}

// We will need a wl_listener object for this callback / signal combination.
class SomeType {
  ...
  struct wl_listener my_listener;
  ...
};

// The listener must be initialized with a function pointer to the free function.
my_listener.notify = my_callback;

// Assuming `output` points to the `wlr_output` object, add the listener to the `event_commit` signal.
wl_signal_add(&output->events.event_commit, &my_listener);
```

This has two serious problems with this:
1. The free function doesn't enforce the type of the `data`; in fact - it is very hard to discover what that type is, apart from the comment added to the signal. Not all signals have a comment added, and sometimes the comment is [wrong](https://gitlab.freedesktop.org/wlroots/wlroots/-/commit/ba7ac3efe52743fce261543eb34cf5d5dfed1661).
3. It is near impossible to find out what object this signal belongs to: we are in a free function,
so all we really have is `listener` that supposedly points to a member of `SomeType`. Typically `wl_container_of` won't compile because it uses `offsetof()` on `event_client` which is not allowed unless that type is basically a POD, which won't be the case in a real C++ application.

There is no type checking whatsoever, and it would be easy to link the wrong callback function to the wrong signal, or cast the `data` to the wrong type etc.

WayArc therefore defines a C++ API for these events, to address all these issues.

# The WayArc Events API

