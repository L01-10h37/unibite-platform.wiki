# User Flows

## 1. Đăng ký/Đăng nhập
```mermaid
flowchart TD
A[User opens the mobile app] --> B[Login / Register screen]
B --> C[Enter phone number]
C --> D[System sends OTP via SMS]
D --> E[User enters OTP]
E --> F{Is OTP valid?}
F -->|Yes| G[User authenticated]
G --> H[Redirect to Home / NewFeed]
F -->|No| I[Show error message]
I --> E
F -->|OTP expired| J[Request new OTP]
J --> D
```