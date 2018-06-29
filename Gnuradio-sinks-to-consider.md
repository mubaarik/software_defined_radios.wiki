## packet_sink 
process received bits looking for packet sync, header, and process bits into packet

input: stream of symbols to be sliced.

output: none. Pushes assembled packet into target queue

The packet sink takes in a stream of binary symbols that are sliced around 0. The bits are then checked for the sync_vector to determine find and decode the packet. It then expects a fixed length header of 2 16-bit shorts containing the payload length, followed by the payload. If the 2 16-bit shorts are not identical, this packet is ignored. Better algs are welcome.

This block is not very useful anymore as it only works with 2-level modulations such as BPSK or GMSK. The block can generally be replaced with a correlate access code and frame sink blocks.

## correlate access code

digital_correlate_access_code_bb
make(std::string const & access_code, int threshold) -> correlate_access_code_bb_sptr
        Examine input for specified access code, one bit at a time.
        input: stream of bits, 1 bit per input byte (data in LSB) output: stream of bits, 2 bits per output byte (data in LSB, flag in next higher bit)
        Each output byte contains two valid bits, the data bit, and the flag bit. The LSB (bit 0) is the data bit, and is the original input data, delayed 64 bits. Bit 1 is the flag bit and is 1 if the corresponding data bit is the first data bit following the access code. Otherwise the flag bit is 0.
        Constructor Specific Documentation:
        Make a correlate_access_code block.
        Args:
            access_code : is represented with 1 byte per bit, e.g., "010101010111000100"
            threshold : maximum number of bits that may be wrong

## Frame sink

digital_framer_sink_1
make(msg_queue_sptr target_queue) -> framer_sink_1_sptr
        Given a stream of bits and access_code flags, assemble packets.
        input: stream of bytes from digital_correlate_access_code_bb output: none. Pushes assembled packet into target queue
        The framer expects a fixed length header of 2 16-bit shorts containing the payload length, followed by the payload. If the 2 16-bit shorts are not identical, this packet is ignored. Better algs are welcome.
        The input data consists of bytes that have two bits used. Bit 0, the LSB, contains the data bit. Bit 1 if set, indicates that the corresponding bit is the the first bit of the packet. That is, this bit is the first one after the access code.
        Constructor Specific Documentation:
        Make a framer_sink_1 block.
        Args:
            target_queue : The message queue where frames go.

## blocks_tagged_stream_to_pdu

make(gr::blocks::pdu::vector_type type, std::string const & lengthtagname) -> tagged_stream_to_pdu_sptr
        
Turns received stream data and tags into PDUs and sends them through a message port. The sent message is a PMT-pair (created by pmt::cons()). The first element is a dictionary containing all the tags. The second is a vector containing the actual data.

Constructor Specific Documentation:
Construct a tagged_stream_to_pdu block.
        Args:
            type : PDU type of pdu::vector_type
            lengthtagname : The name of the tag that specifies how long the packet is.

## blocks_tagged_stream_align
make(size_t itemsize, std::string const & lengthtagname) -> tagged_stream_align_sptr
Align a stream to a tagged stream item.
Takes an unaligned stream of tagged stream items and aligns to the first item
        Constructor Specific Documentation:
        Make a tagged stream align
        Args:
            itemsize : The size (in bytes) of the item datatype.
            lengthtagname : Name of the TSB's length tag key.