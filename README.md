# Splunk BOTS v3 – Real-World Empire C2 Detection Lab  
**Entry-Level SOC Analyst / Blue Team Portfolio Project**

Detected a complete real attack from the official Splunk BOTS v3 dataset:
- RDP brute force (28,000+ failed logons – Event ID 4625)
- PowerShell Empire stageless payload with AMSI + Script Block Logging bypass
- Live C2 server: **https://45.77.53.176:443** (decoded from Base64 in Event ID 4104)

### Key Detections
| Detection                        | Splunk Query Used                          | MITRE ATT&CK          |
|----------------------------------|--------------------------------------------|------------------------|
| RDP Brute Force                  | EventCode=4625                                    | T1110                  |
| Empire Stageless Payload         | EventCode=4104 + "IEX" + "DownloadString"         | T1059.001              |
| AMSI & Logging Bypass            | "amsiInitFailed" + "EnableScriptBlockLogging=0"   | T1562.001              |
| C2 Communication                 | Decoded Base64 → 45.77.53.176:443                 | T1071.001              |

### Proof (all screenshots included)
- Full Empire payload + C2 + bypass in a single Event ID 4104
- Live dashboard with timeline correlation
