## Passthroughs and Entities

***--> You cannot use Orch's `passthrough` directive if you also extract the request into a custom class via `entity(as[...])` in the same route! <--***

* Required reading: [Akka Implications of the streaming nature of Request/Response Entities](https://doc.akka.io/docs/akka-http/10.2/implications-of-streaming-http-entity.html?language=scala)(you can gloss over the  section on client-side handling)
* Required reading: [Akka HTTP Model](https://doc.akka.io/docs/akka-http/10.2/common/http-model.html#httpentity) (specifically the difference between `HttpEntity.Strict` and `HttpEntity.Default`)

Now that you've read through the above Akka docs, here's why the `entity` and `passthrough` directives are incompatible ...

The two entity types we are concerned with for the majority of our APIs are `Strict` and `Default`. The others - `Chunked`, `CloseDelimited`,  `IndefiniteLength` - concern very large request streams, such as file uploads. `Strict` and `Default` are used for requests with a defined size, i.e. that contain a `Content-Length` request header. The overwhelming majority of our APIs handle defined-size requests; that is, the caller has fully calculated its payload before making a request to Orch.

When receiving an incoming request payload, Akka will create its `RequestEntity` as `Strict` if and only if the full entity is "already available in memory"; else it will create a `Default` entity backed by an akka stream of bytes. The same user request, if repeated, can and will be interpreted as `Strict` or `Default` seemingly unpredictably. This is especially true for "large" requests, where the definition of "large" is "bordering on the size of akka's currently free buffers". In practice, these buffers grow and shrink based on other concurrent requests and akka internals. **You should never assume you will be working with either a `Strict` or a `Default` entity.**

`Strict` entities, because they reside as a materialized class fully in memory, can be read by code multiple times. `Default` entities, because they are a stream, can only be read once. If you attempt to read it more than once, you will get the dreaded [Substream Source cannot be materialized more than once](https://www.google.com/search?q=%22Substream+Source+cannot+be+materialized+more+than+once%22&oq=%22Substream+Source+cannot+be+materialized+more+than+once%22) error.

Both the `entity` and the `passthrough` directive require the ability to read the `RequestEntity`. Thus, you will get an error if you use both directives against a `Default` entity ... and you have no guarantee that your entity will be `Strict` or `Default`.



