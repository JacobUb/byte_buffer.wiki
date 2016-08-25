These methods write a type at the given index but don't increment the buffer's position and are not affected by its limit. They raise `IndexError` if the index is out of bounds or if there's not enough space between index and capacity to write a type of that size.
```crystal
bb = ByteBuffer.new(12)
bb.write 8, 4.56
bb.write 0, 1.23
bb.write 16, 7.89
bb.write 17, 0.12 # Index out of bounds (IndexError)
bb.each(Float64).to_a # [1.23, 4.56, 7.89]
```

|method|description|
| :------------- |:-------------|
|`write(index : Int, value : Int8)`|Writes an `Int8` at `index`
|`write(index : Int, value : UInt8)`|Writes a `UInt8` at `index`
|`write(index : Int, value : Int16)`|Writes an `Int16` at `index`
|`write(index : Int, value : UInt16)`|Writes a `UInt16` at `index`
|`write(index : Int, value : Int32)`|Writes an `Int32` at `index`
|`write(index : Int, value : UInt32)`|Writes a `UInt32` at `index`
|`write(index : Int, value : Int64)`|Writes an `Int64` at `index`
|`write(index : Int, value : UInt64)`|Writes a `UInt64` at `index`
|`write(index : Int, value : Float32)`|Writes a `Float32` at `index`
|`write(index : Int, value : Float64)`|Writes a `Float64` at `index`