# Round-Robin-Arbiter
A **Round Robin Arbiter** is a digital hardware circuit that manages access to a shared resource (such as a bus, memory, or interconnect) among multiple requesters.  
Unlike fixed-priority schemes, it rotates priority in a circular fashion, ensuring **fairness** (all requesters get served) and preventing **starvation**.  

This design is commonly used in **SoCs, interconnects, and communication systems** where balanced performance and fairness are critical.

## Features
- Parameterized number of requestors (`N`).
- Fair arbitration: rotates priority after each grant.
- Supports simultaneous requests.
- Resettable priority pointer.
- Simple, synthesizable Verilog.

## How it Works
- At reset, requester `0` starts with the highest priority.
- If multiple requesters are active, the arbiter grants access to the **current priority pointer**.
- After a grant, the pointer **rotates** to the next requester.
- This cycle repeats, ensuring fairness.

### Example (4 requesters)
If all 4 request continuously request, the grant sequence will be:  
`R0 → R1 → R2 → R3 → R0 → ...`

## Waveform:
<img width="660" height="231" alt="Screenshot 2025-09-15 213854" src="https://github.com/user-attachments/assets/1f652516-2a3a-45cf-8be7-dd2293b4ab26" />

## Flowchart:
<img width="242" height="431" alt="Screenshot 2025-09-15 215938" src="https://github.com/user-attachments/assets/d874b6cf-d0a2-414a-b410-4b94d4b59989" />

## Author
  Owais Ansari  
Founder & CEO, [Pineapplix](https://github.com/pineapplix)  

This is part of my personal exploration in **digital design, RTL coding, and IP development**. 
