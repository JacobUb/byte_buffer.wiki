A ByteBuffer's byte order defaults to the system's byte order.
It can be retrieved with the `order` method and changed with the `order=` method.

```crystal
bb = ByteBuffer.new(1)
bb.order # => IO::ByteFormat::LittleEndian
bb.order = IO::ByteFormat::BigEndian
```
Available values:
```
IO::ByteFormat::BigEndian
IO::ByteFormat::LittleEndian
IO::ByteFormat::NetworkEndian
IO::ByteFormat::SystemEndian
```