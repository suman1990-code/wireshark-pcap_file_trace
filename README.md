# wireshark-pcap_file_trace
Simple and practical Wireshark trace analysis and troubleshooting guide covering packet capture inspection, SIP/IMS call flow analysis, protocol debugging, error detection, and basic telecom network troubleshooting for beginners and telecom engineers.



step-1 : - Open the pcap file

step-2 : - Understand main sections
shows-
Packet List
a. Time
b. source IP
c. Destination IP
d. Protocol
e. Info
Packet Details : - Shows protocol layers
a. Ethernet
b. IP
c. TCP/UDP
d. SIP
e. RTP
f. Diameter
g. GTP etc.

step-3 : - Apply Important Filter
a. SIP message :- sip
b. RTP media packets :- rtp
c. Diameter :- diameter
d. DNS :- dns
e. HTTP :- http
f. Specific IP :- ip.addr == 10.10.10.1
g. Specific caller :- sip.From contains "7980747714"

step-4 : - Basic IMS Call Flow Check

a. Registration Check
REGISTER          # UE sends REGISTER
401 Unauthorized  # IMS Challenges subscriber
REGISTER          # UE authenticate
200 ok            # Registration success

b. MO Call flow
INVITE
100 Trying
183 Session Progress      # Early media/Ringback tune
180 Ringing               # Ringing indication
200 ok                    # Call Connected
ACK                       # Confirmation
BYE                      `# Berrier release

step-5 : - RTP Audio Check
filter - rtp
a. Check both direction RTP comming or not
b. Verify packet loss
c. check jitter
d. check codec
  AMR
  G.711
  EVS
Analysis :- Telephony- RTP - Stream Analysis

step-6 : - SIP Error Codes
403 # Forbidden
404 # User not found
408 # Timeout
480 # User Unavailable
486 # Busy
487 # Request terminated
500 # Server Error
503 # Service Unavailable

Step-7 : - Follow SIP Call - Right click packet
Follow - TCP/UDP Stream
This shows full SIP ladder

step-8 : - Usefull Telecom Filters
a. IMS Registration :
sip.Method == "REGISTER"
b. Call Setup :
sip.Method == "INVITE"
c. CALL RElease :
sip.Method == "BYE"
d. PRACK :
sip.Method == "PRACK"
e. UPDATE :
sip.Method == "UPDATE"

step-9 : - Real Troubleshooting Example
a. NO AUDIO
 I. IS RTP FLOWING BOTH DIRECTION?
 II. FIREWALL BLOCKING RTP?
 III. SDP IP MISMATCH?
 IV. WRONG CODEC?

b. REGISTRATION FAILURE
  I. HSS AUTHENTICATION
  II. 401/403 RESPONSE
  III. IMS APN
  IV. DNS RESOLUTION
  V. IP ALLOCATION

C. ONE WAY AUDIO
  I. NAT ISSUE
  II. SBC MEDIA ANCHORING PROBLEM
  III. WRONG SDP IP

step-10 : - Important WIRESHARK menus

Menu                                Purpose
statistics - conversations            Source/Destination IP
Telephony - VoIP calls                SIP ladder
Telephony - RTP                       RTP analysis
Analyze - Expert Info                 Errors/warnings

*** Real-Life IMS/VoLTE Wireshark trace
no      Time      Source        Destination      Protocol      Info
1       0.000      10.1.1.10    10.1.1.20        SIP            REGISTER sip:ims.mnc001.mcc404.3gppnetwork.org
2       0.120      10.1.1.20    10.1.1.10        SIP            401 Unauthorized
3       0.300      10.1.1.10    10.1.1.20        SIP            REGISTER sip:ims.mnc001.mss404.3gppnetwork.org
4.      0.450      10.1.1.20    10.1.1.10        SIP            200 OK

a. Understanding packet by packet

packet-1 : REGISTER
REGISTER sip:ims.mnc001.mcc404.3gppnetwork.org SIP/2.0
From: <sip:7980747714@ims.com>
To: <sip:9831938487@ims.com>
Contract: <sip:10.1.1.10>
Meaning 
i. UE/mobile trying to register to ims network
ii. Sent from UE/P-CSCF toward S-CSCF

packet-2 : 401 Unauthorized
SIP/2.0 401 Unauthorized
www-Authenticate: Digest realm="ims.com"
Meaning
i. Network asking authentication challenge
ii. Normal behavior
iii. NOT a failure

packet-3 : REGISTER with Authentication
Authorization: Digest username="917980747714"
Meaning - UE responding with authentication credentialss.

packet-4 : 200 OK
SIP/2.0 200 OK
Meaning - IMS Registration successful.

b. Real MO Call Flow Trace
step-1 : INVITE
INVITE sip:7980747714@ims.com SIP/2.0
Meaning - Caller initiating the call

step-2 : 100 Trying
SIP/2.0 100 Trying
Meaning - Network Processing the request

step-3 : 183 session in progress
SIP/2.0 Session Progress
Meaning -
i. Early media started
ii. Ringback usally comes here

SDP Example
m=audio 49170 RTP/AVP 96
a=rtpmap:96 AMR/8000
Meaning
i.codec = AMR
ii. RTP Port = 49170

step-3 : 180 Ringing
SIP/2.0 180 Ringing
Meaning - Called party phone is ringing

step-5 200 OK
SIP/2.0 200 OK
Meaning - Call answered

step-6 : ACK
ACK sip:7980747714@ims.com SIP/2.0
Meaning -
i. Call established successfully
ii. Now RTP voice packets start
RTP Trace Example
Filter - rtp
RTP PT=AMR SSRC=0x123456 Seq=1200 Time=34560

** UNDERSTANDING RTP Fields
Field                      Meaning
PT                          Payload Type(Codec)
SSRC                        RTP Stream identifier
Seq                         Packet sequence number
Time                        RTP Timestamp


1. How to detect NO AUDIO?
   Suppose
     i. SIP call successful
     ii. But no voice
Then Check RTP
Good Cases
  UE ---------- SBC RTP packets
  SBC --------- UE RTP packets
Two way RTP Present

Bad Cases
UE -------------SBC RTP packets
SBC ------------x
Meaning
  i. One way audio
  ii. Firewall/NAT/SBC issue

2. Real REGISTRATION Failure Example
REGISTER
403 Forbidden
Meaning
  i. Wrong subscriber profile
  ii. HSS Issue
  iii. Authentication failed
  iv. IMS service barred

3. Real Call Failure Example
INVITE
503 Service Unavailable
Meaning
  i. TAS/S-CSCF overload
  ii. Downstream node unreachable

4. Best Real TroubleShooting Method
1. Filter SIP - sip
2. Find Call-ID - Call-ID: abc123@ims.com
3. Follow Full Call - Right click - Follow- SIP Flow
4. Check SDP - IP, CODEC, RTP PORT NO
5. Check RTP - rtp
6. Analyse Error - Analyze - Expert Information
   
