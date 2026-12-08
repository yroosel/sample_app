This elementary sample application is a short Python program that provides a service (microservice) over HTTP using TCP port 5050.

For demonstration purposes, the application displays the IP address of the default gateway and the current date and time.

The application runs in the background, allowing users to access the service using a web browser. For testing purposes, command-line tools such as `curl` or `wget` can also be used.

For example, when testing the service locally:

```
curl http://localhost:5050
```

```
wget -qO- http://localhost:5050
```

Both commands send an HTTP GET request to the microservice and display the response in the terminal. By default, `curl` displays the response directly, whereas `wget` saves the response to a file. The options `-qO-` instruct `wget` to display the response directly without additional download messages.

When accessing the service remotely, replace `localhost` with the IP address or hostname of the server hosting the application.

It is important to select a TCP port number that is not already in use on the same IP address. When accessing the service remotely, the network and firewall configuration must also allow traffic to the selected TCP port.
