# IP Address Anonymization Using Tor and ProxyChains

A beginner cybersecurity project demonstrating how to configure Tor and
ProxyChains on Linux and launch Firefox through the Tor network.

## Aim

To learn how Tor and ProxyChains work together to route supported
browser connections through the Tor network and mask the user's normal
public IP address from destination websites.

## Tools Used

-   Linux
-   Tor
-   ProxyChains
-   Firefox
-   Nano text editor

## Quick Setup

Install the required packages:

``` bash
sudo apt install tor
sudo apt install proxychains
```

Start Tor and check its status:

``` bash
sudo service tor start
sudo service tor status
```

Open the ProxyChains configuration:

``` bash
sudo nano /etc/proxychains.conf
```

In the configuration file, enable `dynamic_chain`, disable
`strict_chain`, and ensure the Tor SOCKS5 proxy entry is configured. A
common local Tor entry is:

``` ini
socks5 127.0.0.1 9050
```

Save with `Ctrl + O`, press `Enter`, and exit with `Ctrl + X`.

Launch Firefox through ProxyChains:

``` bash
proxychains firefox
```

## Verify

Open [Tor Project Check](https://check.torproject.org/) in the browser
launched through ProxyChains to check whether the connection is using
Tor.

## How It Works

**Firefox → ProxyChains → Local Tor SOCKS5 proxy → Tor relay network →
Destination website**

The destination website will generally see the Tor exit relay's IP
address rather than the user's normal public IP address.

## Documentation

See **[PROJECT.md](PROJECT.md)** for the full project explanation,
command-by-command details, configuration notes, verification steps, and
learning outcomes.

## Important Security Notes

-   Tor improves privacy but does not guarantee complete anonymity.

-   Browser fingerprinting, account logins, DNS behavior, and
    application limitations may still expose information.

-   ProxyChains may not route every type of browser connection.

-   `Ctrl + C` interrupts a foreground terminal process. To stop the Tor
    service, use:

    ``` bash
    sudo service tor stop
    ```

-   Use these tools responsibly and only for lawful, authorized
    purposes.

## Author

Add your name here.

## Project Category

Beginner Cybersecurity / Network Privacy
