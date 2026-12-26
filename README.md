Wide-Bit Subnet & Packet Header Sandbox

A lightweight, client-side network engineering sandbox built in vanilla HTML, CSS, and JavaScript. It combines an arbitrary-precision subnet calculator with a 5-tuple packet header constructor for visualizing bitwise masking and IP-in-IP encapsulation.

Core Technical Features


1. Arbitrary-Precision Bitwise Engine (`BigInt`)

Standard JavaScript Number types lose precision above 2⁵³ - 1 and bitwise operators (`<<`, `>>`, `&`, `|`) truncate values to signed 32-bit integers. This tool uses native `BigInt` arithmetic to perform lossless subnet calculations across wider bit boundaries:
• 40-Bit Mode (2⁴⁰): Models 1,099,511,627,776 addresses across four 10-bit segments.
• 42-Bit Mode (2⁴²): Quadruples the address space to 4,398,046,511,104 addresses buffer, demonstrating exponential scaling ($2^n$) per additional prefix bit.

2. Real-Time Prefix & Mask Visualization

• Interactive CIDR Slider: Dynamically partitions network bits from host bits and calculates usable host counts, network boundaries, and wildcard inversions.
• Binary & Base-3 Matrix View: Renders live bit-level alignment across segments to illustrate how bitmasks filter address ranges.

3. Client-Side 5-Tuple & Encapsulation Constructor

• Zero-Payload Header Preview: Constructs valid 20-byte IPv4 headers paired with 20-byte TCP (SYN) or 8-byte UDP transport headers using a 5-tuple (`Protocol`, `Source IP`, `Source Port`, `Destination IP`, `Destination Port`).
• IP-in-IP Encapsulation Sandbox: Models nested 48-byte headers (outer IP header with Protocol `4` per RFC 2003 wrapping an inner loopback header) strictly in browser memory without transmitting live network packets.

Architecture & Stack

• Zero Dependencies: Pure XHTML5, CSS Grid/Custom Properties, and ES2020+ JavaScript (`BigInt`).
• Client-Side Execution: Runs entirely in the browser with no backend server required, deployable directly via GitHub Pages.
