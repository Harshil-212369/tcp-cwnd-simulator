# TCP Congestion Window Simulator

An interactive, single-page simulator that plots how TCP's congestion window (cwnd) and slow-start threshold (ssthresh) evolve round by round under TCP Tahoe and TCP Reno. It is built for students learning congestion control: set the starting conditions, choose where losses happen and what kind they are, and compare the two algorithms side by side on the same graph.

**Live demo:** https://harshil-212369.github.io/tcp-cwnd-simulator/

## Features

- Configurable initial cwnd and initial ssthresh
- Losses driven by a network capacity limit, or placed at manually chosen transmission rounds
- Choice of loss type: timeout or 3 duplicate ACKs
- Receiver window (rwnd) cap on the effective sending window
- Sending-rate readout from MSS and RTT
- Convention switches for the details that differ between textbooks and exercises

## Rules applied

- **Slow start:** cwnd doubles every RTT (+1 MSS per ACK) while cwnd < ssthresh.
- **Congestion avoidance:** cwnd grows by 1 MSS per RTT once cwnd ≥ ssthresh.
- **On any loss:** ssthresh = floor(cwnd / 2).
- **Timeout:** cwnd = 1 MSS, then slow start (Tahoe and Reno).
- **3 duplicate ACKs:** Tahoe sets cwnd = 1 MSS; Reno sets cwnd = ssthresh (fast recovery) and continues in congestion avoidance.

## Run locally

No build step or dependencies. Clone the repo and open `index.html` in any modern browser.

```
git clone https://github.com/Harshil-212369/tcp-cwnd-simulator.git
```

## References

- J. F. Kurose and K. W. Ross, *Computer Networking: A Top-Down Approach*, 8th ed., §3.7 (TCP Congestion Control).
- A. S. Tanenbaum and D. J. Wetherall, *Computer Networks*, 5th ed., §6.5.10 (TCP Congestion Control).
- M. Allman, V. Paxson, and E. Blanton, [RFC 5681: TCP Congestion Control](https://www.rfc-editor.org/rfc/rfc5681), 2009.

## Disclaimer

Study aid only, not official course material. Check results against your own textbook and instructor's conventions.

## Author

Harshil Suthar ([github.com/Harshil-212369](https://github.com/Harshil-212369))

## License

[MIT](LICENSE)
