# Data
## Application Data
See [[Implementation|Implementation]]
## Test Data
### Test Cases
Defined in [test_case.lst](https://github.com/mandras28/school/blob/master/test_case.lst). Each line consists of 3 space separated fields:  

``<test case name> <script file name> <requested result file name>
``
* _test case name_ should be quoted if necessary:  
> "list class 1A"  
* _script file name_  
e. g. [_lst_class_1A.sh_](https://github.com/mandras28/school/blob/master/lst_class_1A.sh) calls the helper script [list.sh](https://github.com/mandras28/school/blob/master/list.sh). This [[helper script|Helpers]] wraps the curl call.  

> #! /bin/bash  
>  
> ./list.sh class 1A 2>/dev/null  

* _requested result file name_ (see below)
### Requested Test Results
Requested response data and response code defined in *.out (plain text files).  
E. g. for test case _"list class 1A"_ the requested result is stored in [lst_class_1A.out](https://github.com/mandras28/school/blob/master/lst_class_1A.out):
> {  
>     "name": "1A",  
>     "master": "Kiss Otto"  
> }  
> 200  