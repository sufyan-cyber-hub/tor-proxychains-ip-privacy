# IP Address Anonymization Using Tor and ProxyChains

## Project Overview

This beginner-level cybersecurity project demonstrates how to route
supported browser traffic through the Tor network using ProxyChains on
Linux. The goal is to learn about proxy routing, Tor, and basic online
privacy.

> **Important:** Tor and ProxyChains can improve privacy, but they do
> not guarantee complete anonymity. Browser configuration, account
> logins, DNS behavior, application limitations, and other factors can
> still reveal information.

## Project Aim

To understand how Tor and ProxyChains work together to route browser
connections through the Tor network and mask the user's normal public IP
address from destination websites.

## Tools and Technologies

-   Linux operating system (the exact distribution used should be added
    here).
-   Tor
-   ProxyChains
-   Firefox
-   Nano text editor
-   SOCKS5 proxy

## Commands and Steps

### 1. Install Tor

``` bash
sudo apt install tor
```

Installs the Tor package using the APT package manager.

### 2. Install ProxyChains

``` bash
sudo apt install proxychains
```

Installs ProxyChains, a utility that can route supported application
connections through configured proxies.

### 3. Start the Tor service

``` bash
sudo service tor start
```

Starts the Tor background service.

### 4. Check the Tor service status

``` bash
sudo service tor status
```

Displays whether the Tor service is running.

### 5. Open the ProxyChains configuration file

``` bash
sudo nano /etc/proxychains.conf
```

Opens the ProxyChains configuration file in the Nano text editor.

### 6. Configure the chain mode

In the configuration file:

-   Uncomment `dynamic_chain` (remove the `#` at the beginning of the
    line).
-   Comment out `strict_chain` (add `#` at the beginning of the line).

**Dynamic Chain:** Attempts to use the configured proxies in order and
can skip proxies that are unavailable.

**Strict Chain:** Requires the configured proxies to work in their
specified order. If a required proxy is unavailable, the connection can
fail.

The active chain mode should match the lines in the configuration file.
Do not leave both modes active if the configuration expects only one.

### 7. Configure the Tor SOCKS5 proxy

For a typical local Tor service, the ProxyChains configuration includes:

``` ini
socks5 127.0.0.1 9050
```

-   `socks5` is the proxy protocol.
-   `127.0.0.1` is the loopback address (the local computer).
-   `9050` is the commonly used Tor SOCKS port for a standard Tor
    service.

The actual port can vary depending on the Tor installation and
configuration. Check the local Tor configuration if this port does not
work.

### 8. Save and exit Nano

-   `Ctrl + O` --- save the file.
-   Press `Enter` --- confirm the filename.
-   `Ctrl + X` --- exit Nano.

### 9. Launch Firefox through ProxyChains

``` bash
proxychains firefox
```

Starts Firefox through ProxyChains. Supported connections from the
browser are routed through the configured proxy chain.

## How It Works

1.  The user starts the Tor service.
2.  ProxyChains reads its configuration.
3.  Firefox is launched through ProxyChains.
4.  ProxyChains sends supported connections to the configured local Tor
    SOCKS5 proxy.
5.  Tor routes the traffic through its relay network.
6.  A destination website will generally see the Tor exit relay's IP
    address rather than the user's normal public IP address.

## Verification

To check whether the browser is using Tor, visit:

<https://check.torproject.org/>

For a basic comparison, note the public IP shown during normal browsing,
then compare it with the IP shown in the browser launched through
ProxyChains.

A successful check is useful evidence that the browser is using Tor, but
it is not proof of complete anonymity.

## Important Notes

-   `Ctrl + C` stops a foreground process running in the terminal. It is
    not normally the command used to stop a service started in the
    background.

-   To stop the Tor service, use:

    ``` bash
    sudo service tor stop
    ```

-   ProxyChains may not route every type of browser traffic or every
    application connection.

-   Do not sign in to personal accounts if your goal is to keep browsing
    activity separate from your identity.

-   This project is for learning and authorized privacy testing. Use it
    responsibly and follow applicable laws and website terms.

## Learning Outcomes

-   Practiced installing packages on Linux with APT.
-   Learned how to start and check a Linux service.
-   Edited a system configuration file using Nano.
-   Learned the difference between Dynamic Chain and Strict Chain.
-   Learned about SOCKS5 proxies, localhost, Tor relays, and IP masking.
-   Practiced launching an application through ProxyChains.

## Author

Add your name here.

## Project Type

Beginner Cybersecurity / Network Privacy Project
