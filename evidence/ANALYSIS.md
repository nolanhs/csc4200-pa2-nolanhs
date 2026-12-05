# PA2 Analysis

_Your evidence is `evidence/measurements.csv` and `evidence/throughput.svg` (from
`make measure`) and `evidence/pa2-capture.pcap`. Every number below comes from
those files and from your own profile. Formulas and their symbols are in the
PA2 brief, Section 4.3._

## Our profile and how we measured

_Paste the output of `python3 ~/csc4200-course/project/pa2/etpt_relay.py
--show-profile OWNER` (the repository owner's username), the commit `make measure` recorded, and anything
unusual about your runs._

Owner: nolanhs
One-way delay: 30 ms
Rate: 3000 kbit/s
Queue: 100 segments

## Facts

_Fill in every value. Use your profile for the first five and your
measurements.csv for the last three. Decimal numbers to at least two decimal
places; units as named. Do not change the key names or the `etpt-facts` label:
a script reads this block._

```etpt-facts
profile_delay_ms:          # one-way delay d from your profile, ms
profile_rate_kbps:         # bottleneck rate R from your profile, kbit/s
d_trans_ms:                # transmission delay of one full segment, L/R, ms
sw_predicted_kbps:         # predicted stop-and-wait goodput, kbit/s
w_fill_segments:           # window that just fills the link, segments
sw_measured_kbps:          # median goodput at W = 1, loss 0, from your CSV
plateau_kbps:              # highest median goodput at loss 0, from your CSV
plateau_window:            # the W at which it occurred (on a tie, the smaller W)
```

## Q1. Your segments on the wire

The first three frames of our packet capture are the SYN, the ACK responding to the SYN, and the first data segment.

| Field | Frame 1 (SYN) | Frame 2 (ACK) | Frame 3 (Data) |
|---|---|---|---|
| Version | 1 | 1 | 1 |
| Flags | 0x01 | 0x02 | 0x02 |
| Reserved | 0 | 0 | 0 |
| Sequence | 0 | 1 | 1 |
| ACK | 0 | 1 | 1 |
| Length | 0 | 0 | 1024 |
| Checksum | 0xFEFE | 0xFEFB | 0x4014 |

Header words with the checksum set to zero:

```
0102 0000 0000 0001 0000 0001 0400 0000
```

```
Header sum:   0x0504
Payload sum:  0xBAE7
Combined sum: 0xBFEB
Checksum:     0x4014
```

The payload sum was derived from the captured checksum and still needs to be independently verified. ETP-T needs its own checksum because the relay can corrupt data before sending it through UDP again. UDP could then calculate a valid checksum using the corrupted data. The ETP-T checksum allows the receiver to detect this corruption.

## Q2. The window and the bandwidth-delay product

| Window | Predicted (kbit/s) | Measured (kbit/s) |
|---|---|---|
| 1 | 130.50 | 126.90 |
| 2 | 261.01 | 253.80 |
| 4 | 522.01 | 501.70 |
| 8 | 1044.03 | 993.40 |
| 16 | 2088.05 | 1940.60 |
| 32 | 2953.85 | 2719.60 |
| 64 | 2953.85 | 2720.30 |
| 128 | 2953.85 | 992.70 |

As the window size increases, goodput increases until around W = 32. This makes sense because our calculated window size needed to fill the link was 22.63 segments. Our highest measured goodput was 2720.30 kbit/s at W = 64, which is approximately 92.09% of the theoretical capacity. The remaining capacity is lost due to processing overhead, scheduling delays, and the link not always being fully utilized. At W = 128, goodput decreases due to queue overflow and retransmissions.

## Q3. Stop-and-wait

Our measured stop-and-wait goodput was 126.90 kbit/s, while our predicted goodput was 130.50 kbit/s. This is a difference of approximately 2.76%. The predicted value assumes ideal conditions and does not account for ACK transmission time, packet processing, scheduling delays, and application framing overhead.

## Q4. Loss, Go-Back-N and the queue

Packet loss had a much larger impact on goodput at larger window sizes. At W = 1, goodput decreased from 126.90 kbit/s with no loss to 122.80 kbit/s with 1% loss and 110.30 kbit/s with 5% loss. At W = 64, goodput decreased from 2720.30 kbit/s to 1135.60 kbit/s with 1% loss and 125.30 kbit/s with 5% loss.

This happens because Go-Back-N retransmits all outstanding segments when a timeout occurs, even if some of those segments were already received. At W = 128, we experienced queue overflow even with 0% random loss because the relay only supports a queue of 100 segments. Our three runs resulted in 176, 174, and 177 retransmissions. This could be avoided by reducing the window size, pacing transmissions, or implementing congestion control.

## Q5. The timer

At W = 1, our SRTT was approximately 63.5 ms and our RTO was 100 ms. This makes sense because our one-way delay was 30 ms, meaning our round-trip propagation delay was 60 ms. At larger window sizes, queueing can increase the round-trip time, which the adaptive RTO accounts for.

Karn's rule prevents inaccurate RTT measurements because the sender cannot determine whether an ACK belongs to the original segment or a retransmitted segment. An RTO of 20 ms would cause unnecessary retransmissions because it is shorter than our normal RTT. An RTO of 2 seconds would make recovering from packet loss much slower.
