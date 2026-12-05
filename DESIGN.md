# PA2 Design — ETP-T

_One to two pages. Short, specific answers beat long general ones. Every section
should be true of the code you submit. Delete these italic prompts when you write._

## 1. Architecture

The module etpt.py holds the segment codec, and transport.py and transport_etpt.py hold the transport. The loop that waits for a datagram or a timer is located in the process_event function in transport_etpt.py. Sending is kept with snd_next and recieving is sent with rcv_next.

## 2. Segments and the checksum

Segments are built using the encode function in etpt.py, and are checked and parsed with the decode function. The checks in Specification 6.1 happen in etpt.py from lines 99-116, in the same order they are in the Specification. We test our Checksum y running the entire datagram through it and ensuring it equals zero.

## 3. The sender: window, timer, Go-Back-N

_How the window opens and slides. When the timer starts, restarts and stops.
What exactly happens on a timeout. What happens to an ACK that is old, repeated
or corrupted._

The window is governed by conn.window and tracked via conn.pending. The sender transmits new segments as long as len(conn.pending) is less than conn.window. When a cumulative acknowledgement arrives, all segments in conn.pending with sequence numbers less than the ack are deleted, and conn.base advances to ack. This shrinks conn.pending, freeing up space so send_all can send new segments.

Timer starts in send_segment, whenever a segment is sent and conn.timer's value is currently None. The timer restarts when a timeout occurs and the unacknowledged segments are retransmitted. The timer stops when a valid ACK arrives and conn.timer = None.


## 4. The retransmission timeout

SRTT is equal to the amount of time that has passed since the segment was transmitted, labelled sample. RTTVAR is half of sample. After this, subsequent samples are calculated differently. Subsequent SRTTs are calculated as 7/8 * SRTT + 1/8 * sample. Subsequent RTTVARs are calculated by 3/4 * RTTVAR + 1/4 * |SRTT - sample|. RTO is calculated by 4 * RTTVAR + SRTT. Only samples that have never been retransmitted give RTT samples. Upon a timeout, our code doubles the current RTO. 

## 5. The receiver

The code discards both duplicate and out-of-order segments, increments their stat counters, and immediately resends a cumulative ACK for conn.rcv_next. This simplifies our code's logic, and prevents us from having to deal with an out of order queue.

## 6. Opening and closing

The client sends a SYN packet with sequence number 0. The server receives it, sets rcv_next = 1, and replies with an ACK. Unlike TCP's 3-way handshake, this protocol uses a 2-way handshake where the server does not send its own SYN. Once both FINs have been exchanged and acknowledged, close() runs a process_event() loop for LINGER seconds before closing the UDP socket. If a SYN is lost, the server never knows a connection was attempted. If the server's ACK is lost, the server thinks the connection is open while the client is stuck waiting. Our code copes with a lost SYN by retransmitting SYN and doubling RTO. By starting every connection at segment 0, it makes them incredibly predictable which could make them vulnerable to spoofing.


## 7. Toward the project

A lot already works in both directions. One thing that would need to be changed is the default socket objects would need to be removed. Our PA1 code utilizes a 3-way handshake, while our PA2 code utilizes a 2-way handshake. Our PA1 code is also built on top of raw byte streams, while our PA2 code uses datagrams and packets.

## 8. Testing

_What did you test beyond `make check`? How? Name one bug your testing found,
how you found it, and the fix._
