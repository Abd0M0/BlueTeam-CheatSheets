### netstat 
`sudo netstat -tnp`
- -t → TCP connections
- -n → Numeric output (no DNS/service resolution)
- -p → Display owning process (PID/name)

##### Use Cases

- Identify listening services
- Detect suspicious outbound connections
- Map ports to processes
----

### ss
`sudo ss -tnp`
- -t → TCP
- -n → No DNS/service resolution
- -p → Show process info

| Filter           | Example                      |
| ---------------- | ---------------------------- |
| Source IP        | `sudo ss -tnp src <SrcIP>` |
| Destination IP   | `sudo ss -tnp dst <DstIP>` |
| Source Port      | `sudo ss -tnp sport = :<PortNumber>` |
| Destination Port | `sudo ss -tnp dport = :<PortNumber>` |

##### Use Cases
- Detect C2 beaconing
- Identify lateral movement
- Investigate suspicious high ports
---

### lsof

`sudo lsof -i -n -P`
- -i → Network sockets (TCP/UDP)
- -n → Numeric IPs
- -P → Numeric ports (no service names)

##### List files by a user
`sudo lsof -u <username>`

##### List files by a PID
`sudo lsof -p <PID>`

##### Connections on a specific port
`sudo lsof -i :4444 -n -P`

##### Use Cases:
- Map processes to network activity
- Confirm suspicious processes
- Identify hidden services
