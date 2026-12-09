## **Elementary Python Microservice**

This elementary sample application is a short Python program that provides a service (microservice) over HTTP using TCP port 5050.

For demonstration purposes, the application displays the current date and time of the server hosting the application.

The application uses the **Flask framework** and consists of three files:

- `sample_app.py` – the Python script containing the application logic.
- `index.html` – the HTML template defining the content and structure of the web page.
- `style.css` – the CSS file defining the visual appearance of the web page.

### **Application directory structure**

```
microweb_app/
├── sample_app.py
├── templates/
│   └── index.html
└── static/
    └── style.css
```

Before running the Python script, the necessary Python modules must be installed. In this example, Flask is the only external Python package required. The `datetime` module is part of the Python standard library.

```
python -m pip install flask
```

### **Python app**

The application listens on all available IPv4 network interfaces (`0.0.0.0`), allowing users to access the service from other devices using a web browser.

The application can also be started as a background process:

```
python3 sample_app.py &
```

### **Testing the microservice**

For testing purposes, command-line tools such as `curl` or `wget` can also be used.

```
curl http://localhost:5050
```

```
wget -qO- http://localhost:5050
```

Both commands send an HTTP GET request to the microservice and display the response in the terminal. By default, `curl` displays the response directly, whereas `wget` saves the response to a file. The options `-qO-` instruct `wget` to display the response directly without additional download messages. 

curl is generally more suitable for testing microservices and REST APIs, particularly when working with HTTP methods such as GET, POST, PUT, PATCH and DELETE, custom headers, authentication and JSON data.

When accessing the service remotely, replace `localhost` with the IP address or hostname of the server hosting the application.

### **Network requirements**

It is important to select a TCP port number that is not already in use on the same IP address. When accessing the service remotely, the network and firewall configuration must also allow traffic to the selected TCP port.

**Note:** The built-in Flask web server is suitable for development, testing and educational purposes, but is not intended for production environments.
