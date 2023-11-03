<img src="https://github.com/nxenon/h2spacex/assets/61124903/8b1e48e2-e59d-4181-b6ea-8104166185f7" width="50%" height="50%" valign="middle" alt="Scapy" />&nbsp;&nbsp;
# Examples
In this wiki you can see some examples for working with this library.

## Connection Setup
Before anything to do, you have to set up the connection and then work with different methods. You also can automatically parse response by using `start_thread_response_parsing()` method:
```python
from h2spacex import H2OnTlsConnection

h2_conn = H2OnTlsConnection(
    hostname='http2.github.io',
    port_number=443
)

h2_conn.setup_connection()

# optional start parsing response (this function is threaded)
h2_conn.start_thread_response_parsing()
```

## Single Packet Attack on POST Requests (Requests with Body)
Steps:

0. Setup Connection
   1. Or you can [parse response frames manually](#parse-response-manually) (Recommended Method)
   2. You can [parse response frames automatically](#parse-response-automatically) by using `start_thread_response_parsing` method (Not Ready Yet)
1. Define Headers & Body for Requests
2. Generate Stream IDs to Invoke Requests
3. Create Header Frames & Data Frame Containing Last Byte
4. Concatenate Header Frames (All frames except the last-byte for each request)
5. Concatenate Data Frames (All frames which have last-byte for previous requests)
6. Send Concatenated Header Frames
7. Wait Some time (any scenario you have)
8. Send Ping Frame (warming up connection)
9. Send Concatenated Data Frames
10. Hopefully Get a Successful Race Condition on H2
11. Close the Connection


```python
from h2spacex import H2OnTlsConnection
from time import sleep
from h2spacex import h2_frames

h2_conn = H2OnTlsConnection(
    hostname='http2.github.io',
    port_number=443
)

h2_conn.setup_connection()

headers = """accept: */*
content-type: application/x-www-form-urlencoded
...
"""

body = """BODY
DATA...
...
"""
stream_ids_list = h2_conn.generate_stream_ids(number_of_streams=5)

all_headers_frames = []  # all headers frame + data frames which have not the last byte
all_data_frames = []  # all data frames which contain the last byte

for s_id in stream_ids_list:

    header_frames_without_last_byte, last_data_frame_with_last_byte = h2_conn.create_single_packet_http2_post_request_frames(
        method='POST',
        headers_string=headers,
        scheme='https',
        stream_id=s_id,
        authority="http2.github.io",
        body=body,
        path='/somePath'
    )
    
    all_headers_frames.append(header_frames_without_last_byte)
    all_data_frames.append(last_data_frame_with_last_byte)
    
# concatenate all headers bytes
temp_headers_bytes = b''
for h in all_headers_frames:
    temp_headers_bytes += bytes(h)

# concatenate all data frames which have last byte
temp_data_bytes = b''
for d in all_data_frames:
    temp_data_bytes += bytes(d)    

# send header frames
h2_conn.send_frames(temp_headers_bytes)

# wait some time
sleep(0.1)

# send ping frame to warm up connection
h2_conn.send_ping_frame()

# send remaining data frames
h2_conn.send_frames(temp_data_bytes)

# parse response frames
resp = h2_conn.read_response_from_socket(_timeout=3)
frame_parser = h2_frames.FrameParser(h2_connection=h2_conn)
frame_parser.add_frames(resp)
frame_parser.show_response_of_sent_requests()

# close the connection to stop response parsing and exit the script
h2_conn.close_connection()
```

## Parse Response Manually (Recommended Method)
Except using `start_thread_response_parsing` method, you can use this technique when you sent all of your requests:
```python
Send all requests
.
.
# parse response frames
resp = h2_conn.read_response_from_socket(_timeout=3)
frame_parser = h2_frames.FrameParser(h2_connection=h2_conn)
frame_parser.add_frames(resp)
frame_parser.show_response_of_sent_of_sent_requests()
```

## Parse Response Automatically (Not Ready Yet)
Use `start_thread_response_parsing()` method after setting up the connection:
```python
...IMPORTS...

h2_conn = H2OnTlsConnection(
    hostname='http2.github.io',
    port_number=443
)

h2_conn.setup_connection()

# start the thread which parses responses asynchronous
h2_conn.start_thread_response_parsing(_timeout=0.5)
...DO OTHER THINGS...
...SEND REQUESTS...

# wait some time to parse all responses
sleep(5)

# close the connection to exit
h2_conn.close_connection()
```
If you are using this technique to parse the responses, you have to close the connection after getting all responses to stop response parsing and exit the thread (exit the script).
