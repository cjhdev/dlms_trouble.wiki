Often when testing a DLMS enabled device you will want to convert attribute and method data structures from wire format (AXDR) to local types and back again. DLMSTrouble supports this activity with DType, DTypeSchema, DTypeValidate, and DTypeDecode classes.

# Decoding AXDR into DType Objects

DType objects are an abstraction combining AXDR type information with values. A DType object can be initialised from either from a compatible value or an AXDR string.

In the example below a DType object is initialised from an AXDR string using the DTypeDecode factory class:

~~~ruby
require 'dlms_trouble'
require 'pp'
include DLMSTrouble

# the AXDR string we want to decode
axdr = "\x13\x02\x03\x19\x06\x06\x28\x07\xe0\x07\x0a\x07\x08\x00\x00\x00\x00\x3c\x08\x00\x00\x00\x00\x00\x00\x03\x2a\x07\xe0\x07\x0a\x07\x08\x1e\x00\x00\x00\x3c\x08\x00\x00\x00\x01\x00\x00\x03\x34"

# decode axdr to dtype
dtype = DTypeDecode.from_axdr(axdr)

# print representation of dtype to terminal
puts "DType:"
pp dtype
~~~

Running the code in the terminal produces the following output:

~~~
DType:
#<DLMSTrouble::DCompactArray:0x00000000de3d98
 @value=
  [#<DLMSTrouble::DStructure:0x00000000de3028
    @value=
     [#<DLMSTrouble::DDateTime:0x00000000de2808
       @dom=10,
       @dow=7,
       @gmt_offset=60,
       @hour=8,
       @hun=0,
       @min=0,
       @month=7,
       @sec=0,
       @status=[:invalid_status],
       @year=2016>,
      #<DLMSTrouble::DDoubleLongUnsigned:0x00000000de2010 @value=0>,
      #<DLMSTrouble::DDoubleLongUnsigned:0x00000000de1cc8 @value=810>]>,
   #<DLMSTrouble::DStructure:0x00000000de1a48
    @value=
     [#<DLMSTrouble::DDateTime:0x00000000de1458
       @dom=10,
       @dow=7,
       @gmt_offset=60,
       @hour=8,
       @hun=0,
       @min=30,
       @month=7,
       @sec=0,
       @status=[:invalid_status],
       @year=2016>,
      #<DLMSTrouble::DDoubleLongUnsigned:0x00000000de0ff8 @value=1>,
      #<DLMSTrouble::DDoubleLongUnsigned:0x00000000de0dc8 @value=820>]>]>
~~~

In this example _axdr_ decodes to a `compact-array` of a `structure` that repeats twice. The repeating `structure` contains one `date-time` and two `double-long-unsigned` fields.

# Defining a DType Schema

After initialising a DType object from an AXDR string, the next task is often to check that the result is what you were expecting. The DTypeSchema class exists to help with this task.

~~~ruby
require 'dlms_trouble'
require 'pp'
include DLMSTrouble
axdr = "\x13\x02\x03\x19\x06\x06\x28\x07\xe0\x07\x0a\x07\x08\x00\x00\x00\x00\x3c\x08\x00\x00\x00\x00\x00\x00\x03\x2a\x07\xe0\x07\x0a\x07\x08\x1e\x00\x00\x00\x3c\x08\x00\x00\x00\x01\x00\x00\x03\x34"
dtype = DTypeDecode.from_axdr(axdr)

# the expected structure
schema = DTypeSchema.compactArray "buffer" do
    structure "entry" do
        dateTime "timestamp"
        doubleLongUnsigned "recordNumber"
        doubleLongUnsigned "activeImportWh"
    end
end

# validate dtype against schema
valid = DTypeValidate.new(schema).validate(dtype)

# print validation result to terminal (true is valid, false is invalid)
puts "is valid? #{valid}"
~~~

In this example _schema_ is initialised using a domain specific language that mimics the notation used throughout the DLMS interface class documentation. In this instance _schema_ defines the fields we saw decoded in the previous example. On the top level we expect a `compact-array` of a repeating `structure`. The repeating `structure` contains a timestamp, a record number, and an energy accumulator value. _schema_ is used to initialise a DTypeValidate object, which is then used to validate _dtype_.

Running the code produces the following output.

~~~
is valid? true
~~~

The terminal shows that _dtype_ conforms to the structure defined in _schema_.

# Encoding AXDR from DType Objects

DTypeValidate can also be used to convert local data structures into DType objects which can then be converted to wire format. The example below demonstrates the work flow:

~~~ Ruby
require 'dlms_trouble'
require 'pp'
include DLMSTrouble

schema = DTypeSchema.compactArray "buffer" do
    structure "entry" do
        dateTime "timestamp"
        doubleLongUnsigned "recordNumber"
        doubleLongUnsigned "activeImportWh"
    end
end

# a native structure we want to encode as AXDR according to schema
native = [
    [Time.new(2016,7,10,8,0) , 0, 810], # 8:00
    [Time.new(2016,7,10,8,30), 1, 820], # 8:30
    [Time.new(2016,7,10,9,0) , 2, 824], # 9:00 (new)
]

puts "Native:"
pp native

# convert native to axdr according to schema and format for display on terminal
puts "\nAXDR:"
puts DTypeValidate.new(schema).to_data(native).to_axdr.bytes.map{ |c| sprintf("\\x%02X",c) }.join
~~~

Running the code produces the following output:

~~~
Native:
[[2016-07-10 08:00:00 +0100, 0, 810],
 [2016-07-10 08:30:00 +0100, 1, 820],
 [2016-07-10 09:00:00 +0100, 2, 824]]

AXDR:
\x13\x02\x03\x19\x06\x06\x3C\x07\xE0\x07\x0A\x07\x08\x00\x00\x00\x00\x3C\x08\x00\x00\x00\x00\x00\x00\x03\x2A\x07\xE0\x07\x0A\x07\x08\x1E\x00\x00\x00\x3C\x08\x00\x00\x00\x01\x00\x00\x03\x34\x07\xE0\x07\x0A\x07\x09\x00\x00\x00\x00\x3C\x08\x00\x00\x00\x02\x00\x00\x03\x38
~~~

In this example native is initialised with the same data structure seen in the previous examples but with an extra row. The _schema_ is used with DTypeValidate#to_data to convert _native_ to a DType object. The result can then converted to an AXDR string using the DType#to_axdr method.

# Conclusion

This page demonstrates a work flow for moving from AXDR to local data format, performing basic validation, and then converting local data back to AXDR again. At the time of writing the project is very new so there is plenty of room for improvement to the existing methods and plenty of scope for additional features.