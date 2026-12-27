# IPv4 Subnet Calculator & Packet Header Inspector

A lightweight, client-side network engineering tool built with vanilla HTML, CSS, and JavaScript. It combines a real-time 32-bit CIDR subnet calculator with a segmented packet header inspector for visualizing IPv4, TCP/UDP, and IP-in-IP encapsulation structures.

Key Features


**1. Interactive IPv4 CIDR Subnet Calculator**

• **Real-Time Prefix Slider** (`/0` – `/32`): Dynamically calculates usable host counts ($2^n$ - 2), network addresses, broadcast addresses, subnet masks, and wildcard masks.
• **Binary Netmask Visualization**: Displays the 32-bit binary mask split across four octets, distinguishing network prefix bits from host bits.
• **RFC 1918 & Scope Detection**: Automatically identifies Private LAN (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), Loopback (`127.0.0.0/8`), Link-Local (`169.254.0.0/16`), and Public Internet address ranges.

**2. Packet Constructor & Hex Editor Inspector**

• **5-Tuple Header Builder**: Constructs zero-payload headers using `Protocol`, `Source IP`, `Source Port`, `Destination IP`, and `Destination Port`.
• **Encapsulation Preview**: Models standard 20-byte IPv4 headers paired with TCP (SYN) or UDP headers, as well as nested IP-in-IP encapsulation (`4-in-4` per RFC 2003 and experimental IPv5 `5-in-4` / `4-in-5` header layouts) strictly in browser memory.
• **Multi-Radix Memory Map**: Inspects segmented header offsets (`0x0000` – `0x0028`) in **Hexadecimal (Base-16), Decimal (Base-10),** or **Octal (Base-8)** alongside field-level decoding.


**Technical Stack**

• **Zero Dependencies**: Built with pure HTML5, CSS Grid, and ES2020+ JavaScript (`BigInt`).
• **Static Hosting**: Runs completely client-side in any modern web browser via GitHub Pages.

<a href="https://deltalimaxray.github.io/Network-Tools/">main (index)</a> | 
<a href="https://deltalimaxray.github.io/Network-Tools/calculator.html">calculator</a> | 
<a href="https://deltalimaxray.github.io/Network-Tools/generator.html">generator</a> |
<a href="https://deltalimaxray.github.io/Network-Tools/visualizer.html">visualizer</a> | 
<a href="https://deltalimaxray.github.io/Network-Tools/modem.html">modem</a> | 
<a href="https://deltalimaxray.github.io/Network-Tools/frame.html">framer</a> | 
<a href="https://deltalimaxray.github.io/Network-Tools/readme.html">readme</a>
