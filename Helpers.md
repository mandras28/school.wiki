# Helpers
## [Curl](https://curl.haxx.se/) Wrapper Scripts
### [create.sh](https://github.com/mandras28/school/blob/master/create.sh)  
wraps the curl POST request.  
**Parameters:**  

common part  
* _object type_: _class_|_pupil_
* _object id_: _\<new class name (text)\>_ for _class_, _next_|_\<new pupil id (non-negative integer)\>_ for _pupils_  

for _class_  
* _master name_: _\<text\>_  

for _pupil_  
* _class name_: _\<existing class name (text)\>_
* _family name_: _\<text\>_
* _first name_: _\<text\>_
* _birth date_: _\<text\>_
* _birth place_: _\<text\>_
### [list.sh](https://github.com/mandras28/school/blob/master/list.sh)
wraps the curl GET request.  
**Parameters:**
* _object type_: _class_|_pupil_
* _object id_: _all_|_\<class name\>_ for _class_, _all_|_\<pupil id(non-negative integer)\>_ for _pupils_
### [delete.sh](https://github.com/mandras28/school/blob/master/delete.sh)
wraps the curl DELETE request.  
**Parameters:**
* _object type_: _class_|_pupil_
* _object id_: _all-cascaded_|_\<class name\>_ for _class_, _all_|_\<pupil id(non-negative integer)\>_ for _pupils_
## Test Helper
### [run_test.sh](https://github.com/mandras28/school/blob/master/run_test.sh)  
runs all test cases (defined in [test_case.lst](https://github.com/mandras28/school/blob/master/test_case.lst)). Starts the server ([run_server.sh](https://github.com/mandras28/school/blob/master/run_server.sh)) if necessary.  
**Parameters:** none  
### [run_server.sh](https://github.com/mandras28/school/blob/master/run_server.sh)  
starts the server.  
**Parameters:** none  
### [test_case.sh](https://github.com/mandras28/school/blob/master/test_case.sh)  
runs one test case (for each line of [test_case.lst](https://github.com/mandras28/school/blob/master/test_case.lst)).  
**Parameters:**  
* _test case name_: _<any text, quoted if necessary>_
* _script file name_: _cre\_*.sh_|_lst\_*.sh_|_del\_*.sh_
* _requested result file name_: _cre\_*.out_|_lst\_*.out|_del\_*.out_