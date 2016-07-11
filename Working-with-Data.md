Often when testing a DLMS enabled device you will want to convert attribute and method data structures from wire format (AXDR) to native types and back again. DLMSTrouble supports this activity with DTypeSchema, DTypeValidate, DTypeDecode, and DType classes.

# Decoding AXDR into DType Objects

DType objects are an abstraction combining AXDR type information with native values. There exists a DType subclass for each type defined in XDLMS-APDU.Data (Green Book 8). A DType object can be initialised from either from a compatible native value, or an AXDR string.

In the example below, a DType object is initialised from an AXDR string:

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

The terminal shows the DType subclass instances. In this example the AXDR input string contains a `compact-array` of a repeating `structure`. The repeating `structure` is composed of a `date-time` field, and two `double-long-unsigned` fields. 

# Defining a DType Schema

A common task after initialising a DType object from an AXDR input string is to check that the object is what you were expecting to receive. The DTypeSchema class exists to help with this task.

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
The `schema` object is initialised using a Domain Specific Language that mimics the notation used throughout the DLMS Interface Class documentation. In this instance the schema defines the fields we saw decoded in the previous example. On the top level we expect a `compact-array` of a repeating `structure`. The repeating `structure` contains a timestamp, a record number, and an energy accumulator value.

Running the code example produces the following output:

~~~
is valid? true
~~~

The terminal shows that the return value from the `#validate` method is `true` indicating that `dtype` meets the structure requirements defined in `schema`.

# Encoding AXDR from DType Objects


