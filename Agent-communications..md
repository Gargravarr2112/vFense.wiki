# Agent to server communication.
The agent communicates over https (443) to the vFense server. In order for the agent to successfully speak to the server, the agent will require a valid token, that the server will generate during the initialize_vFense.py. 

## Token
You can retrieve the token in the admin panel or in python.
```python
$bpython
>>> from vFense.core.view.manager import ViewManager
>>> view = ViewManager('global')
>>> view.get_token()
u'2HKF20x7ovFe3jBytRocNZXCh0Gg4swGjkN8Qq6akPA'
```

## Headers needed for agent communication.
When communicating to the server for the 1st time, you must pass the headers like this.
```python
$bpython
>>> import requests
>>> auth_headers = (
    {
        'Authentication': (
            {
                'token': '2HKF20x7ovFe3jBytRocNZXCh0Gg4swGjkN8Qq6akPA'
            }
        )
    }
)
>>> data = requests.post(
    'https://localhost/rvl/v2/core/newagent', verify=False, headers=auth_headers, data={all the agent data}
)
```
When communicating to the server after the 1st time the headers will look like this..
```python
$bpython
>>> import requests
>>> auth_headers = (
    {
        'Authentication': (
            {
                'token': '2HKF20x7ovFe3jBytRocNZXCh0Gg4swGjkN8Qq6akPA',
                'agent_id': '84b2343f-cf13-4af7-9509-52751293f5ac'
            }
        )
    }
)
>>> data = requests.get(
    'https://localhost/rvl/v2/core/checkin', verify=False, headers=auth_headers
)
```


