# User Flows

flowchart TD
A[Open App] --> B[Enter Phone Number]
B --> C[Receive OTP]
C --> D[Enter OTP]
D --> E{OTP Valid?}
E -- Yes --> F[Login Success]
E -- No --> G[Retry OTP]