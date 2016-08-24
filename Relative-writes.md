The following methods write data into the buffer and advance its position:

|method|description|position increment
| :------------- |:-------------| :-----|
|`write(Int8)`|Writes an Int8|1
|`write(UInt8)`|Writes a UInt8|1
|`write(Int16)`|Writes an Int16|2
|`write(UInt16)`|Writes a UInt16|2
|`write(Int32)`|Writes an Int32|4
|`write(UInt32)`|Writes a UInt32|4
|`write(Int64)`|Writes an Int64|8
|`write(UInt64)`|Writes a UInt64|8
|`write(Float32)`|Writes a Float32|4
|`write(Float64)`|Writes a Float64|8
|`write(Slice(UInt8))`|Writes a Slice(UInt8)|the size of the slice
|`write(Array(UInt8))`|Writes an Array(UInt8)|the size of the array
|`write(Enumerable(UInt8))`|Writes an Enumerable(UInt8)|the size of the enumerable
`write_bytes(Object)` depends on the implementation (if any) of the argument's `to_io` method. When given another ByteBuffer, all data remaining on that buffer will be written into the receiver.
