```
CLIENT->DB->DEVICE

{
"header":{"msg_id":"DB_ID","username":"","session":""},
"msg_type":"execute_request",
"content":{"code":"CODE USER TYPES IN",
           "silent":false,
           "user_variables":[],
           "user_expressions":{}},
"parent_header":{}}

Hereonafter, PARENT_HEADER={"msg_id":"DB_ID","username":"","session":""}, the original message header.

DEVICE->DB->CLIENT

UNNECESSARY: status of kernel---we will only ever have one busy, then one idle.  For now, don't send this.  When we use ipython 0.11, have the device just ignore this.

{"content":{"execution_state":"busy"},
"header":{"username":"","msg_id":0,"session":""},
"parent_header":PARENT_HEADER,
"msg_type":"status"
"msg_counter":0}

UNNECESSARY: code input---Since we are storing also the original computation request, we don't need this.  

{
"content":{"code":"1+2"},
"header":{"username":"","msg_id":1,"session":"",
          "msg_counter":1},
"parent_header":PARENT_HEADER,
"msg_type":"pyin"}

COMPUTATION REPLY:

{
"content":{"execution_count":1,"data":{"text/plain":"3"}},
"header":{"username":"",
          "msg_id":MSG_COUNTER,
          "session":"",
          "msg_counter":3},
"parent_header":PARENT_HEADER,
"msg_type":"pyout"}

    (EXAMPLE FOR A PLOT COMPUTATION:)
    
    {
    "content":{"source":"Matplotlib Plot",
               "data":{"image/svg+xml":"SVG_DATA",
               "application/x-url":"file_id"},
               "metadata":{}},
    "header":{"username":"","msg_id":8,"session":"",
              "msg_counter":2},
    "parent_header":PARENT_HEADER,
    "msg_type":"display_data"}


    (EXAMPLE FOR A FORMATTING MESSAGE, which uses the *same* message protocol, just with our message wrapped inside the 'content' block with an outside msg_type of 'extension':)

    {
    "content":{"msg_type": "formatting", 
               "content": {"data": "Start Table"}},
    "header":{"username":"","msg_id":8,"session":""},
    "parent_header":PARENT_HEADER,
    "msg_type":"extension"}



END OF COMPUTATION MARKER:

{
"content":{"status":"ok",
           "execution_count":1,
           "payload":[],
           "user_expressions":{},
           "user_variables":{}},
"header":{"username":"","msg_id":3,"session":""},
"parent_header":PARENT_HEADER,
"msg_type":"execute_reply"}


UNNECESSARY: signify the kernel is idle.

{
"content":{"execution_state":"idle"},
"header":{"username":"","msg_id":4,"session":""},
"parent_header":PARENT_HEADER,
"msg_type":"status"}
```