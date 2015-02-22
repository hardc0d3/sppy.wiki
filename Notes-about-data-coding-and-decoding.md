cffi data encoding
numerical, <cdef> = intN_t, uintN_t (for N=8,16,32,64), intptr_t, uintptr_t, ptrdiff_t, size_t, ssize_t

ffi.cast

    # generic known size onjects
    i = 127
    # -128 : 127 data range of int8_t
    # convert to cdata object
    cd = ffi.cast( "int8_t" ,i) 
    int ( cd )  #convert to python object
    ffi.sizeof ( cd ) # should be 1 byte
    # unicode handling
    # encoding
    word = unicode('уникод','utf-8')
    cd = ffi.new("char []",word.encode('utf-8'))
    # decoding
    ffi.string(cd).decode('utf-8')
    # list,tuples, handling  ?todo: research it
    # for fixed sized objects it is straight-forward
    cd = ffi.new( 'uint32_t [10]' )
    for i in unumerate( cd )
        cd[i[0]] = i[0]+10
    [ c for c in cd ]
    # var size and type eg list of 
    # different numerics and string should be used serialization protocol
    # eg byte type,4bytes size, var bytes data
    # [type][size][data] , [type][seze][data] , ...


pickle as p

    i = 127
    # convert to string
    si =  p.dumps ( i )
    # convert to cdata
    cd = ffi.new( "char []",si )
    # convert to python string
    st = ffi.string(cd)
    # and load python type
    i = p.loads(st)
    # unicode handling is straight forward but range queries may lost

conclusion:

ffi cast, new:
 * +1 encoding is one! python call ffi.cast or ffi.new  (! one in context of wrapper code )
 * +1 decodeing is one python call int,long, and ffi.string
 * +1 for generic numerical types ffi casting and new should be economy in terms of storage and processing, for strings too, 
 * +0 speed depends of initialization of cdata object but have c parser that may slow (but parsing part could be avoided with ffi internal call ? )
 * -2 need implementation data model protocol (meta data), that should be embedded in data
 * +0 could preserve subdata
points: 1 

pickle, ffi new:
 * -1 encoding is two python calls pickle and ffi
 * +2 encoding/decoding of py types is straight forward
 * -1 large in terms of storage
 * +0 slower or faster depends on pickle and python impl
 * -0 could lose subdata
points: 0





    


