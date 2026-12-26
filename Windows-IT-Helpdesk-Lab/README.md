# Windows IT Helpdesk Lab

This lab documents a simulated website name resolution incident using Windows PowerShell. I checked basic connectivity and compared a valid hostname with a deliberately invalid one.

## Tools

- Windows PowerShell
- `ping`
- `nslookup`

## Investigation

1. Ran `ping 8.8.8.8` to check reachability to an external IP address.
2. Ran `nslookup example.com` to check resolution of a valid hostname.
3. Ran `nslookup example.invalid` to observe the response for a reserved invalid name.

## Results

- Ping received 4 of 4 replies with 0% packet loss and an average round trip time of 25 ms.
- `example.com` returned IP addresses.
- `example.invalid` returned a non-existent domain response, as expected.

## Evidence

Screenshots are in `screenshots/`. The support record is in `tickets/INC001.md`. Personal prompts and resolver details have been covered.

## Skills demonstrated

Windows diagnostics, basic network connectivity checks, DNS troubleshooting and incident documentation.
