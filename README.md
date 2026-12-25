# WiFi Password Dumper

A small Windows console program, written in C#, that helps you recover the Wi-Fi passwords already saved on your own computer.

## What it does

It runs Windows' own `netsh wlan` command, which shows the saved networks and their keys, and writes the result to a file called `Passwords.txt` in the folder where you run it.

It reads only what Windows has already saved on that computer. It does not attack or join networks, find passwords that are not saved, or send anything over the internet.

`Passwords.txt` holds your passwords as plain text. Delete it when you no longer need it and do not share it.

## Educational use

This project is published for learning. Use it only on programs, accounts, networks and services that are yours or that you have permission to test, and follow their terms and the law that applies to you. This notice explains the intended use and does not change the licence. In particular, run it only on your own computer, or on one whose owner has asked you to.

## License

See the [LICENSE](LICENSE) file.
