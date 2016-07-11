Often in testing a DLMS enabled device you will end up needing to convert object attributes to and from the wire format called AXDR. Perhaps you were given a binary message to analyse, or perhaps you are building a test system to validate different parts of your smart meter solution.

# Decoding AXDR into DType Objects

DType objects are an abstraction combining AXDR type information with native values. A DType object can be initialised either from a compatible native value, or from an AXDR string as part of a decode operation.

Below is a code snippet demonstrating DType object initialisation from an AXDR string:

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
~~~terminal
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

The terminal shows a representation of the initialised DType object. The AXDR input string encoded a compact-array of a repeating structure. The repeating structure is composed of a date-time field, and two double-long-unsigned (32bit unsigned) fields. This structure is typical of profile data you might read from a smart meter. 