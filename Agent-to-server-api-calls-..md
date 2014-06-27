**All arguments must be added into the payload for all POST, PUT, and DELETE http methods.** 

***

## New Agent
**uri** = rvl/v2/core/newagent
**http method** = POST

key | value_type | example_value | default | required
----|------------|---------------|---------|---------|
views| list  | ['global', 'NYC'] | All agents will be added to the global view | True 
system_info | dict | {'os_code': 'linux', 'computer_name': 'localhost'}| None | True
hardware | dict | {'nic': [{'mac': '54ee7516ede6'}]} | None | True
tags | list | ['tag_id1', 'tag_id2'] ( Can be an empty array )| None | True
plugins | dict | {'rv': {'data': [application data goes in here]}} | None | True

