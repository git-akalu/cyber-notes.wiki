# This is a note taken from the Operating Systems Concepts book.

## # 1.2.3 I/O Structure

Devices exchange data utilizing bus by interrupt mechanism if it's small data. Otherwise they use direct memory access (DMA). The device controller transfers an entire block of data directly to or from the device and memory without CPU intervention. Only one interrupt per block vs per byte which frees CPU for other work. New high-end systems use switch instead of bus. 

# 1.3 Computer System Architecture

## # 1.3.1 Single Processer Systems

