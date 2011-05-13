IPython messages allow an "extension" msg_type for passing user-defined messages.  This page lists the formats for our extension messages.

## File list

This message indicates that the filestore has these files available for access:
```
{
"parent_header":PARENT_HEADER,
"msg_type":"extension",
"content":{"msg_type":"files",
            "content": {"files":["test.txt","test2.txt"]}}
}
```