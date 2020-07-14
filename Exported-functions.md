## Exported sparse BLAS functions

## rocSPARSE includes the following auxiliary functions
| Function name |
| --- |
| rocsparse\_create\_handle |
| rocsparse\_destroy\_handle |
| rocsparse\_set\_stream |
| rocsparse\_get\_stream |
| rocsparse\_set\_pointer\_mode |
| rocsparse\_get\_pointer\_mode |
| rocsparse\_get\_version |
| rocsparse\_get\_git\_rev |
| rocsparse\_create\_mat\_descr |
| rocsparse\_copy\_mat\_descr |
| rocsparse\_destroy\_mat\_descr |
| rocsparse\_set\_mat\_index\_base |
| rocsparse\_get\_mat\_index\_base |
| rocsparse\_set\_mat\_type |
| rocsparse\_get\_mat\_type |
| rocsparse\_set\_mat\_fill\_mode |
| rocsparse\_get\_mat\_fill\_mode |
| rocsparse\_set\_mat\_diag\_type |
| rocsparse\_get\_mat\_diag\_type |
| rocsparse\_create\_hyb\_matrix |
| rocsparse\_destroy\_hyb\_matrix |
| rocsparse\_create\_mat\_info |
| rocsparse\_destroy\_mat\_info |

## rocSPARSE includes the following Level 1, 2 and conversion functions

#### Level 1
| Function | single | double | single complex | double complex | half |
| --- | --- | --- | --- | --- | --- |
| rocsparse\_Xaxpyi | x | x | x|x | |
| rocsparse\_Xdoti | x | x |x |x | |
| rocsparse\_Xdotci | | | x | x | |
| rocsparse\_Xgthr | x | x | x|x | |
| rocsparse\_Xgthrz | x | x | x|x | |
| rocsparse\_Xroti | x | x | | | |
| rocsparse\_Xsctr | x | x | x|x | |


#### Level 2
| Function | single | double | single complex | double complex | half |
| --- | --- | --- | --- | --- | --- |
| rocsparse\_Xbsrmv | x | x | x | x | |
| rocsparse\_Xbsrsv\_buffer\_size | x | x | x|x | |
| rocsparse\_Xbsrsv\_analysis | x | x |x |x | |
| rocsparse\_bsrsv\_zero\_pivot | | | | | |
| rocsparse\_bsrsv\_clear | | | | | |
| rocsparse\_Xbsrsv\_solve | x | x |x |x | |
| rocsparse\_Xcoomv | x | x | x | x | |
| rocsparse\_Xcsrmv\_analysis | x | x | x|x | |
| rocsparse\_csrmv\_clear | | | | | |
| rocsparse\_Xcsrmv | x | x | x|x | |
| rocsparse\_Xcsrsv\_buffer\_size | x | x | x|x | |
| rocsparse\_Xcsrsv\_analysis | x | x |x |x | |
| rocsparse\_csrsv\_zero\_pivot | | | | | |
| rocsparse\_csrsv\_clear | | | | | |
| rocsparse\_Xcsrsv\_solve | x | x |x |x | |
| rocsparse\_Xellmv | x | x |x |x | |
| rocsparse\_Xhybmv | x | x |x |x | |


#### Level 3
| Function | single | double | single complex | double complex | half |
| --- | --- | --- | --- | --- | --- |
| rocsparse\_Xbsrmm | x | x |x |x | |
| rocsparse\_Xcsrmm | x | x |x |x | |
| rocsparse\_Xcsrsm\_buffer\_size | x | x | x | x | |
| rocsparse\_Xcsrsm\_analysis |x|x|x|x||
| rocsparse\_csrsm\_zero\_pivot ||||||
| rocsparse\_csrsm\_clear ||||||
| rocsparse\_csrsm\_solve |x|x|x|x||
| rocsparse\_gemmi |x|x|x|x||


#### Extra
| Function | single | double | single complex | double complex | half |
| --- | --- | --- | --- | --- | --- |
| rocsparse\_csrgeam\_nnz | | | | | |
| rocsparse\_Xcsrgeam | x | x |x |x | |
| rocsparse\_Xcsrgemm\_buffer\_size | x | x |x |x | |
| rocsparse\_csrgemm\_nnz | | | | | |
| rocsparse\_Xcsrgemm | x | x |x |x | |


#### Preconditioners
| Function | single | double | single complex | double complex | half |
| --- | --- | --- | --- | --- | --- |
| rocsparse\_Xcsrilu0\_buffer\_size | x | x | x|x | |
| rocsparse\_Xcsrilu0\_analysis | x | x | x|x | |
| rocsparse\_csrilu0\_zero\_pivot | | | | | |
| rocsparse\_csrilu0\_clear | | | | | |
| rocsparse\_Xcsrilu0 | x | x | x|x | |
| rocsparse\_Xcsric0\_buffer\_size | x | x | x| x| |
| rocsparse\_Xcsric0\_analysis | x | x |x |x | |
| rocsparse\_csric0\_zero\_pivot | | | | | |
| rocsparse\_csric0\_clear | | | | | |
| rocsparse\_Xcsric0 | x | x | x| x| |


#### Conversion
| Function | single | double | single complex | double complex | half |
| --- | --- | --- | --- | --- | --- |
| rocsparse\_csr2coo | | | | | |
| rocsparse\_csr2csc_buffer_size | | | | | |
| rocsparse\_Xcsr2csc | x | x |x |x | |
| rocsparse\_csr2ell_width | | | | | |
| rocsparse\_Xcsr2ell | x | x |x |x | |
| rocsparse\_Xcsr2hyb | x | x |x |x | |
| rocsparse\_csr2bsr_nnz | | | | | |
| rocsparse\_Xcsr2bsr | x | x |x |x | |
| rocsparse\_coo2csr | | | | | |
| rocsparse\_ell2csr_nnz | | | | | |
| rocsparse\_Xell2csr | x | x |x |x | |
| rocsparse\_Xhyb2csr\_buffer\_size |x|x|x|x||
| rocsparse\_Xhyb2csr |x|x|x|x||
| rocsparse\_Xbsr2csr |x|x|x|x||
| rocsparse\_Xcsr2csr_compress |x|x|x|x||
| rocsparse\_create_identity_permutation | | | | | |
| rocsparse\_cscsort\_buffer\_size | | | | | |
| rocsparse\_cscsort | | | | | |
| rocsparse\_csrsort_buffer_size | | | | | |
| rocsparse\_csrsort | | | | | |
| rocsparse\_coosort_buffer_size | | | | | |
| rocsparse\_coosort\_by\_row | | | | | |
| rocsparse\_coosort\_by\_column | | | | | |
| rocsparse\_Xdense2csr |x|x|x|x||
| rocsparse\_Xdense2csc |x|x|x|x||
| rocsparse\_Xcsr2dense |x|x|x|x||
| rocsparse\_Xcsc2dense |x|x|x|x||
| rocsparse\_Xnnz_compress |x|x|x|x||
| rocsparse\_Xnnz |x|x|x|x||

## Additional notes

* The rocSPARSE library is LP64, so ```rocsparse_int``` arguments are 32 bit and ```rocsparse_long```
  arguments are 64 bit.

* rocSPARSE supports 0 and 1 based indexing. The index base is selected by ```rocsparse_index_base``` type which is either passed as standalone parameter or part of the ```rocsparse_mat_descr``` type.

* Dense vectors are represented with a 1D array stored linearly in memory.

* Sparse vectors are represented with a 1D data array stored linearly in memory that holds all non-zero elements and a 1D indexing array stored linearly in memory that holds the positions of the corresponding non-zero elements.

* The auxiliary functions ```rocsparse_set_pointer``` and ```rocsparse_get_pointer``` are used to set and get the value of the state variable ```rocsparse_pointer_mode```.
  If ```rocsparse_pointer_mode == rocsparse_pointer_mode_host```, then scalar parameters must be allocated on the host.
  If ```rocsparse_pointer_mode == rocsparse_pointer_mode_device```, then scalar parameters must be allocated on the device.

  There are two types of scalar parameter:
  1. Scaling parameters, such as alpha and beta used in e.g. csrmv, coomv, ...
  2. Scalar results from functions such as doti, dotci, ...

  For scalar parameters such as alpha and beta, memory can be allocated on the host heap or stack, when ```rocsparse_pointer_mode == rocsparse_pointer_mode_host```. The kernel launch is asynchronous, and if the scalar parameter is on the heap, it can be freed after the return from the kernel launch.
  When ```rocsparse_pointer_mode == rocsparse_pointer_mode_device```, the scalar parameter must not be changed till
the kernel completes.

  For scalar results, when ```rocsparse_pointer_mode == rocsparse_pointer_mode_host```, then the function blocks the CPU till the GPU has copied the result back to the host. Using ```rocsparse_pointer_mode == rocsparse_pointer_mode_device```, the function will return after the asynchronous launch. Similarly to vector and matrix results, the scalar result is only available when the kernel has completed execution.