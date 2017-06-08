# Debug using IPDB

 **Add line in code to set breakpoint**
`import ipdb; ipdb.set_trace()`

 **run specific tests with '-s' if unittests**
`GI_ENV=TEST py.test -s tests/unittests/test_app/test_services/test_export_service.py`

### Commands 
 **step in**
`s`

 **next**
`n`

 **show code around break point**
`l`
`ll`

 **continue**
`c`

 **local variables**
`locals()`

 **global variables**
`globals()`

 **see docstring by appending ? to object def**
`<my_object>?`

 **see type of object**
`type(<my_object>)`
