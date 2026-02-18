# Wireless Band Steering & Wi-Fi Performance Analysis Lab

## Objective
Investigate inconsistent web platform behavior and determine whether the root cause was security-related or network performance-related.

## Process
### 1) Connectivity check
**Command**
```powershell
Test-NetConnection linkedin.com
Why
Confirms reachability and basic RTT.

2) Latency / jitter check

Command

ping linkedin.com -n 20

Why
Measures packet loss and latency variation (jitter).

3) Wi-Fi interface details

Command

netsh wlan show interfaces

Why
Shows band (2.4 vs 5 GHz), RSSI/signal, and link rate.

4) BSSID / band visibility

Command

netsh wlan show networks mode=bssid

Why
Verifies whether 5 GHz BSSIDs are visible for the SSID.

Key Findings

Client was connected on 2.4 GHz (802.11n) with ~54 Mbps link rate.

Ping tests showed 0% packet loss and acceptable latency with normal Wi-Fi variability.

Router configuration showed SON (Self-Organizing Network) enabled, meaning the router steers devices between bands and may override client preference.


Location Comparison Analysis

Good Room
RSSI: ~ -52 dBm
Signal: ~ 86%
Latency range: 5–133 ms
Average latency: ~41 ms
Notable jitter spike observed

Bad Room
RSSI: ~ -60 dBm
Signal: ~ 81%
Latency range: 11–39 ms
Average latency: ~16 ms
Stable latency distribution

Interpretation

Despite stronger signal strength in the “Good” room, latency variability was higher due to transient jitter spikes.
The “Bad” room demonstrated slightly weaker signal strength but more stable latency.

Conclusion:
Signal strength alone does not determine performance. Jitter and interference on 2.4 GHz can cause temporary variability independent of RSSI.



Risk Notes

Changing the adapter “Preferred Band” setting affects only the local laptop and may cause a brief reconnect, but does not modify router firmware or impact other devices.

Conclusion

The behavior observed was consistent with normal Wi-Fi variability (jitter) on 2.4 GHz and band steering behavior, not a security compromise. The network was considered operationally stable, so SON was left enabled.
Location Comparison Analysis



The “Bad” room demonstrated slightly weaker signal strength but more stable latency.

Conclusion:
Signal strength alone does not determine performance. Jitter and interference on 2.4 GHz can cause temporary variability independent of RSSI.
