# webserv — HTTP/1.1 Server in C++98

Team project (2 developers) · [github.com/MacMosby/webserv](https://github.com/MacMosby/webserv)

A non-blocking HTTP/1.1 web server written from scratch in C++98, modelled on Nginx. Built as a two-person team project in the 42 Berlin Core Curriculum (06/2025 – 10/2025).

> This repository is a fork of the original project hosted by my teammate.

## Features

- **Single-threaded event loop** with `poll()`: one loop handles all listening sockets, client connections and CGI pipes without blocking
- **Multiple servers** from one Nginx-style config file (host, port, root, error pages, body size limit)
- **Methods:** `GET`, `POST`, `DELETE`, configurable per location
- **Static files**, index files and **autoindex** (directory listing)
- **File uploads** via `POST` and deletion via `DELETE`
- **CGI** (Python, shell, PHP scripts) with query strings, request bodies and a timeout for hanging scripts
- **Chunked transfer encoding** for request bodies
- **Keep-alive** connections and **timeouts** for inactive clients
- **Redirects** and **custom error pages**
- **Client body size limit**

## Architecture

| Component | Responsibility |
|---|---|
| `Webserver` | Parses the config, opens listening sockets, runs the `poll()` event loop |
| `Socket` / `ListeningSocket` | Wrapper around socket file descriptors; bind, listen, accept |
| `Connection` | State of one client: reads the request, routes it, builds and sends the response |
| `Request` / `Response` | Parsing of HTTP requests, assembly of HTTP responses (status line, headers, body) |
| `Source` / `StaticSource` / `CGISource` | Abstraction for where the response body comes from: a static file or a CGI process |
| `CGI` | Builds the CGI environment, forks the script, passes the body through pipes |
| `config_parser` | Reads the Nginx-style config file into server and location blocks |

## My contributions

- Designed the core class structure: `Webserver`, `Connection`, `Socket`/`ListeningSocket`, `Request`/`Response` and the `Source` hierarchy
- Wrote the request parser and response assembler (status line, headers, `Content-Length`)
- Implemented the `poll()` event loop: tracking of socket and source events, setting `POLLIN`/`POLLOUT` as needed, cleanup of closed connections
- Implemented keep-alive and connection timeouts
- Integrated CGI processes into the event loop (non-blocking status checks with `waitpid`, sending the response only after the script finished)
- Distinguished between chunked and non-chunked request bodies
- Made all classes follow the Orthodox Canonical Form (C++98)

My teammate built the config parser, the error page handling, redirects and most of the CGI execution and test scripts.

We worked with feature branches and reviewed each other's code, and solved several of the trickier parts together in pair programming.

## Build and run

Requirements: a C++98 compiler (`c++`), `make`, Linux or macOS.

```bash
make
./webserv               # uses ./config.conf
./webserv my.conf       # uses a custom config file
```

Then open `http://127.0.0.1:8080` in a browser.

## Example config

```nginx
server {
    listen 127.0.0.1:8080;
    root ./content;
    client_max_body_size 22222;
    error_page 404 /errors/404.html;

    location / {
        autoindex 1;
    }

    location /cgi-bin/ {
        root ./cgi;
    }

    location /uploads {
        allowed_methods POST GET;
    }

    location /redirection1 {
        return 302 /images;
    }
}
```

## What I learned

- **HTTP from the inside:** how requests and responses look on the wire, and what a server has to handle beyond the happy path (partial reads, chunked bodies, keep-alive, timeouts, error codes)
- **Non-blocking I/O and event-driven design:** one `poll()` loop serving many clients, and why a single blocking call can stall the whole server
- **Network programming:** sockets, binding, listening and accepting connections, and handling clients that disconnect at any time
- **Processes and IPC:** running CGI scripts with `fork`, `execve` and pipes, and checking their state with `waitpid` without blocking the server
- **Robust resource handling:** closing every file descriptor, cleaning up connections and child processes, and keeping the server stable under load
- **Class design in C++98:** splitting a larger system into clear responsibilities (`Webserver`, `Connection`, `Request`, `Response`, `Source`) and following the Orthodox Canonical Form
- **Reading a specification:** turning parts of the HTTP/1.1 RFCs and Nginx behaviour into concrete implementation decisions
- **Teamwork:** splitting work across branches, reviewing each other's code and pair programming on the harder parts

## Team

- Marc Rodenbusch ([@MacMosby](https://github.com/MacMosby))
- Jasmin Nguyen ([@JasminNguyen](https://github.com/JasminNguyen))
