# Erlang tips

In no particular order (yet).

## Cowboy doesn't start

For example, see:

* Working: https://github.com/itchychips/erlang-tips/tree/main/examples/cowboy_spike
* Broken: https://github.com/itchychips/erlang-tips/tree/main/examples/cowboy_spike_broken
* Diff: https://github.com/itchychips/erlang-tips/tree/main/examples/cowboy_spike.diff

Can't start something large like cowboy?  Let's say this is your start method, as you probably got from its User's Guide:

    start(_StartType, _StartArgs) ->
        Dispatch = cowboy_router:compile([
            {'_', [{"/", hello_handler, []}]}
        ]),
        {ok, _} = cowboy:start_clear(http,
            [{port, 8081}],
            #{env => #{dispatch => Dispatch}}
        ),
        cowboy_spike_sup:start_link().

Change it to this:

    start(_StartType, _StartArgs) ->
        application:ensure_all_started(cowboy), % ADD THIS
        Dispatch = cowboy_router:compile([
            {'_', [{"/", hello_handler, []}]}
        ]),
        {ok, _} = cowboy:start_clear(http,
            [{port, 8081}],
            #{env => #{dispatch => Dispatch}}
        ),
        cowboy_spike_sup:start_link().

Start (e.g. `rebar3 shell`) and navigate to the endpoint (http://localhost:8081).

## Learn how gen_server works

Just do it.  It's the crux of how pretty much everything in the erlang ecosystem will act when you're serving any sort of request.  You can be forgiven for ignoring gen_statem and gen_event until you really need it, but gen_server is a must.

See https://github.com/itchychips/erlang-tips/tree/main/examples/stack_server if you want a half-baked example of the behavior of the server.