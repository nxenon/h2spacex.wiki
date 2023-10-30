# Examples
In this wiki you can see some examples for working with this library.

## Connection Setup
Before anything to do, you have to set up the connection and then work with different methods:
```python
from h2spacex import H2OnTlsConnection

h2_conn = H2OnTlsConnection(
    hostname='http2.github.io',
    port_number=443
)

h2_conn.setup_connection()
```

Other examples will be available soon...