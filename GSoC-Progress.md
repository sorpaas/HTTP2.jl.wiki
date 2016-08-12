This is a page for recording progress for GSoC, of which this repo is a part. Progress is updated every Saturday.

## Week #0

_May 15, 2016 to May 21, 2016_

A HPACK spec implementation is finished. Codes can be seen at https://github.com/sorpaas/HPACK.jl

## Week #1

_May 22, 2016 to May 28, 2016_

HTTP/2 Frame encoder and decoder is finished. Codes can be seen at https://github.com/sorpaas/HTTP2.jl. A little bit behind the schedule for implementing stream and connection handlers.

## Week #2

_May 29, 2016 to June 4, 2016_

The stream and connection management according to the specification is finished. To make things simple from the beginning, instead of modifying `Requests.jl` and `HTTPServer.jl`, the functionality is directly added to this library. Now `HTTP2.jl` can serve simple HTTP2 requests and responses. See README and the `test` sub-directory for usage examples.

Travis testing is removed for `HTTP2.jl`, and a Hydra testing framework is planned, because the testing requires various libraries (like `nghttp2`) that is not available easily on Travis.

## Week #3

_June 5, 2016 to June 11, 2016_

Sick. :(

## Week #4

_June 12, 2016 to June 18, 2016_

* A new design of the session interface is exposed. Now the library handles processing in several @async tasks. This significantly simplify working with this library. After creating the connection, one only need to use two methods `put_act!` and `take_evt!` (note that those two functions are blocking, so you may need to do it in another @async task) to put actions to perform and to take events from the connection (for sending and receiving headers, data, and push promises). This also allows sending multiple headers, as well as processing while partially sending the body.
* A proper handling function for stream states. It now resides in a big clean maintainable function in `Session/states.jl`.
* Decoupled `TCPSocket` with other parts of the code. A simple modification would allow the library to handle byte streams from other than IO buffer, thanks to the new session interface and Julia channels.
* A forked WIP [HttpServer.jl](https://github.com/sorpaas/HttpServer.jl/blob/master/src/HttpServer.jl#L274). The handler can handle a single response `Response` or a tuple of the main response and push promises `Tuple{Response, Vector{Tuple{Request, Response}]}`. I realized that I don't actually need to modify Mux.jl (at least for now) to make it handle push promises.

## Week #5

_June 19, 2016 to June 25, 2016_

JuliaCon 2016 :)

## Week #6

_June 26, 2016 to July 2, 2016_

* A push promise URL extracting library for HTML files [PromiseExtractor.jl](https://github.com/sorpaas/PromiseExtractor.jl)

## Week #7

_July 3, 2016 to July 9, 2016_

Exam week, unfortunately. :(

## Week #8

_July 10, 2016 to July 16, 2016_

* Tried to create a FFI for [Rustls](https://github.com/ctz/rustls), but failed.
* Start to work on proper testing using [the official test suite](https://github.com/http2/http2-test).

## Week #9

_July 17, 2016 to July 23, 2016_

Those are marked finished:

* [Requests.jl](https://github.com/sorpaas/Requests.jl): HTTP/2 support with HTTP/1.1 upgrade protocol.
* [HttpServer.jl](https://github.com/sorpaas/HttpServer.jl): Re-integrated HTTP/2 support to keep the original structure.
* [HPack.jl](https://github.com/sorpaas/HPack.jl): HttpCommon integration and bug fixes.
* [HTTP2.jl](https://github.com/sorpaas/HTTP2.jl): HttpCommon integration, and remove http2-test (see below for details).

I'll create pull requests to Requests.jl and HttpServer.jl after finish tests for HTTP2.jl. Also there are some potential roadblocks:

* Tests for HTTP2.jl: I figured out that http2-test only test edge cases, and integration with a Node project is not easy to get right. So I'll probably need to recreate all tests in Julia. This will be the main focus for next week.
* TLS-ALPN: For proper HTTPS support, the TLS-ALPN extension is needed. However, the current TLS libraries in Julia (both GnuTLS.jl and MbedTLS.jl) lack TLS-ALPN interfaces. It seems that MbedTLS also lacks documentations and examples for its ALPN implementation. I'll try to get this done around next week or the week after.

## Week #10, #11

_July 24, 2016 to August 7, 2016_

* ALPN support [pull request](https://github.com/JuliaWeb/MbedTLS.jl/pull/57).
* Requests.jl [pull request](https://github.com/JuliaWeb/Requests.jl/pull/133).
* HttpServer.jl [pull request](https://github.com/JuliaWeb/HttpServer.jl/pull/99).
* More testing for HPack.jl and HTTP2.jl.

## Week #12

_August 8, 2016 to August 13, 2016_

* Documentation and README fixing.
* Remove WIP for pull requests.